# Week 7 API investigation

- **Name:** Ahsan Shabbir
- **Date:** 28 November 2026
- **Address:** `http://localhost:9090`
- **Atrium copy:** 0.1.0, reset on 28 November 2026

## 1. Original profile request

- **Account:** `alice.nolan`, member role
- **Page:** `/profile`
- **JavaScript:** `public/js/profile.js:4-5` reads the hidden `userId` and requests `/api/profile/{id}`.
- **Request:** `GET /api/profile/17`
- **Session cookie:** Present in the signed-in request; the value was hidden.
- **Response:** `200 OK`, `application/json`
- **Returned fields:** ID, username, display name, email, department, role and biography
- **Meaning:** The page API asked for Alice's complete profile record identified by ID 17.

## 2. Replayed and changed requests

| Request | Session account | Status | Meaningful result |
|---|---|---|---|
| `GET /api/profile/17` | Alice | 200 | ID 17, Alice Nolan |
| `GET /api/profile/18` | Alice | 200 | ID 18, Bob Keane |

- I changed only the ID in the path:
  - `17` was changed to `18`.
- Alice's session, HTTP method and route remained the same.
- The `/18` response included Bob's username, email, department, role and biography.
- I identified Bob from the returned fields and the reset seed data in `src/db/seed-data.js`.

### Comparison

- Alice was authenticated, but the API did not enforce an owner-only rule.
- The same Alice session successfully read another member's profile.

## 3. Requests without sign-in

- I made the check without an Atrium cookie.
- `GET /api/profile/17` returned:
  - `401 Unauthorized`
  - `{"error":"You need to sign in to use this part of Atrium."}`
- `GET /profile` returned:
  - `302 Found`
  - `Location: /login`

### What this establishes

- Authentication is required by both the profile API and HTML profile page.

### What it does not establish

- Authentication does not prove that a member may only read their own profile.
- It also does not prove that every role-restricted route is protected.

## 4. Administration page and API

| Account | Request | Status | Result |
|---|---|---|---|
| Alice | `GET /admin/users` | 403 | `Administrators only.` |
| Alice | `GET /api/admin/users` | 200 | JSON list for IDs 17, 18 and 99 |
| Morgan | `GET /admin/users` | 200 | Administration HTML page |
| Morgan | `GET /api/admin/users` | 200 | Same three-account JSON list |

- Morgan's administration page makes `GET /api/admin/users` from `public/js/admin-users.js:3-4`.
- The server should allow Morgan and deny Alice on both routes.
- The HTML route correctly denied Alice.
- The API route incorrectly returned account data to Alice.

### Route decision point

- `/admin/users` uses `requireAdmin`.
- `/api/admin/users` uses only `requireAuth`.
- A navigation link is not an authorization check because it can only hide or show a link.

## 5. Security conclusions

### Profile request

- Alice's own profile request returned `200`.
- Changing the ID to Bob's ID returned `200` and Bob's profile fields.
- The server needs to decide whether owner-only access is the intended rule.
- This lab establishes cross-profile disclosure, not profile modification.

### Administration request

- Alice received `403` from `/admin/users`.
- The same Alice received `200` from `/api/admin/users`.
- The API route should use `requireAdmin`, not only `requireAuth`.

### Directory comparison

- The signed-in directory already shows:
  - Name
  - Department
  - Email
  - Role
- The profile API adds:
  - Username
  - Biography
- The accounts API adds:
  - Account IDs
  - Usernames
  - Account summaries

This limits my impact claim to information disclosure. It does not prove privilege escalation or database modification.

### Evidence still uncertain

- A profile `POST` test would be needed to determine whether cross-account profile updates are possible.
- I did not run that test.

### Review

- I checked the cross-profile claim by changing only the ID from 17 to 18.
- Alice remained the same signed-in account.
- HTTP `200` and Bob's fields supported the missing authorization claim.

## Optional checks

- `GET /api/profile/4242` as Alice:
  - `404 Not Found`
  - `{"error":"There is no colleague with that id."}`
- Both API routes call `requireAuth` in `src/routes/api.js`.
- `/admin/users` calls `requireAdmin` in `src/routes/admin.js`.
- Source explains the mismatch, while the recorded HTTP responses confirm it.
