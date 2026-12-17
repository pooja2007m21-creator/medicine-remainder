# Postman Testing Guide

Start the backend first (`cd server && npm run dev`).

**Setup:** create a Postman Collection "Medicine Reminder" and a collection variable `baseUrl = http://localhost:5000/api`. After logging in, save the token in variables `tokenAnu` and `tokenPriya` and use `Authorization -> Bearer Token`.
For every request with a body: Body -> raw -> JSON (header `Content-Type: application/json`).

---
## A. Authentication tests

### A1. Register user
- **POST** `{{baseUrl}}/auth/register`
- Headers: `Content-Type: application/json`
```json
{ "name": "Anu", "email": "anu@example.com", "password": "Test@1234" }
```
- Expected **201**:
```json
{ "message": "Registration successful", "user": { "id": "...", "name": "Anu", "email": "anu@example.com" } }
```
- Also register Priya (`priya@example.com`). No password appears in any response.

### A2. Register duplicate email
- Same request as A1 again. Expected **409** `{ "message": "Email is already registered" }`

### A3. Login with correct credentials
- **POST** `{{baseUrl}}/auth/login`
```json
{ "email": "anu@example.com", "password": "Test@1234" }
```
- Expected **200**: `message`, `token` (long string), `user`. Copy the token. Log in as Priya too.

### A4. Login with incorrect credentials
- Same URL, wrong password. Expected **401** `{ "message": "Invalid email or password" }`
- Extra: empty body -> **400**; short password on register -> **400**.

---
## B. Medicine tests (as Anu)
Headers for all: `Authorization: Bearer <tokenAnu>`, `Content-Type: application/json`

### B1. Add medicine
- **POST** `{{baseUrl}}/medicines`
```json
{ "medicineName": "Paracetamol", "dosage": "1 tablet", "date": "2026-12-16", "time": "09:00", "notes": "After food" }
```
- Expected **201**: `message` and the `medicine` object with `status: "Pending"` and a `user` id. Copy the medicine `_id` as `medId`. Add "Vitamin C" too.

### B2. Get all medicines
- **GET** `{{baseUrl}}/medicines` -> **200** `{ "count": 2, "medicines": [ ... ] }` (only Anu's)

### B3. Get medicine by ID
- **GET** `{{baseUrl}}/medicines/{{medId}}` -> **200** `{ "medicine": { ... } }`

### B4. Update medicine
- **PUT** `{{baseUrl}}/medicines/{{medId}}`
```json
{ "medicineName": "Paracetamol", "dosage": "2 tablets", "date": "2026-12-16", "time": "10:30", "notes": "Updated note" }
```
- Expected **200** with the updated medicine. (PUT needs all four required fields, otherwise **400**.)

### B5. Mark as Taken
- **PATCH** `{{baseUrl}}/medicines/{{medId}}/taken` (no body) -> **200**, `medicine.status` is `"Taken"`.

### B6. Delete medicine
- **DELETE** `{{baseUrl}}/medicines/{{medId}}` -> **200** `{ "message": "Medicine deleted successfully" }`. Repeat -> **404**.

### B7. Validation
- POST with `"medicineName": ""` -> **400** "Medicine name is required"
- POST with `"time": "9am"` -> **400** "A valid time (HH:mm) is required"

---
## C. Security tests

### C1. No JWT
- **GET** `{{baseUrl}}/medicines` with no Authorization header -> **401** `{ "message": "Not authorized: token missing" }`

### C2. Invalid JWT
- Header `Authorization: Bearer abc.def.ghi` -> **401** `{ "message": "Not authorized: invalid or expired token" }`

### C3. Another user's medicine
1. Anu adds a medicine; copy its `_id` as `anuMedId`.
2. Login as Priya.
3. **GET / PUT / PATCH `/taken` / DELETE** `{{baseUrl}}/medicines/{{anuMedId}}` with `Bearer <tokenPriya>`.
4. Expected: **404** `{ "message": "Medicine not found" }` for all four.
5. Log in as Anu again and confirm the medicine is unchanged.

### C4. One user's list never contains another user's data
- Priya adds "Calcium" and "Sample Medicine".
- **GET** `/medicines` as Priya -> only her two. **GET** as Anu -> only Anu's. Neither list contains the other's items.

### C5. User id cannot be forged
- POST a medicine as Anu with an extra field `"user": "<Priya's id>"`. Expected **201**, but the saved `user` is **Anu's** id (the backend ignores the body value). Confirm by GET as Priya: it is not in her list.

### C6. Password never exposed
- Check responses of register, login and medicines: no `password` field anywhere. In Atlas, the stored password starts with `$2a$` (bcrypt hash).

---
## Results table (fill in as you test)
| Test | Expected | Actual | Pass |
|---|---|---|---|
| A1 Register | 201 | | |
| A2 Duplicate | 409 | | |
| A3 Login OK | 200 + token | | |
| A4 Login wrong | 401 | | |
| B1-B6 CRUD + Taken | 201/200/200/200/200/200 | | |
| C1 No JWT | 401 | | |
| C2 Bad JWT | 401 | | |
| C3 Other user | 404 | | |
| C4 Lists isolated | own only | | |
