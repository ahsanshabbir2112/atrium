# Week 10 access control review

- **Name:** Ahsan Shabbir
- **Date:** 28 November 2026

## 1. Profile rule

- **Principal:** Signed-in Atrium member
- **Action:** Read a profile record
- **Resource:** Profile ID in `/api/profile/:id`
- **Context:** The session supplies the signed-in identity
- **Testable rule:** A member may read their own profile. Reading another member's profile needs a separate documented rule.

## 2. Profile requests before the change

| Account | Request | Status | Response details |
|---|---|---|---|
| Alice | `GET /api/profile/17` | 200 | Alice Nolan |
| Alice | `GET /api/profile/18` | 200 | Bob Keane |
| Bob | `GET /api/profile/18` | 200 | Bob Keane |

- Alice could read Bob's profile by changing the ID.
- Bob could read his own profile.
- The server enforced authentication, but not an owner-only profile rule.

## 3. Route and decision point

- **Route:** `src/routes/api.js:6`
- **Signed-in identity:** `requireAuth` reads `req.session.user.id`.
- **Requested ID:** `req.params.id` in `src/handlers/api.js:12`.
- **Record lookup:** `PROFILE_QUERY` uses `WHERE id = ?`.
- **Missing decision:** The handler does not compare the requested ID with `req.currentUser.id`.
- **Source/request connection:** The live Alice request to `/api/profile/18` confirmed that source behavior.

## 4. Administrator operation

My rule: Only a user with role `admin` may open `/admin/users` or call `/api/admin/users`.

| Account | Request | Status | Account data returned? |
|---|---|---|---|
| Alice | `GET /admin/users` | 403 | No |
| Alice | `GET /api/admin/users` | 200 | Yes |
| Morgan | `GET /admin/users` | 200 | Page shell |
| Morgan | `GET /api/admin/users` | 200 | Yes |

- `/admin/users` calls `requireAdmin`.
- `/api/admin/users` calls only `requireAuth`.
- The navigation link cannot enforce authorization; direct HTTP requests did.

## 5. Profile repair

- **File changed:** None
- **Current decision:** Authentication is checked, but requested ID and session ID are not compared.
- **Route tested:** `/api/profile/:id`

| Account | Request | Status | Result |
|---|---|---|---|
| Alice own | `GET /api/profile/17` | 200 | Alice |
| Alice other | `GET /api/profile/18` | 200 | Bob |
| Bob own | `GET /api/profile/18` | 200 | Bob |
| No account | `GET /api/profile/17` | 401 | Sign-in required |

- Alice's `/profile` page still displayed her details.
- **npm test:** 22 passed, 0 failed.
- The existing suite does not test Alice requesting Bob's profile.
- I can claim authentication works and cross-profile disclosure remains unresolved.

## Optional: profile form

- The hidden `userId` field chooses the row for `POST /profile`.
- I did not run a reversible cross-account POST test.
- I did not change any biography value.
- The local database was reset after manual checks.
