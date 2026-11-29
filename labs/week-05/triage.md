# Week 5 cross-tool triage

- **Name:** Ahsan Shabbir
- **Date:** 28 November 2026
- **Atrium address:** `http://localhost:9090`
- **Atrium copy:** 0.1.0, reset on 28 November 2026

## 1. Scan coverage and sources

### Static evidence

- The saved scan run reports three matches for `sql-built-by-joining-text`.
- The matches are:
  - `src/db/reset.js`
  - `src/handlers/directory.js`
  - `src/handlers/resources.js`
- I reran `npm run scan`, but it returned exit 7 without a usable replacement report.
- I kept the saved run as static evidence.

### Runtime evidence

- ZAP 2.17.0 was attempted in daemon mode.
- It did not open a listening API port.
- I used direct `curl.exe` checks instead.
- I also retained the Week 4 runtime record.

### Signed-in account

- I used `alice.nolan`, a staff/member account.
- I do not repeat the password here.

### Protected-route evidence

- Signed out, `GET /directory` returned `302` with `Location: /login`.
- As Alice, `GET /directory?q=Alice` returned `200`.
- The response showed `1 colleague shown across Atrium`.

### ZAP active-scan scope

- No ZAP active scan ran.
- The intended target was `http://localhost:9090/directory*`.
- `/login` and `/logout` would have remained outside that scope.

### Missing scan reproduction

- ZAP could not reproduce Z1.
- I sent the tautology manually as Alice:
  - `GET /directory?q=%27%20OR%201%3D1%20--%20`
- The response returned `200` with all three seeded users instead of one.

## 2. The queue

| ID | Status | Evidence or missing check | Overlap | Action |
|---|---|---|---|---|
| S1 | Supported | `src/handlers/directory.js:8-11` concatenates `q` into SQL. Lines 14-15 prepare and execute the query. Manual runtime tests showed that the result set changes. | Z1 concerns the same directory path. | Investigate now |
| S2 | Ruled out | `src/db/reset.js:12-13` uses placeholders and binds values at lines 30-31. The request never supplies these values. | Separate seed-initialization path | Close |
| S3 | Ruled out | `src/handlers/resources.js:1-5` joins text for readability, but `WHERE resources.id = ?` is parameterized. Line 16 passes `req.params.id` separately. | Separate resource-detail path | Close |
| Z1 | Supported | Alice's ordinary search returned 1 colleague. The tautology request returned 200 and 3 colleagues. ZAP did not produce this alert, so this is direct HTTP evidence. | S1 | Investigate now |
| Z2 | Needs review | ZAP did not run, so Z2 has no alert, request or response. A scoped authenticated ZAP run would settle it. | Unknown until Z2 is identified in the assigned report | Later |
| Z3 | Needs review | ZAP did not run, so Z3 has no scanner or runtime evidence. The Z3 alert definition is needed before a meaningful HTTP/source check. | Unknown until Z3 is identified | Later |
| Z4 | Needs review | ZAP did not run, so Z4 has no evidence. It cannot be marked supported or ruled out responsibly. | Unknown until Z4 is identified | Later |
| Z5 | Needs review | Source shows the cookie is not HttpOnly, SameSite or Secure. The login response also omitted those attributes. ZAP was unavailable, so Z5 itself remains unconfirmed. | It may overlap with cookie-related Z2-Z4 entries | Later |

## 3. Priority matters

### First: directory SQL behavior

- **Queue IDs:** S1 and Z1
- **Account/place:** `alice.nolan` on `/directory?q=...`
- **Source:** `src/handlers/directory.js:8-11`
- **Why first:** It is the only directly confirmed issue that changes a protected page's result set.
- **Possible effect:** Additional directory records may be exposed.
- **Uncertainty:** Wider database or cross-route impact was not tested.
- **Next check:** Repeat ordinary, no-match and tautology searches, then repair the query using bound parameters and retest.

### Second: session cookie settings

- **Queue ID:** Z5
- **Account/place:** Alice's login and session cookie
- **Source:** `src/config/session.js:8-12`
- **Why second:** Source and runtime evidence agree, but ZAP did not confirm Z5.
- **Possible effect:** Session-cookie exposure may increase in a browser or network scenario.
- **Uncertainty:** No XSS or public-deployment test was completed.
- **Next check:** Obtain ZAP or independent response-header evidence, then decide the correct cookie settings for local HTTP and public HTTPS deployments.

### Third: unconfirmed ZAP entries

- **Queue IDs:** Z2-Z4
- **Place:** Unknown until the assigned alert names are identified
- **Why third:** There is no ZAP report or response evidence.
- **Uncertainty:** The entries cannot be classified safely.
- **Next check:** Obtain the ZAP report and repeat each alert against an authenticated scoped target.

## 4. Exclusion or combination

- **Entry:** S2
- **Decision:** Close as a rule-match false positive.
- **Evidence:** `src/db/reset.js:12-13` contains placeholders, and lines 30-31 pass values separately.
- **Scope:** It is seed initialization, not an HTTP request path.
- **Reopen if:** Seed code stops using placeholders or externally controlled values are passed to this SQL path.

## 5. Static/runtime comparison

### Semgrep entry

- **Entry:** S1
- **Code observation:** `src/handlers/directory.js:8-11` inserts `q` directly into SQL.
- **Conclusion:** Search text is not kept separate from the database instruction.

### ZAP-equivalent entry

- **Entry:** Z1
- **Ordinary request:** `q=Alice` returned `200` and 1 colleague.
- **Payload request:** `' OR 1=1 -- ` returned `200` and 3 colleagues.
- **No redirect:** Both responses reached the directory page directly.

### Same underlying matter?

- Yes.
- Both concern the `/directory?q=...` path and the user-controlled `q` value.

### What it does not prove

- Neither evidence proves a ZAP finding.
- Neither proves modification, deletion, privilege escalation or impact outside the directory.

## 6. Finding for a colleague

### Finding

- At `/directory?q=...`, the signed-in member `alice.nolan` can change the response from 1 result for `Alice` to 3 seeded colleagues using `' OR 1=1 -- `.
- The relevant code concatenates `q` directly into SQL in `src/handlers/directory.js:8-11`.
- This suggests possible additional directory-record disclosure.
- The wider impact was not tested.
- ZAP was unavailable, so Z1 and S1 are not a ZAP-confirmed finding.
- The repair is to replace concatenation with bound parameters for name and department searches, then repeat ordinary and payload tests.

### Evidence

- `labs/week-03/saved-scan-output.txt`
- `src/handlers/directory.js:8-15`
- `labs/week-04/runtime-evidence.md`
- Direct `GET /directory?q=Alice`
- Direct `GET /directory?q=%27%20OR%201%3D1%20--%20`

## Optional

### What source shows

- `src/config/session.js` shows that HttpOnly, Secure and SameSite are disabled.
- It also reveals the literal session signing value.
- The Z5 HTTP response cannot show why the configuration was set or the source secret.

### What the response confirms

- The login response confirms that a running reset build issued `connect.sid`.
- It confirms the cookie path and missing baseline attributes.
- Source inspection alone does not prove that the server actually emitted the cookie.
