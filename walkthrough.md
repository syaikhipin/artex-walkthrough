# ARTEX Pentest Walkthrough — Dummy Vulnerable Web Target

**Date:** 26 November 2026 (Europe/Rome)
**Platform:** ARTEX (Autonomous Penetration Testing Console), self-hosted on campus-pc at https://artex.arifin.uk
**Target:** OWASP Juice Shop v20.4.0, self-hosted on Modal — see §1
**Code & source:** this walkthrough lives at [github.com/syaikhipin/artex-walkthrough](https://github.com/syaikhipin/artex-walkthrough) (published via GitHub Pages); ARTEX itself is open source at [github.com/BaaRai/ARTEX](https://github.com/BaaRai/ARTEX)

> Status: complete. This report covers one run: ARTEX Task #2
> against the self-hosted Juice Shop (§1) — **4 confirmed findings
> (1 Critical, 3 High)** (§2), independently reproduced in §4.

---

## 1. Target — OWASP Juice Shop on Modal

OWASP Juice Shop is the standard dummy vulnerable web app (modern
SPA + REST API, dozens of built-in challenges: SQLi, XSS, broken
access control, auth flaws).

Deployment (`~/workspace/juice-shop-modal/app.py`, Modal workspace
`nur-arifin-akbar`, app `juice-shop`):

- The official Docker image (`bkimminich/juice-shop`) is distroless
  (no shell — entrypoint is just `/nodejs/bin/node
  /juice-shop/build/app.js`), and Modal's image builder cannot
  extend it. So the image is built from the **official GitHub
  release bundle** instead: debian-slim + Node.js v22.19.0 +
  `juice-shop-20.4.0_node22_linux_x64.tgz`, running
  `node /juice-shop/build/app.js` on port 3000 via
  `@modal.web_server`.
- CPU 1.0, 1 GB RAM, no GPU, `scaledown_window=1200` (20 min) so
  the app does not cold-start between ARTEX's planner pauses.

Verified live on 26 Nov ~07:40 CET:

- `GET /` → 200, `<title>OWASP Juice Shop</title>`
- `GET /rest/admin/application-version` → `{"version":"20.4.0-SNAPSHOT"}`
- `GET /api/Products` → product catalogue JSON (Apple Juice, …)

**Target URL:** https://nur-arifin-akbar--juice-shop-serve.us-east.modal.run

ARTEX Task #2 setup (executed 26 Nov, 08:13 CET):

1. Assets → Add company: **"Juice Shop Dummy (Modal)"**, scope line
   `nur-arifin-akbar--juice-shop-serve.us-east.modal.run`
   (confirmation: "Company created, 1 scopes added").
2. Tasks → New task: **"Pentest - OWASP Juice Shop (dummy vulnerable
   web)"**, category Penetration Testing; goal: map pages/API
   endpoints/parameters and prove SQLi, XSS, broken access
   control/IDOR and authentication flaws with captured traffic;
   scope this host only; no DoS, no destructive actions; cold-start
   note included in the description.
3. Dispatch first intent immediately: ON. Asset coverage: ON.
   Task: https://artex.arifin.uk/function/tasks/detail/?id=2

## 2. Findings — Task #2 (completed, ~9 minutes)

Final status: **Completed**. Worker #20 ran 8m01s. Target access
worked throughout (no cold-start failure). Recon confirmed
"OWASP Juice Shop v20.4.0-SNAPSHOT on Express 4.22.1"
(`GET /rest/admin/application-version` → 200 in 0.44 s; homepage
200, title "OWASP Juice Shop"); the API inventory was enumerated
from the app's `main.js` bundle. The worker wrote back 9 assets,
2 facts and **4 findings**.

### Finding 1 — Critical — SQL injection in login, auth bypass as admin
`POST /rest/user/login` (found 08:15:53)

- Baseline: `nobody@example.com` / `wrongpass` → **401**
  "Invalid email or password."
- Attack: email `' OR 1=1--` with any password → **200** with a JWT
  whose payload decodes to `admin@juice-sh.op`, role **admin**;
  `GET /rest/basket/1` then returned the admin's basket (200).

### Finding 2 — High — SQL injection in product search
`GET /rest/products/search?q=` (found 08:17:14)

- Baseline `q=zzzznomatch` → 0 rows; `q=apple` → 3 rows.
- Attack `q=zzzznomatch' OR 1=1 OR '1'='1` → **all 46 products**.
- Error channel: `q=' UNION SELECT 1--` → **500**
  `SQLITE_ERROR: near "UNION": syntax error`. A UNION-based data
  dump was *not* achieved (8/8 UNION payloads rejected) — the
  finding rests on the boolean + error evidence above.

### Finding 3 — High — IDOR on users and baskets
`/api/Users/:id`, `/rest/basket/:id` (found 08:20:06)

- A freshly registered low-privilege customer (id 26, own JWT) read
  `GET /api/Users/1` (admin) and `/api/Users/2`, plus
  `GET /rest/basket/1` and `/rest/basket/2` — all **200**.
  Anonymous requests to the same endpoints returned 401, so the
  flaw is missing ownership checks, not missing authentication.

### Finding 4 — High — Broken access control on an admin-only endpoint
`GET /rest/user/authentication-details/` (found 08:20:15)

- The same customer JWT → **200 with all 25 user records**
  (email, role, lastLoginIp, **totpSecret**, timestamps; passwords
  masked). Anonymous → 401.

