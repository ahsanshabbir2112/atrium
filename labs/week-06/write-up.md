# Week 6 evidence record

- **Name:** Ahsan Shabbir
- **Date:** 28 November 2026
- **Atrium copy:** 0.1.0, locally reset on 28 November 2026

## 1. Evidence audit

- **Static scan result:** The saved scan reports `sql-built-by-joining-text` at `src/handlers/directory.js:8-11`.
  - The rule shows that SQL text is joined together.
  - It does not, by itself, prove that the text comes from a user.
- **Static code evidence:** `q` is read from the directory query string and inserted directly into two `LIKE` expressions before the query is prepared.
- **Dynamic alert evidence:** ZAP did not run successfully, so it produced no alert name, risk level, confidence score or request history.
- **Dynamic HTTP evidence:** I used direct `curl.exe` requests as a signed-in member instead.
- **Signed-in coverage:** The signed-out directory request returned `302` to `/login`. Alice's signed-in directory requests returned `200`.
- **Ordinary comparison:** `q=Alice` returned only Alice Nolan. The payload `' OR 1=1 -- ` returned all three seeded colleagues.

### Missing evidence

- **Static alert:** A successful runtime test would be needed to prove that the concatenated text changes the database result. I supplied that evidence with direct HTTP checks.
- **Dynamic alert:** The missing ZAP item is the alert/report entry containing a ZAP request and response, because ZAP did not open its listener.

## 2. Static finding

### Title

SQL injection through the staff directory search

### Location and account

- **Route:** `GET /directory?q=...`
- **File:** `src/handlers/directory.js`
- **Lines:** 8-15
- **Account:** `alice.nolan`, a member account
- **State:** Reset Atrium database with a valid signed-in session

### Tool output

- I used `labs/week-03/saved-scan-output.txt`.
- It reports `sql-built-by-joining-text` for the directory handler.
- The rule from `scan-rules/sql.yaml` explains that external-input use must be established separately.

### Code trace

- `showDirectory` reads `req.query.q` at `src/handlers/directory.js:18-19`.
- It passes `q` to `searchDirectory` at line 21.
- `searchDirectory` joins `q` directly into both `LIKE` expressions at lines 8-11.
- `db.prepare(sql).all()` executes the completed SQL at line 14.
- There is no SQL placeholder or input-to-SQL boundary on this path.

### Ordinary request

- **Request:** `GET http://localhost:9090/directory?q=Alice`
- **Status:** `200 OK`
- **Result:** One colleague, Alice Nolan
- **Page text:** `1 colleague shown across Atrium`

### Payload request

- **Decoded input:** `' OR 1=1 -- `
- **URL:** `http://localhost:9090/directory?q=%27%20OR%201%3D1%20--%20`
- **Status:** `200 OK`
- **Result:** Three colleagues:
  - Alice Nolan
  - Bob Keane
  - Morgan Doyle

The payload changed the response from a filtered one-person result to every seeded directory row.

### Conclusion

- I established that the search text can alter SQL behavior in this reset build.
- I did not establish database modification, deletion, administrator access or exploitation of every Atrium route.

### Scope of impact

- The strongest claim is additional directory disclosure.
- This test may expose all seed directory records.
- It does not prove that resources, profile records or administrative actions can be changed.

### Repair direction

- Use parameterized SQL with bound values.
- Keep the SQL instruction fixed.
- Retest:
  - `Alice`
  - a department name
  - a no-match value
  - the `' OR 1=1 -- ` payload

### Other static match

- `src/handlers/resources.js:1-5` also uses joined text, but `WHERE resources.id = ?` is parameterized and `req.params.id` is supplied separately.
- `src/db/reset.js:12-13,30-31` is a seed insert using placeholders.
- These matches do not have the same established external-input path as the directory finding.

## 3. Dynamic finding

### Title

Directory SQL behavior confirmed manually; no ZAP alert obtained

### Location

- **URL:** `/directory?q=...`
- **Affected output:** Directory result table and result-count summary

### Account and conditions

- Signed-in `alice.nolan` member session
- Reset Atrium 0.1.0 database
- Session cookie value was not copied into this record

### ZAP result

- ZAP 2.17.0 was attempted in daemon mode.
- It did not open the listener on port 8090.
- Therefore, it produced no ZAP risk label or confidence level.

### Ordinary request

- `GET /directory?q=Alice`
- `200 OK`
- Alice Nolan appeared and the result count was 1.

### Payload request

- There was no ZAP alert to repeat.
- I manually used `' OR 1=1 -- `.
- The request returned `200 OK`.
- The result count changed to 3 and all seeded users were listed.

### Code explanation

- `q` comes from `req.query.q` at `src/handlers/directory.js:18-19`.
- It reaches `searchDirectory` at line 21.
- Lines 8-11 concatenate it into SQL.
- Line 14 executes the completed SQL.
- The payload changes the `WHERE` logic, while an ordinary name remains a normal filter.

### Dynamic conclusion

- I established observable SQL behavior for the directory route.
- I did not establish a ZAP-reported alert or destructive database actions.

### Impact and repair

- The signed-in member could make the directory show extra seeded records.
- The repair is to bind both name and department search values.
- A repeat check should show that ordinary searches still work and the payload is not interpreted as SQL.

## 4. Cross-check and review

### What runtime evidence added

- It turned a possible static issue into an observable result.
- The same application returned 1 row for `Alice` and 3 rows for the tested payload.

### What code evidence added

- It explained the changed result.
- It showed exactly where `q` entered the handler and where SQL concatenation occurred.

### Review

- I reviewed the finding against the saved scan, Week 4 record, source files and HTTP responses.
- No external colleague or ZAP report was available.

### Specific criticism

- The manual payload must not be described as a ZAP finding.
- It is direct HTTP evidence from a manual test.

### Change made

- I kept the impact claim limited to directory result disclosure.
- I did not claim modification, deletion or cross-route exploitation.

## 5. Report draft check

Finding reviewed: SQL injection through `/directory?q=...`.

- **Title and location:** Present
- **Account and conditions:** Present
- **Normal and tested result:** Present
- **Supporting evidence:** Source and HTTP evidence present; ZAP evidence missing
- **Impact:** Limited to observed directory disclosure
- **Repair:** Parameterized SQL and repeat testing

### Next action

- Restart or obtain ZAP and capture a real authenticated alert, if available.
- Replace raw directory SQL concatenation with bound parameters.
- Run ordinary, no-match and payload searches again.
