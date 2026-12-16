# Postman API Tests — Restful Booker & DummyJSON QA Suite

🌐 [Читать на русском](README.ru.md)

End-to-end, contract, and data-driven API test suites, a practical QA reference guide, and a GitHub Actions CI workflow for **Restful Booker** and **DummyJSON**: chained CRUD requests with dynamic environment variables, JSON Schema validation (`tv4`), data-driven runs with external iteration datasets, JavaScript assertions (`pm.test`), post-run test data cleanup, CLI execution via Newman, and automated runs in GitHub Actions.

## Repository Structure

| Path (EN) | Path (RU) | Description |
| :--- | :--- | :--- |
| [`.github/workflows/newman.yml`](.github/workflows/newman.yml) | [`.github/workflows/newman.yml`](.github/workflows/newman.yml) | GitHub Actions workflow running both collections via Newman on `push` / `pull_request` to `main` or manually (`workflow_dispatch`) |
| [`postman_cheat_sheet.md`](postman_cheat_sheet.md) | [`postman_cheat_sheet.ru.md`](postman_cheat_sheet.ru.md) | QA cheat sheet: variable scopes, common `pm.test` assertions, JSON validation, `401`/`403` debugging, and Newman CLI commands |
| [`collections/restful-booker.postman_collection.json`](collections/restful-booker.postman_collection.json) | [`collections/restful-booker.postman_collection.json`](collections/restful-booker.postman_collection.json) | Postman v2.1 collection with 6 sequential CRUD/Auth requests for **Restful Booker** and `pm.test` assertions |
| [`environments/restful-booker-prod.postman_environment.json`](environments/restful-booker-prod.postman_environment.json) | [`environments/restful-booker-prod.postman_environment.json`](environments/restful-booker-prod.postman_environment.json) | Environment file (`base_url`, credentials, and `token` / `booking_id` variables) |
| [`collections/dummyjson-contract-ddt.postman_collection.json`](collections/dummyjson-contract-ddt.postman_collection.json) | [`collections/dummyjson-contract-ddt.postman_collection.json`](collections/dummyjson-contract-ddt.postman_collection.json) | **DummyJSON** collection covering JSON Schema contract validation (`tv4`) and data-driven login tests |
| [`data/dummyjson-login-data.json`](data/dummyjson-login-data.json) | [`data/dummyjson-login-data.json`](data/dummyjson-login-data.json) | External test dataset (4 iterations: valid login, wrong password, non-existent user, empty fields) for DDT runs |

## Covered Test Scenarios

### 1. Restful Booker (End-to-End CRUD & Auth)
1. **`01. Auth - Create Token` (`POST /auth`)** — retrieves an auth token, verifies HTTP `200` and response time (`< 3000 ms`), and saves `token` to the active environment.
2. **`02. Bookings - Create Booking` (`POST /booking`)** — creates a new booking, verifies HTTP `200` and response payload fields, and stores `bookingid` in `{{booking_id}}`.
3. **`03. Bookings - Get Created Booking` (`GET /booking/{{booking_id}}`)** — fetches the created booking by ID and verifies guest details and check-in/check-out dates.
4. **`04. Bookings - Partial Update (PATCH)` (`PATCH /booking/{{booking_id}}`)** — sends `Cookie: token={{token}}` along with `Content-Type` and `Accept`, updates `totalprice` and `additionalneeds`, and verifies HTTP `200` and updated values.
5. **`05. Bookings - Delete Booking (Cleanup)` (`DELETE /booking/{{booking_id}}`)** — deletes the test booking using `Cookie: token={{token}}` and asserts HTTP `201 Created` for clean teardown.
6. **`06. Negative - Get Non-Existent Booking` (`GET /booking/999999999`)** — negative check verifying that requesting a non-existent ID returns `404 Not Found`.

### 2. DummyJSON (Contract Testing & Data-Driven)
1. **`Auth - Data-Driven Login ({{caseName}})` (`POST /auth/login`)** — executes 4 iterations from `data/dummyjson-login-data.json`: verifies `accessToken` issuance (`200 OK`) for valid credentials and expected error messages (`400 Bad Request`) for invalid password, non-existent user, and empty fields.
2. **`Products - Contract & JSON Schema Check` (`GET /products/1`)** — asserts `200 OK`, response time (`< 1500 ms`), and strict response structure, required keys, and field types against a JSON Schema (`tv4.validate`).

## How to Run

### Option 1: Via Postman Desktop / Web App
1. Import the files from `collections/` and `environments/` into Postman.
2. For **Restful Booker**, select **Restful Booker Public** as the active environment in the top-right corner and click **Run collection** to execute steps `01 → 06`.
3. For **DummyJSON - Contract & Data-Driven Tests**, click **Run collection**, choose **Select File** in the **Runner** window to attach `data/dummyjson-login-data.json`, and start the run.

### Option 2: From Terminal via Newman
```bash
  npm install -g newman

# Run Restful Booker E2E collection
  newman run collections/restful-booker.postman_collection.json \
  -e environments/restful-booker-prod.postman_environment.json

# Run DummyJSON Contract & Data-Driven collection
  newman run collections/dummyjson-contract-ddt.postman_collection.json \
  -d data/dummyjson-login-data.json
````

### Option 3: Automated Execution via GitHub Actions

The workflow in [`.github/workflows/newman.yml`](.github/workflows/newman.yml) sets up Node.js, installs `newman`, and executes both collections sequentially:
- Automatically on every `push` or `pull_request` to `main`.
- Manually from the **Actions** tab on GitHub via **Run workflow** (`workflow_dispatch`).
