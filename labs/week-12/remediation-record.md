# Week 12 remediation record

- **Name:** Ahsan Shabbir
- **Date:** 3 December 2026
- **Atrium copy:** 0.1.0 reset copy
- **Earlier repairs:** None applied

## 1. Chosen route

- **Choice:** A - directory SQL remediation
- **Account:** `alice.nolan`
- **Request:** `GET /directory?q=...`

### Security property

Search text must remain a bound database value and must never become part of the SQL instruction.

### Behavior to preserve

- Name and department searches
- No-match empty state
- Ordinary empty search behavior

## 2. Before evidence

| Case | Input | Status | Meaningful result |
|---|---|---|---|
| Ordinary | `Alice` | 200 | Alice Nolan, 1 row |
| Department | `Operations` | 200 | Alice Nolan, 1 row |
| No match | `Zawadzki` | 200 | Empty state, 0 rows |
| Investigation | `' OR 1=1 -- ` | 200 | Alice, Bob and Morgan, 3 rows |

- The ordinary and no-match cases behaved as expected.
- The payload returned unrelated seed users.
- This demonstrated that search text affected SQL behavior.

## 3. Cause and repair plan

- **Route:** `src/routes/directory.js:5-7`
- **Relevant value:** `req.query.q`
- **Current check:** No SQL-specific validation or binding exists.
- **Decision/output step:** `src/handlers/directory.js:8-14` builds and executes SQL.
- **Why it happens:** The payload changes the `WHERE` expression and creates an always-true condition.
- **Small repair:** Use two bound `LIKE` parameters or one bound wildcard value with fixed SQL.

I checked the source myself and compared it with the repeated HTTP result.

## 4. Source change

- **File changed:** No source file
- **Change:** None
- **Property enforcement:** The parameterized design was planned but not applied.
- **Restart:** Not required because no source change occurred

## 5. After evidence

| Case | Input | Status | Meaningful result |
|---|---|---|---|
| Ordinary | `Alice` | 200 | Alice Nolan, 1 row |
| Original payload | `' OR 1=1 -- ` | 200 | Alice, Bob and Morgan, 3 rows |

- `Operations` also returned Alice Nolan.
- `Zawadzki` returned the empty state.
- **npm test:** 22 passed, 0 failed.
- ZAP did not run, so no repaired signed-in rescan was available.
- Direct HTTP checks are the relevant evidence because no repair was applied.

## 6. Judgement

**Not repaired.**

- The original payload still returns all three users.
- The result reaches only `/directory?q=...` in the reset Atrium 0.1.0 copy.
- Profile-ID and admin-API authorization issues remain outside this route.
- ZAP and a parameterized after-change test are still missing.

### Next engineer step

- Add parameterized directory SQL.
- Add a focused tautology regression test.
- Run the full test suite.
- Run an authenticated ZAP or equivalent rescan.

## Optional focused test

- **Test file:** `tests/functional/directory.test.js`
- **Assertion:** The tautology text must not return Bob or Morgan as an SQL side effect.
- **Original behavior:** It would fail because all three users are returned.
- **After repair:** Not run because no repair was applied.
