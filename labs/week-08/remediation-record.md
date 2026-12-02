# Week 8 remediation record

- **Name:** Ahsan Shabbir
- **Date:** 28 November 2026
- **Atrium copy:** 0.1.0, reset copy

## 1. Before evidence

- **Page:** Staff directory
- **Route:** `GET /directory?q=...`
- **Account:** `alice.nolan`
- **Earlier source:** The saved static scan and my Week 4 HTTP evidence

### Searches

| Purpose | Search text | Status | Result |
|---|---|---|---|
| Ordinary | `Alice` | 200 | Alice Nolan, 1 row |
| No match | `Zawadzki` | 200 | Empty state, 0 rows |
| Comparison | `' OR 1=1 -- ` | 200 | Alice, Bob and Morgan, 3 rows |

### Comparison

- The ordinary search filtered normally.
- The payload returned unrelated seed users.
- This proves that the search text can affect SQL behavior on this route.
- It does not prove database modification or impact outside the directory.

## 2. Root cause

- `req.query.q` enters `showDirectory` at `src/handlers/directory.js:18-19`.
- `showDirectory` passes `q` to `searchDirectory` at line 21.
- `searchDirectory` concatenates `q` into both `LIKE` expressions at lines 8-11.
- `db.prepare(sql).all()` executes the completed SQL at line 14.

### Missing control

- The SQL instruction is not fixed.
- Search text is not supplied as a bound value.

### Visible result versus root cause

- The visible extra rows are the result of altered SQL logic.
- The underlying cause is unsafe SQL construction.

## 3. Security property and useful behavior

### Security property

Directory search text must always remain data and must never become part of the SQL instruction.

### Behavior to preserve

- Name searches such as `Alice` and `Keane`
- Department searches such as `Operations`
- No-match searches with a clear empty state
- Empty searches that list the directory normally

## 4. Candidate fixes

| Candidate | Location | Effect | Decision |
|---|---|---|---|
| Parameterized `LIKE` queries | `searchDirectory` | Separates data from SQL and preserves ordinary search | Preferred |
| Reject SQL characters | Route or handler input boundary | May reject valid apostrophes and does not solve the design | Rejected |
| Escape quotes | Before SQL concatenation | Brittle and not a complete parameter fix | Rejected |

- GitHub Copilot was used for earlier lab analysis, but I checked the source and runtime behavior myself.
- I rejected quote rejection because a general allow-list would not address SQL construction.
- Bound parameters keep the SQL instruction fixed and preserve flexible LIKE searches.

## 5. Change made

- **No source change was made.**
- `src/handlers/directory.js:8-14` remains unchanged.
- The planned repair is to use `?` placeholders and pass wildcard-wrapped search values to `.all(...)`.
- The repair plan does not cover profile access, administrator access or session settings.

## 6. First checks

- **Ordinary search:** Baseline `Alice` returned 200 and 1 row.
- **No-match search:** Baseline `Zawadzki` returned 200 and the empty state.
- **Comparison search:** Baseline payload remained at 200 with 3 rows.
- **Empty search:** Not separately retested in this session.
- **npm test:** 22 passed, 0 failed.
- **Static rescan:** No successful repaired rescan was available.

## 7. Handoff

- The reset build still demonstrates the directory SQL issue.
- The next checks should include name, department, no-match and tautology searches.
- I would add an automated test that signs in Alice and sends the tautology payload.
- The test should fail on the original handler because Bob and Morgan would be returned unexpectedly.

## 8. Document description check

- No resource description repair or temporary page change was completed.
- Therefore, this record makes no claim about the list/detail description output.