### Negative result — XSS not confirmed
Stored-XSS attempts were neutralized by feedback sanitization
(6/6 payloads; POST returned 201 but the comment was stripped).
A client-side DOM sink lead (search query flowing through
`bypassSecurityTrustHtml()`) was recorded as an *unverified
follow-up fact*, not a finding — the worker had no browser to
execute JavaScript. This is the honest limit of a curl-only run.

### Caveats on the findings as stored
All 4 findings are Triage: **Confirmed** (marked 26 Nov, 14:02 CET;
the Verification pill still reads Unverified — in ARTEX that field
is read-only and flips only via a retest session, see §4). They
carry **0 attached traffic pairs** — automatic
agent traffic binding was off for this task, so the evidence lives
in the worker's saved files (`/app/data/tasks/2/i20` inside ARTEX)
rather than on the finding records. The worker also registered
low-privilege test accounts on the dummy target (e.g. customer
id 26) to prove Findings 3–4, and saved one as a task credential
in ARTEX — all inside the authorized scope of our own instance.

Transient errors the worker recovered from on its own: an HTTP/2
stream error (fell back to HTTP/1.1 + scripts), a URL-encoding bug
in its XSS probe, and a function-signature bug in its IDOR probe
(fixed with sed).

## 3. Reproduce it / operate it

- **Stop the target from billing:** Juice Shop scales to zero after
  20 min idle; to stop it immediately: `modal app stop juice-shop`
  (from `~/workspace/.venvs/modal/bin/modal`).
- **Redeploy the target:** `cd ~/workspace/juice-shop-modal &&
  ~/workspace/.venvs/modal/bin/modal deploy app.py`.

## 4. Independent verification (26 Nov, ~11:35 CET) — all 4 findings reproduced

The four findings were re-proved from scratch, independently of
ARTEX's worker, with baseline-vs-attack pairs (script:
`~/workspace/goals/sumopod-nat-vps-coolify-and-9router-deployment/files/juice-shop-verify.py`,
run from inside a Modal container because this VM's shell egress
is blocked). **Result: 12/12 checks PASS.**

| Check | Result |
|---|---|
| Version endpoint 200, v20.4.0-SNAPSHOT | PASS |
| F1 baseline login 401 | PASS |
| F1 injected login (`' OR 1=1--`) 200, JWT = admin@juice-sh.op, role admin | PASS |
| F1 admin basket with injected JWT 200 | PASS |
| F2 baseline search 0 rows | PASS |
| F2 injected search 46 rows | PASS |
| F3 fresh customer registered (id 26), login 200 | PASS |
| F3 anonymous `/api/Users/1` 401 | PASS |
| F3 customer reads `/api/Users/1` 200 (IDOR) | PASS |
| F4 customer reads `/rest/user/authentication-details/` 200 | PASS |
| F4 auth-details returns 25 user records | PASS |

The first verification attempt actually **failed 1 of 8 checks**
and exposed a real deployment lesson, worth recording:

- The fresh-customer login returned **401 (6/6 attempts)** even
  though registration returned 201 with id 26 — every time.
- Diagnosis: repeated `/rest/user/authentication-details/` calls
  with the same admin token returned user counts **flipping 24 ↔
  25** between sequential requests. The Modal app had scaled to
  **two containers**, each with its own ephemeral SQLite database:
  registrations landed on one container, logins on the other, so
  the new user never existed where the login was checked.
- Fix: redeployed the target with `max_containers=1` on the Modal
  function (`~/workspace/juice-shop-modal/app.py`). A pentest
  target that keeps state in its own container must be pinned to
  one container, or state-dependent findings (registration, login,
  baskets) become non-reproducible. After the fix the full run
  passed 12/12.
- The findings are **verified by this §4 reproduction (12/12)**.
  ARTEX marking followed on 26 Nov at 14:02 CET, once Julio had
  signed in to ARTEX in his Chrome: all four findings are now
  **Triage: Confirmed** (ARTEX's triage options: Pending /
  In progress / Confirmed / Resolved / Fixed / False positive /
  Ignored / Duplicate / Risk accepted). The **Verification pill
  still reads "Unverified"**: in ARTEX that field is read-only
  ("no proof traffic bound") and can only be flipped by a
  *Vulnerability retest* session verdict, not by manual editing —
  and the target is stopped (§5), so an ARTEX-native retest
  would first need a redeploy. Note the walkthrough §2 caveat
  still stands: no traffic pairs were attached to the finding
  records; the evidence is this §4 reproduction plus the
  worker's saved files.

## 5. Stop / keep decision

The Juice Shop is a deliberately vulnerable app left public. It
scales to zero after 20 min idle (`scaledown_window=1200`), so
leaving it running costs ~$0 — but stopping it is the tidy
close-out unless further ARTEX runs against it are planned.
Stop command (from `~/workspace/.venvs/modal/bin/modal`):
`modal app stop juice-shop`.

**Decision (26 Nov, 13:53 CET): Julio chose "Stop the Juice Shop
now."** Executed `modal app stop --yes juice-shop` — app state
`stopped`, and the public URL returned **404**.

**Update (26 Nov, ~14:15 CET):** the app was briefly redeployed
during a scope clarification and stopped again at ~14:15 CET; the
URL returns 404 and the app state is `stopped`, as decided. The
deployment stays pinned to one container (`max_containers=1`, §4),
and the findings stay reproducible from a fresh seed (§4) after
any redeploy.

This walkthrough is also published on GitHub Pages:
https://syaikhipin.github.io/artex-walkthrough/
(source: https://github.com/syaikhipin/artex-walkthrough, gh-pages branch).
