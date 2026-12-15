# Postman & `pm.test` QA Cheat Sheet

🌐 [Читать на русском](postman_cheat_sheet.ru.md)

Practical reference for QA Engineers: managing environments, chaining requests, writing JavaScript assertions in **Scripts → Post-response**, and running collections via Newman.

## 1. Variable Scopes & Priority

When referencing `{{variable_name}}`, Postman resolves scopes from narrowest to broadest (narrower overrides broader):

1. **Local** (`pm.variables.set / get`) - exists only during a single request or collection run.
2. **Data** (`pm.iterationData.get`) - values loaded from external CSV/JSON files in Collection Runner / Newman.
3. **Environment** (`pm.environment.set / get`) - tied to the active environment (`dev`, `stage`, `prod`).
4. **Collection** (`pm.collectionVariables.set / get`) - shared across all requests inside one collection.
5. **Global** (`pm.globals.set / get`) - available workspace-wide (use sparingly to avoid collisions).

## 2. Reading & Saving Values in Scripts

### Parse JSON response safely
```javascript
const json = pm.response.json();
```
Save token or created entity ID to Environment
```JavaScript
pm.environment.set("token", json.token);
pm.environment.set("booking_id", json.bookingid);
```
Read or clear variables
```JavaScript
const baseUrl = pm.environment.get("base_url");
pm.environment.unset("booking_id");
```
### Built-in Dynamic Variables (in URL, Headers, or Body)
- `{{$guid}}` - random UUID v4  
- `{{$timestamp}}` - current UNIX timestamp in seconds   
- `{{$randomInt}}` - random integer between 0 and 1000   
- `{{$randomFirstName}}`, `{{$randomLastName}}`, `{{$randomEmail}}` - random test user fields

## 3. Essential pm.test Assertions
HTTP Status & Response Time
```JavaScript
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Status code is 200 or 201", function () {
    pm.expect(pm.response.code).to.be.oneOf([200, 201]);
});

pm.test("Response time is under 2000ms", function () {
    pm.expect(pm.response.responseTime).to.be.below(2000);
});
```
Headers & Content-Type
```JavaScript
pm.test("Content-Type header is JSON", function () {
    pm.response.to.have.header("Content-Type");
    pm.expect(pm.response.headers.get("Content-Type")).to.include("application/json");
});
```
JSON Structure, Data Types & Values
```JavaScript
pm.test("Booking object has expected structure and types", function () {
    const json = pm.response.json();
    pm.expect(json).to.be.an("object");
    pm.expect(json.bookingid).to.be.a("number");
    pm.expect(json.booking.firstname).to.eql("QA_Ivan");
    pm.expect(json.booking.depositpaid).to.be.a("boolean");
    pm.expect(json.booking).to.have.nested.property("bookingdates.checkin", "2026-12-20");
});
```
Array Validation
```JavaScript
pm.test("Response returns non-empty array of items", function () {
    const list = pm.response.json();
    pm.expect(list).to.be.an("array").and.not.be.empty;
    pm.expect(list[0]).to.have.property("bookingid");
});
```
Negative / Error Response Check
```JavaScript
pm.test("Returns 404 Not Found for missing ID", function () {
    pm.response.to.have.status(404);
});
```
## 4. Common Troubleshooting Checklist
- **`401 Unauthorized` / `403 Forbidden` on `PATCH` or `DELETE`:**
    - Verify an active **Environment** is selected in the top-right corner (`{{token}}` must not be orange/unresolved). 
    - Re-run the `POST /auth` request to refresh an expired token in `Current value`.   
    - Check required headers: `Content-Type: application/json`, `Accept: application/json`, and `Cookie: token={{token}}` (or `Authorization: Bearer {{token}}`).   
- **JSON parse error (`JSONError: Unexpected token`):**
    - The server likely returned HTML or plain text (e.g., `404 Not Found` or `502 Bad Gateway`). Assert status code before calling `pm.response.json()`. 
- **Exporting Environment Safely:**
    - Before committing `.postman_environment.json` to Git, clear temporary runtime values (`token`, `booking_id`) so secrets are not leaked.

## 5. Newman CLI Commands
```Bash
# Run collection with environment
newman run collections/restful-booker.postman_collection.json \
  -e environments/restful-booker-prod.postman_environment.json

# Run with extra CLI output and stop on first failure
newman run collections/restful-booker.postman_collection.json \
  -e environments/restful-booker-prod.postman_environment.json \
  --bail
```
