# Postman API Tests - Restful Booker QA Suite

🌐 [Читать на русском](README.ru.md)

An end-to-end API testing collection, practical reference, and CI workflow built in Postman for the **Restful Booker** REST API, featuring dynamic environment variables, chained CRUD requests, post-response `pm.test` assertions, test data cleanup, CLI execution via Newman, and automated runs in GitHub Actions.

## Repository Structure

| Path (EN)                                                                                                                | Path (RU)                                                                                                                | Description                                                                                                                          |
| :----------------------------------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------- |
| [`.github/workflows/newman.yml`](.github/workflows/newman.yml)                                                           | [`.github/workflows/newman.yml`](.github/workflows/newman.yml)                                                           | GitHub Actions workflow that runs the collection via Newman on `push` / `pull_request` to `main` or manual `workflow_dispatch`       |
| [`postman_cheat_sheet.md`](postman_cheat_sheet.md)                                                                       | [`postman_cheat_sheet.ru.md`](postman_cheat_sheet.ru.md)                                                                 | QA reference for variable scopes, `pm.test` assertions, JSON validation, troubleshooting `401`/`403` errors, and Newman CLI commands |
| [`collections/restful-booker.postman_collection.json`](collections/restful-booker.postman_collection.json)               | [`collections/restful-booker.postman_collection.json`](collections/restful-booker.postman_collection.json)               | Postman Collection v2.1 with 6 ordered requests and JavaScript `pm.test` assertions                                                  |
| [`environments/restful-booker-prod.postman_environment.json`](environments/restful-booker-prod.postman_environment.json) | [`environments/restful-booker-prod.postman_environment.json`](environments/restful-booker-prod.postman_environment.json) | Environment variables (`base_url`, credentials, and dynamic `token` / `booking_id` placeholders)                                     |

## Test Scenarios Covered

1. **`01. Auth - Create Token` (`POST /auth`)** - authenticates with test credentials, verifies HTTP `200`, checks response time (`< 3000ms`), and stores the returned `token` in the active environment.
2. **`02. Bookings - Create Booking` (`POST /booking`)** - creates a new booking payload, verifies HTTP `200` and returned fields, and saves `bookingid` as `{{booking_id}}`.
3. **`03. Bookings - Get Created Booking` (`GET /booking/{{booking_id}}`)** - retrieves the newly created record by ID and validates guest details and check-in/check-out dates.
4. **`04. Bookings - Partial Update (PATCH)` (`PATCH /booking/{{booking_id}}`)** - sends `Cookie: token={{token}}` along with `Content-Type` and `Accept` headers to update `totalprice` and `additionalneeds`, asserting HTTP `200` and updated values.
5. **`05. Bookings - Delete Booking (Cleanup)` (`DELETE /booking/{{booking_id}}`)** - removes the test booking using the auth token (`Cookie: token={{token}}`) and verifies HTTP `201 Created` to keep the test environment clean.
6. **`06. Negative - Get Non-Existent Booking` (`GET /booking/999999999`)** - verifies that requesting a non-existent booking ID returns HTTP `404 Not Found`.

## How to Run

### Option 1: Postman Desktop App
1. Import both files from `collections/` and `environments/` into Postman.
2. Select **Restful Booker Public** in the top-right environment dropdown.
3. Open **Restful Booker CRUD & Auth QA Suite** and click **Run collection** to execute steps `01 → 06` sequentially.

### Option 2: Command Line (Newman)
```bash
npm install -g newman
newman run collections/restful-booker.postman_collection.json \
  -e environments/restful-booker-prod.postman_environment.json
````

### Option 3: GitHub Actions (Automated CI)

The workflow in [`.github/workflows/newman.yml`](.github/workflows/newman.yml) sets up Node.js, installs `newman`, and runs the suite automatically:

- On every `push` or `pull_request` targeting `main`.
- On demand from the **Actions** tab via **Run workflow** (`workflow_dispatch`).
- With `--bail` enabled so the run stops immediately on the first failed request or `pm.test` assertion.
