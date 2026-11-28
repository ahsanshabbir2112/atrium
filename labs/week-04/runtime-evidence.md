# Week 4 runtime evidence

- **Name:** Ahsan Shabbir
- **Date:** 28 November 2026
- **Atrium address:** `http://localhost:9090`
- **ZAP result:** ZAP 2.17.0 was attempted in daemon mode on `127.0.0.1:8090`, but it did not open a listening API port. I could not obtain a spider or active-scan alert, so I used direct HTTP checks instead of inventing a ZAP result.

## 1. Coverage before sign-in

- **Account state:** Signed out, with no Atrium session cookie
- **Spider coverage:** ZAP did not complete a spider run
- **Direct request:** `GET http://localhost:9090/directory`
- **Status and redirect:** `302 Found`, with `Location: /login`
- **Final page:** The login page
- **What could not be tested:** Authenticated route discovery and whether ZAP could follow the form login
- **Other limitation:** ZAP could not test active content beneath authorization

### Routes reached directly

- `/directory` was reached but required sign-in.
- `/dashboard` was also checked as signed out and was not authorized.

## 2. Coverage after sign-in

- **Seeded account:** `alice.nolan`
- **Password:** Not repeated here
- **ZAP dashboard result:** ZAP did not complete the proxy run, so ZAP History has no result for this account
- **ZAP directory search:** No ZAP request was available for `/directory?q=Alice`
- **Direct routes reached:** `/dashboard` and `/directory?q=Alice` returned `200`
- **Protected directory route:** `/directory` also required a session and became available after sign-in

### Change in coverage

- Before sign-in, protected routes redirected to `/login`.
- After sign-in, `/dashboard` and `/directory` became reachable.
- Login changed the browser state from unauthenticated to authenticated.

### Intended active-scan scope

- The intended target was `http://localhost:9090/directory*`.
- `/login` and `/logout` would remain outside the active-scan scope.
- No ZAP active scan actually ran.

## 3. Scanner alert

- **ZAP alert:** Not obtained
- **Risk and confidence:** Not available
- **Affected method and URL:** The manual test used `GET /directory?q=...`
- **ZAP input:** ZAP sent no tested payload
- **Manual response:** `200 OK`; the result changed from 1 colleague to 3 colleagues
- **Where evidence was seen:** Direct `curl.exe` requests and rendered HTML on localhost
- **ZAP History:** No matching request or response exists

### Important limitation

- The SQL-injection-like result is a manual finding.
- It is not a ZAP-reported alert.

## 4. Manual comparison

### Ordinary search

- **Account:** `alice.nolan`
- **Method and URL:** `GET http://localhost:9090/directory?q=Alice`
- **Status:** `200 OK`
- **Redirect:** None
- **Visible result:** `1 colleague shown across Atrium`
- **Name shown:** Alice Nolan
- **Summary:** "Showing colleagues matching Alice"

### Payload test

- **Account:** `alice.nolan`
- **Method and URL:** `GET http://localhost:9090/directory?q=%27%20OR%201%3D1%20--%20`
- **Decoded input:** `' OR 1=1 -- `
- **Status:** `200 OK`
- **Redirect:** None
- **Visible result:** `3 colleagues shown across Atrium`
- **Names shown:**
  - Alice Nolan
  - Bob Keane
  - Morgan Doyle

### Did the alert observation repeat?

- There was no ZAP alert to repeat.
- The manual test showed a consistent and substantial result-set difference.

## 5. Conclusion

### What this evidence proves

- The signed-in `q` parameter is part of a SQL `WHERE` expression.
- The reset build changed from 1 directory result for `Alice` to 3 results for the tautology payload.
- This proves observable SQL behavior for this route and account.

### What this evidence does not prove

- It does not prove modification or deletion.
- It does not prove administrator access.
- It does not prove cross-account damage.
- It does not prove data extraction beyond the directory response.
- It does not prove that every route is vulnerable.

## 6. Short finding

On `/directory?q=...`, Alice's signed-in `GET` request changed from 1 result for `Alice` to 3 results for `' OR 1=1 -- `.

- Both requests returned `200`.
- Neither request redirected.
- The change suggests that `q` affects SQL query logic instead of being used only as ordinary text.
- Wider database impact was not tested.
- The repair is to use parameterized SQL with bound values.

## Optional

### Signed-in page checked

- `/dashboard` and `/directory` were reached directly.
- ZAP did not complete, so there is no complete spider route list to compare.

### Coverage conclusion

- Authentication can reveal routes and states that an unauthenticated or incomplete spider misses.
- Direct browser or HTTP evidence is useful when ZAP is unavailable or incomplete.
