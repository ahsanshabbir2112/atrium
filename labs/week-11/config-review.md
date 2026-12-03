# Week 11 configuration review

- **Name:** Ahsan Shabbir
- **Date:** 3 December 2026

## 1. Baseline session

- **Account:** `alice.nolan`
- **Requests:** `POST /login`, followed by `GET /dashboard`
- **Login result:** `302 Found` to `/dashboard`
- **Dashboard result:** `200 OK`
- **Cookie name:** `connect.sid`
- **Cookie value:** Hidden

### Cookie attributes

- HttpOnly: **No**
- SameSite: **No attribute**
- Secure: **No**

### Source

- Session signing value: `src/config/session.js:5-6`
- Cookie settings: `src/config/session.js:8-12`
- Express setup: `src/app.js:26-27`

### Source/runtime agreement

The source and login response agree:

- The source sets `httpOnly: false`
- It sets `sameSite: false`
- It sets `secure: false`
- The emitted cookie contained `Path=/` but none of those protections

## 2. Failed request and risks

- **Account:** `alice.nolan`
- **Payload:** `' OR 1=1 -- `
- **Request:** `GET /directory?q=%27%20OR%201%3D1%20--%20`
- **Status:** `200 OK`
- **Body:** Normal directory HTML showing all three seeded users
- **Error handler:** `src/middleware/errors.js:10-13`

| Item | Possible consequence | What I observed |
|---|---|---|
| Hard-coded session value | Someone with the source copy could know the signing value and potentially forge or alter sessions | The value is literal in source; no forgery was demonstrated |
| Cookie flags | Script or network behavior could expose or misuse a session cookie in the presence of another weakness | The login cookie had no HttpOnly, SameSite or Secure attribute |
| Error response | Server errors could reveal message or stack details | The handler sends message and stack text; no stack disclosure was triggered locally |

- GitHub Copilot was used for lab drafting.
- I checked whether the source settings matched the fresh login response.
- That claim was correct.

## 3. Session value repair

- **File/lines changed:** None
- **Environment variable name:** `ATRIUM_SESSION_SECRET`
- **Missing/short value behavior:** No current validation exists
- **Evidence:** `src/config/session.js:5` contains a fixed literal
- **npm test:** 22 passed, 0 failed
- **Fresh sign-in:** The baseline Alice login and dashboard still worked
- **Source view:** A source reader can see the literal signing value
- **Real exposure:** A real repair would require:
  - A secret outside source
  - Startup validation
  - Adequate minimum strength
  - Secret rotation
  - A new deployment

## 4. Cookie setting repair

- **File/lines changed:** None
- **Proposed changes:**
  - `httpOnly: true`
  - `sameSite: "lax"` or a stricter setting
  - `secure: true` for HTTPS
- **Remaining risk:** No repair was made, so the baseline cookie settings remain.

| State | Login status | HttpOnly | SameSite | Secure | Dashboard |
|---|---|---|---|---|---|
| Before | 302 | No | No | No | 200 |
| After | Not tested | Unchanged | Unchanged | Unchanged | Not tested |

### Local HTTP versus HTTPS

- A local HTTP deployment cannot use HTTPS-only cookies effectively.
- A public HTTPS deployment should set `secure: true`.
- This is a deployment configuration decision, not just a source change.

## 5. Cryptographic choices

| Situation | Choice | Purpose | Secret or value |
|---|---|---|---|
| Check a stored login password | Hashing, scrypt | Verify password later without plaintext storage | Derived password hash and salt |
| Send a confidential report | Encryption/TLS | Protect content in transit | Report content |
| Check token issuer or changes | Signing | Verify integrity and origin | Private signing key |
| Check package origin | Signing and public verification | Authenticate package and publisher | Private signing key |

- Algorithms and public verification keys may be public.
- Session secrets and private signing keys must remain secret.
- Hiding an algorithm does not repair an exposed key.

## 6. Verification and limits

| Claim | Evidence | Limitation |
|---|---|---|
| Signing value outside source | Not established | The source still contains a literal |
| Startup requires a value | Not established | No missing-variable test was run |
| Ordinary sign-in works | 22 tests pass; Alice baseline sign-in worked | The test suite does not verify a repair |
| Browser received new cookie flags | Not established | No after-edit cookie response exists |

### Public deployment checks still needed

- HTTPS and proxy setup
- Environment secret storage
- Cookie path and domain
- SameSite behavior
- Browser testing
- Secret rotation

## Optional: error response

- **Change made:** None
- **Malformed request:** Not triggered
- **Ordinary directory:** Returned 200 with the directory page
- **Diagnostic detail:** `src/middleware/errors.js:10-13` can return message and stack text
- A safer production design keeps diagnostics in server logs and returns a generic error page or API response.
