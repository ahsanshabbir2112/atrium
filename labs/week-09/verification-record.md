# Week 9 verification record

- **Name:** Ahsan Shabbir
- **Date:** 28 November 2026
- **Before copy:** Atrium 0.1.0 reset copy
- **After copy:** No repaired copy; the reset copy remained unchanged

## 1. Claim

Directory search text must remain a bound LIKE value and must never become part of the SQL instruction.

## 2. Original evidence and change

- **Account:** `alice.nolan`
- **Route:** `GET /directory?q=...`
- **Original payload:** `' OR 1=1 -- `
- **Original status and rows:** 200, with Alice, Bob and Morgan
- **Source:** No file was changed.
- **Intended fix:** Fixed SQL with bound parameters

## 3. Original check repeated

- I repeated the payload with the same Alice account.
- **Request:** `GET /directory?q=%27%20OR%201%3D1%20--%20`
- **Expected if repaired:** The text should return no unintended extra rows.
- **Actual:** 200, with all three seeded users.
- **Difference:** None; the original behavior remained.

## 4. Targeted verification

| Search | Expected | Actual | Result |
|---|---|---|---|
| `' OR 1=1 -- ` | No extra rows | Alice, Bob and Morgan | Not repaired |
| `Alice` | Alice Nolan only | Alice Nolan only | Pass |
| `Operations` | Alice Nolan only | Alice Nolan only | Pass |
| `Zawadzki` | Empty state | Empty state | Pass |

The tautology check would fail on the original handler because it can expand the `WHERE` condition.

## 5. Rescan

- ZAP did not run.
- No repaired static or dynamic rescan was available.
- The saved static finding remains at `src/handlers/directory.js:8-11`.
- A static scan can identify code shape but cannot prove exploitability.
- ZAP would also need to reach the directory as a signed-in user before it could support a dynamic alert.

## 6. Ordinary behavior and related route

- **Name search:** `Alice` returned 1 row.
- **Department search:** `Operations` returned 1 row.
- **No-match search:** `Zawadzki` returned 0 rows.
- **Empty search:** Not separately checked manually.
- **npm test:** 22 passed, 0 failed.
- **Related route:** `GET /api/profile/18` as Alice returned Bob's profile.
- **Code path:** `requireAuth` was used, but the handler did not compare the requested ID with the signed-in user.

## 7. Final judgement

**Not repaired.**

- The original comparison still expands to 3 rows.
- Ordinary name, department and no-match behavior still work.
- The npm test suite passes, but it does not contain the tautology regression test.
- The claim reaches only this reset directory route.

## 8. Residual risk

- Profile-ID authorization remains unresolved.
- The admin API can be called by a member.
- ZAP and a repaired rescan remain missing.
- Another engineer should add parameterized SQL and owner/admin authorization tests.
