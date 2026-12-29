# RE:WIND 2026 — Project Verification

**For teams and solo participants who have completed their fixes.**

Do not download the project again or replace your fixed code. Verify your own assigned project using this guide. Test on your local machine only.

## Choose your problem statement

| PS | Project | Local address |
|---|---|---|
| 01 | [VaultDesk — Cybersecurity](#ps-01--vaultdesk--cybersecurity) | [localhost:4101](http://localhost:4101) |
| 02 | [TaskFlow — Web development](#ps-02--taskflow--web-development) | [localhost:4102](http://localhost:4102) |
| 03 | [PayoutPilot — FinTech](#ps-03--payoutpilot--fintech) | [localhost:4103](http://localhost:4103) |
| 04 | [OpsPulse — Log analytics](#ps-04--opspulse--log-analytics) | [localhost:4104](http://localhost:4104) |

**Process:** Start → restore clean data → verify your assigned PS → run tests → record results → submit.

## Step 1 — Start your fixed app

You need Node.js 18 or newer, npm, Git and a browser. Open your project folder (the folder containing `package.json`) in VS Code or a terminal.

```sh
node -v
npm -v
git --version
npm install
npm start
```

Open your assigned project's address from the links below. Leave the server running while you verify it. Open a second terminal for requests or tests. Stop the server with Ctrl+C when a restart or reset is required.

## Step 2 — Start with clean data

| Project | How to reset before checking | Files that must remain unchanged |
|---|---|---|
| VaultDesk | Stop and restart the server; the original user data is loaded again. Log out or clear the local site's session before logging in. | `data/users.json` |
| TaskFlow | Stop the server, run `npm run reset`, then `npm start`. | `data/seed.json` |
| PayoutPilot | Stop the server, run `npm run reset`, then `npm start`. This clears simulated payout runs. | Original files in `data/`, `PAYOUT_RULES.md` |
| OpsPulse | Click Reset on the dashboard, or send POST to `/api/reset`. Upload a fresh test log. | `data/sample.log`, `METRICS_SPEC.md` |

Keep `START_HERE.md` unchanged for every track. Use temporary copies for any new test data; do not submit modified originals.

## Step 3 — Check your PS

Mark a check as passed only if you have actually tried it and got the expected result. Use the website for normal actions and an API client (such as Postman, Thunder Client or your own tests) for requests that the website cannot test directly. An API request is a way to communicate with the running server.

To inspect website requests, press F12 in your browser, open **Network**, perform an action and check the response. A working page alone does not prove that the server is correct.

---

## PS 01 — VaultDesk | Cybersecurity

**Open:** http://localhost:4101

The account portal must protect accounts and private information while keeping normal account features working. Use only your own local practice app and fictional demo accounts in `START_HERE.md`.

| Check | Expected result |
|---|---|
| Login | Valid credentials work. Wrong, missing or invalid passwords are rejected; unknown accounts and wrong passwords have consistent failure messages. |
| Session safety | Valid sessions work; invalid, tampered or expired login tokens and tokens missing expiry cannot open protected pages. |
| Roles and permissions | An ordinary user cannot become an admin through profile changes or settings. Admin-only actions remain blocked for non-admins, including direct API requests. |
| Registration | A new account works. Duplicate usernames are rejected even when capitalization differs; existing accounts are not overwritten. |
| Password reset | A full, valid, unexpired reset token works once. Missing, incomplete, expired or reused reset tokens are rejected. |
| Staff directory | Only intended public directory fields appear; no private account information. |
| Export | Only an admin can download the CSV. It excludes password hashes and salts; spreadsheet-opening values are safe. |
| Service status | The status response contains no private secrets, recovery credentials or token-signing information. |
| Normal features | Sign-up, password reset, login/logout, editing name/email, saving theme/digest preferences, directory, admin statistics/secrets and export still work. |

**How to verify:**

1. Sign in with the demo normal-user account, edit the profile, save preferences and load the directory.
2. Sign in separately as the demo administrator and check the admin page and CSV export.
3. Use your own local tests to verify that invalid inputs and non-admin requests are rejected on the server, not merely hidden in the browser.
4. Use the password reset form with a temporary test account; the demo reset token is printed in the terminal. Confirm that a valid reset works and an invalid or expired reset cannot change the password.
5. Restart the app, repeat the essential checks and record actual evidence in your report.

Useful API paths: `POST /api/auth/login`, `POST /api/auth/register`, `POST /api/auth/forgot`, `POST /api/auth/reset`, `GET/PATCH /api/me`, `PUT /api/me/preferences`, `GET /api/directory`, `GET /api/admin/stats`, `GET /api/admin/secrets`, `GET /api/users/export`, `GET /api/status`.

**Quick server check:** Open [service status](http://localhost:4101/api/status) and, while logged out, [admin stats](http://localhost:4101/api/admin/stats). The status should show ordinary service information only; admin stats must reject access if no valid admin authorization is provided.

Never test another team, a live website, or a real account. Never put session tokens, credentials or reset tokens in your report.

---

## PS 02 — TaskFlow | Web development

**Open:** http://localhost:4102

Reset the task board first. You should initially see **24 tasks: 8 To do, 8 In progress and 8 Done**.

| Check | Expected result |
|---|---|
| Initial board | All cards appear in the correct columns with correct counts, even after reloading. |
| Add task | The form creates a visible To do card; a direct API create also succeeds. |
| Move task | Forward/back buttons and direct API updates change the status correctly. One click moves exactly one column, even after several refreshes. |
| Safe display | Text that looks like HTML is displayed as text, not interpreted as page code. |
| Multiple requests | Create several tasks together; all are saved without duplicate IDs or lost tasks. |
| Delete and add | Deleting a card and then creating a new one does not produce duplicate IDs. |
| Search | Search by title or assignee. Change the query quickly; the final displayed list matches the last query. |
| Due dates | A task due today is not overdue; yesterday is overdue. Invalid due-date values are rejected. |
| Interaction | Toast notifications do not block other buttons. Priorities, due dates, delete and search still work. |
| Mobile layout | At around 375px screen width, all columns remain reachable without horizontal page overflow. |
| Persistence | Restart the server; new and updated tasks are still present. |

**How to verify:**

1. Add a card called `Verification task`, move it forward and backward, then delete it.
2. Add tasks due today and yesterday. Check their due-date indicators.
3. Search rapidly for different words and compare the final visible cards with the response from `GET /api/tasks?q=report` when searching for `report`.
4. Use F12 → device toolbar to check the mobile layout.
5. In an API client or automated test, send 20 create requests together. Verify that all 20 receive successful responses and appear in the saved task list with unique IDs. Restart and check again.
6. Reset the board when finished.

Useful API paths:

- `GET /api/tasks` — list all tasks; add `?q=report` to search.
- `POST /api/tasks` — JSON example: `{"title":"Verification task"}`; expected HTTP 201.
- `PATCH /api/tasks/ID` — JSON example: `{"status":"doing"}`; expected HTTP 200 for an existing task.
- `DELETE /api/tasks/ID` — delete an existing task; expected HTTP 204.

Replace ID with a real task ID from your own board.

**Quick server check:** Open [task list](http://localhost:4102/api/tasks) and compare its task IDs and statuses with the cards on the board. With seed data restored, the initial list must contain 24 unique tasks.

---

## PS 03 — PayoutPilot | FinTech

**Open:** http://localhost:4103

Read `PAYOUT_RULES.md` in your project first. It is the source of truth. The amounts are simulated; no real payments are made. Every amount must be correct to the cent.

| Check | Expected result |
|---|---|
| Currency conversion | Orders and refunds use the correct exchange rate and are rounded as specified. |
| Processing fee | Each order pays 2.9% plus $0.30; fees are rounded per order and are not returned on refunds. |
| Net amount | Seller net = gross − fees − refunds. |
| Refunds | A repeated refund ID is counted only once, in the month the refund was created. |
| Carry-over | A negative seller balance reduces the next month's payout. A payout is never negative. |
| Month boundaries | Settlement periods use New York time, not the computer's local time. |
| Accuracy | Monthly summaries and seller payouts match independent calculations to the cent; money is shown with two decimal places. |
| Order list | Page 1 starts with the oldest eligible order; pages do not overlap. Date filters include both UTC boundary days. |
| Period list | Includes months with orders and months that contain only refunds. |
| Payout run | The first run succeeds once; repeated or simultaneous requests return that same run instead of creating another payment. |
| UI | All totals, filters, pages and the Run payouts button still work. |

**How to verify:**

1. Select a month and compare the summary and seller payouts with the original JSON data and the rules.
2. Calculate simple examples by hand: a $100.00 order has a $3.20 fee; a €100 order at USD/EUR rate 1.09 converts to $109.00. Confirm rounding and refunds using your own examples.
3. Check at least two adjacent months, including any month-boundary records and carried balances.
4. Test the order list with date filters and multiple pages. Verify the first and last eligible records.
5. On a fresh reset, run a payout, then run it again for the same month. The first response should create a run (HTTP 201); the repeat must return the existing run with `replayed: true`. Send several requests together in your own test; only one run may be recorded.
6. Reset the simulated runs when finished.

Useful API paths (open GET links in a browser or send them from your API client):

- `GET /api/periods`
- `GET /api/summary?period=2026-11`
- `GET /api/payouts?period=2026-11`
- `GET /api/orders?from=2026-11-01&to=2026-11-30&page=1&pageSize=5`
- `POST /api/payouts/run` — JSON body: `{"period":"2026-11"}`
- `GET /api/payouts/runs`

**Quick server check:** Open [November summary](http://localhost:4103/api/summary?period=2026-11), [November payouts](http://localhost:4103/api/payouts?period=2026-11) and [recorded payout runs](http://localhost:4103/api/payouts/runs). Compare the displayed amounts and run count with the expected results.

Do not treat the app's own totals as proof. Compare them against calculations from the rules and original records.

---

## PS 04 — OpsPulse | Log analytics

**Open:** http://localhost:4104

Read `METRICS_SPEC.md` first. The dashboard must produce accurate numbers for new log files, not just the provided sample.

| Check | Expected result |
|---|---|
| Log parsing | Valid lines are counted, including quoted user agents containing spaces. Invalid lines are counted as rejected. |
| Bots | Bot, crawler and spider traffic is counted separately and excluded from all human-traffic metrics. |
| Error rate | Every status 500 or higher counts as an error. |
| Response speed | p95 uses sorted response times and the nearest-rank rule in the spec. |
| Time zones | Offset timestamps are converted correctly; hourly labels always use UTC, whatever the computer's time zone. |
| Missing hours | Hours without requests between the first and last hour appear with zero counts. |
| Top routes | Query strings are ignored; numeric path segments are grouped as `:id`; the list shows the eight busiest routes at most. |
| Anomalies | Spikes are compared to only the previous six hours, following the spec. |
| File upload | Sending a log in small pieces produces the same metrics as sending it all at once. |
| Dashboard | Upload, hourly chart, top routes and reset still work. |

**How to verify:**

1. Open the dashboard and reset it. Save the following five lines as a temporary file named `verify.log` outside your original data folder:

```text
2026-12-20T12:00:00Z req1 "GET /api/orders/101 HTTP/1.1" 200 "Test Browser" 100
2026-12-20T12:05:00Z req2 "GET /api/orders/102?x=1 HTTP/1.1" 503 "Test Browser" 200
2026-12-20T19:30:00+0530 req3 "GET /health HTTP/1.1" 200 "Test Browser" 30
2026-12-20T12:10:00Z req4 "GET /bot HTTP/1.1" 200 "Example Crawler" 10
invalid log line
```

2. Upload it through the app. Check these independently calculated results:

   - Human requests: **3**; bot requests: **1**; rejected lines: **1**.
   - Error rate: **0.3333** (about 33.33%); p95 latency: **200 ms**.
   - UTC hourly requests: 12:00 = 2, 13:00 = 0, 14:00 = 1.
   - `GET /api/orders/:id`: 2 requests; `GET /health`: 1 request.

3. Open http://localhost:4104/api/metrics to check the server response as well as the dashboard.
4. Repeat with a larger log: test mixed time zones, gaps, many routes, unsorted response times, a spike after six earlier hours and small upload chunks. Compare each result with the spec.
5. Reset the dashboard again; metrics should be empty/zero.

Useful API paths: `POST /api/ingest?replace=1` (send the log as plain text), `GET /api/metrics`, `POST /api/reset`.

## Step 4 — Run your automated tests

Create a test for each claimed fix in the `tests/` folder. A good test fails on the original broken project and passes on your fixed project. Test both normal and invalid inputs; do not only test the exact case you saw.

Run:

```sh
npm test
```

If the starter still has no test command, add one for your chosen test runner. For tests using Node's built-in `node:test` runner (for example, files named `tests/login.test.js`):

```sh
npm pkg set scripts.test="node --test"
npm test
```

This sets up the command only; **you must write actual tests**. A run with zero tests, skipped tests or no meaningful checks is not proof that a fix works. Do not overwrite a working test command if you already have one.

If your tests need the running app, follow the test setup you have written. The judges must be able to reproduce your results; document any necessary commands in your report.

## Step 5 — Complete REPORT.md

Use the [REPORT.md template](./REPORT.md). For every bug you fixed, write:

- **Problem:** what was wrong and what should happen.
- **Root cause:** the file, line and reason it failed.
- **Fix:** what you changed and why.
- **Verification:** test command or steps, expected and actual results, and before/after evidence.

Add your test results, existing features checked, known remaining issues, and a short explanation of your approach. Do not claim untested fixes or invent results. If you used AI, explain how you checked its work.

## Step 6 — Final verification and submission

- [ ] App starts with a fresh install and clean original data.
- [ ] All claimed fixes were actually tested using the checklist for my PS.
- [ ] Normal features still work; incorrect or unusual inputs are handled properly.
- [ ] Automated tests run using `npm test` and the report records actual results.
- [ ] Original data and specification files are unchanged.
- [ ] The completed `REPORT.md`, tests and fixed source are pushed to my assigned private repository.
- [ ] Verified final commit is visible on GitHub; final tag is pushed according to the [submission instructions](./README.md#3-submit-through-github).

If a check fails, correct the code, reset the data and run the check again. If a known issue remains, record it honestly in the report.

**Important:** These are participant self-checks, not a final score or an official pass certificate. The AI evaluator and judges will independently verify your code and may use different inputs. No private judge scripts or solution code are included.
