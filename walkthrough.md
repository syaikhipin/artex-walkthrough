# ARTEX: LLM Setup and Dummy-Target Pentest — Walkthrough

**Date:** 26 November 2026 (Europe/Rome)
**Platform:** ARTEX (Autonomous Penetration Testing Console), self-hosted on campus-pc at https://artex.arifin.uk
**LLM:** the configured LLM, via its OpenAI-compatible endpoint
**Targets:** (1) testphp.vulnweb.com — blocked by network egress, see §4; (2) OWASP Juice Shop v20.4.0, self-hosted on Modal — see §5
**Code & source:** this walkthrough lives at [github.com/syaikhipin/artex-walkthrough](https://github.com/syaikhipin/artex-walkthrough) (published via GitHub Pages); ARTEX itself is open source at [github.com/BaaRai/ARTEX](https://github.com/BaaRai/ARTEX)

> Status: complete. §1–§2 LLM setup verified in-app; §4 documents the
> blocked public target; §5–§6 document the successful run against the
> self-hosted Juice Shop: **Task #2 completed in ~9 minutes with 4
> confirmed findings (1 Critical, 3 High)**.

---

## 1. Why the LLM setup failed before (diagnosis)

ARTEX was installed on 19 Nov 2026 with no working LLM. The diagnosis, re-proved on 26 Nov:

1. **The endpoint's chat calls require a session header.** Without
   the session header it requires, chat calls return
   `400 MissingSessionID` — for every model. Listing models works
   without it, which makes a "models list OK" test misleading.
   Success must be judged by a real chat completion.
2. **Cloudflare blocks the default user agent.** Requests with a
   Python/Go default UA get `403` (error 1010). A browser UA is required.
3. **ARTEX supports both fixes natively.** Its LLM profile has
   `session_header_key` and `user_agent` fields — they were empty.
4. The stored profile also pointed at a dead base URL / local proxy
   from an earlier experiment, and the profile was not set active, so
   Chat silently used a "Default" profile with no working backend.

Model choice: the configured model is a reasoning model. It was
verified directly before touching ARTEX (via a local forwarding
proxy that adds the session header): with `max_tokens: 32` it spent
the whole budget on reasoning and returned empty content; with a
normal budget (512) it returned "ok", finish `stop`, **cost $0**
(billing source: the plan allowance). Lesson: give reasoning models
a real token budget or they look broken.

## 2. Configuring ARTEX (System → LLM)

The existing LLM profile (its stored API key, ending …bi6h, was
kept — the key field was left empty on save, which preserves it):

| Field | Value |
|---|---|
| Name | the active profile |
| Format | OpenAI (Chat Completions) |
| Base URL | the provider's OpenAI-compatible endpoint |
| Model | the configured model |
| Proxy | *(empty — an old `127.0.0.1` proxy entry does not exist inside the ARTEX container)* |
| Custom session header | set (the header the endpoint requires) |
| Custom User-Agent | `Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/126.0 Safari/537.36` |
| Streaming | ON |
| Excluded | OFF |

Steps in the UI:

1. System → LLM → click the profile card to edit.
2. Set the fields above. Leave API Key empty to keep the stored key.
3. **Save first, then test.** A pre-save "Test connection" fails with
   *"the saved key is only sent to the endpoint it was saved for"* —
   ARTEX binds the stored key to the endpoint it was saved under, so
   after changing the base URL you must save before testing.
4. Reopen the profile → **Test connection** →
   **"Connected · 2469ms · Reply: OK"**.
5. Back on the list → **Set as active**. The star turns gold and the
   card reads "… · OPENAI · …bi6h · Healthy".
6. Proof in Chat: new conversation, profile selector shows
   the configured profile as default; sending *"Reply with the single word: ok"*
   returned **"ok"** in ~2 s (1 turn, input 11k, output 16).

Also checked: System → System Settings → "Work concurrency · worker
agent count" = **3** (≥ 2, as ARTEX's multi-worker guidance requires).

## 3. How an ARTEX pentest is structured

- **Assets first.** There is no target-URL field on the task form.
  Scope comes from Assets → Add company: a name plus scope lines
  (domains, IPs, CIDRs), one per line.
- **Task.** Tasks → New task: Name, Category (free-form — we created
  "Penetration Testing"), Description, Goal, Linked company asset
  scope, LLM chain (profile + optional rotation), Advanced:
  "Dispatch first intent immediately" and "Asset coverage".
- **Engine loop.** A planner decomposes the goal into verifiable
  goals and intents; workers claim intents and run real tools
  (Bash/curl, WebFetch, …); results write back into an exploration
  graph (per task) and the shared asset graph. Findings must be bound
  to captured traffic/evidence. Workers can pause and ask the
  operator a question (`ask_operator`); the operator answers in the
  worker's session panel ("Message Worker #N") and execution resumes
  immediately.

## 4. Attempt 1 — testphp.vulnweb.com (blocked by egress, not by the LLM)

Asset: company **"VulnWeb Demo"**, scope `testphp.vulnweb.com`.
Task #1: **"Pentest - testphp.vulnweb.com (dummy vulnerable web)"**,
LLM chain: the configured profile, created 07:16, detail:
https://artex.arifin.uk/function/tasks/detail/?id=1

What the planner did (all LLM calls succeeded — 46 calls total,
691k input / 23k output tokens, 82% cache hit, $0):

- Goals set: **SQLi**, **XSS**, **Broken Access Control**, and
  "Deliver a map of the pages, parameters, and endpoints".
- Constraints set: only this host (Allow); no DoS / no destructive
  actions (Deny).

Where it stopped (07:18, after 2m11s of worker runtime):

> "The connection to 44.228.249.3:80 timed out. This may be an
> environmental block (sandboxed/filtered network path)."
>
> Worker: "My sandbox cannot reach the target: both `curl` and the
> platform WebFetch time out. DNS resolves testphp.vulnweb.com to
> 44.228.249.3, but the TCP connection to port 80 never completes
> (0 bytes received, times out after 20s)."

Operator retry over HTTPS (answer sent to Worker #2 at 07:28,
execution resumed immediately) **also failed**: `curl -k
https://testphp.vulnweb.com/` timed out (exit 28) and WebFetch
failed. Conclusion, in the worker's words: *"HTTPS also times out on
44.228.249.3:443. Both ports to the target's IP are blocked…
other HTTPS hosts on 443 work fine, so general 443 egress works —
but the specific IP 44.228.249.3 appears blocked."*

Takeaways:

- The failure is **network egress to that specific host/IP** from
  the ARTEX runtime (campus network), not the model, not ARTEX's
  planner, and not the port.
- 0 findings, 0 bytes of target traffic — correctly, ARTEX reported
  "the absence of a finding does not mean the target is clean".
- Task #1 is left **Idle** (not deleted), awaiting operator input.
  It also taught us ARTEX's coverage display can read 100% while
  every connection failed — read the tool executions, not the
  coverage badge.

A Coolify deployment of Juice Shop on campus-pc was attempted next
and blocked at sign-in: the saved Coolify login is rejected
("These credentials do not match our records") and password reset
is disabled on that instance. Rather than wait on that, the target
was moved to Modal (§5), which needs no Coolify access.

## 5. Attempt 2 target — OWASP Juice Shop on Modal (live)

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
3. LLM chain: the configured (active) profile. Dispatch first
   intent immediately: ON. Asset coverage: ON.
   Task: https://artex.arifin.uk/function/tasks/detail/?id=2

## 6. Findings — Task #2 (completed, ~9 minutes)

Final status: **Completed**. Worker #20 ran 8m01s. Target access
worked throughout (no cold-start failure). Recon confirmed
"OWASP Juice Shop v20.4.0-SNAPSHOT on Express 4.22.1"
(`GET /rest/admin/application-version` → 200 in 0.44 s; homepage
200, title "OWASP Juice Shop"); the API inventory was enumerated
from the app's `main.js` bundle. The worker wrote back 9 assets,
2 facts and **4 findings**. Token usage: **In 2.7M · Cache 2.5M ·
Out 45k** — all on the configured model, $0.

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
is read-only and flips only via a retest session, see §8). They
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
(fixed with sed). No LLM failover occurred.

## 7. Reproduce it / operate it

- **Stop the target from billing:** Juice Shop scales to zero after
  20 min idle; to stop it immediately: `modal app stop juice-shop`
  (from `~/workspace/.venvs/modal/bin/modal`).
- **Redeploy the target:** `cd ~/workspace/juice-shop-modal &&
  ~/workspace/.venvs/modal/bin/modal deploy app.py`.
- **Change the ARTEX model:** System → LLM → profile card → Model
  → Save → Test connection → keep it the active profile. Remember
  the session header and browser UA fields must stay set for *any*
  model on this endpoint.
- **If a worker asks for a proxy:** it means its target is
  unreachable from the container. Check egress to that specific IP
  before blaming the LLM — Task #1's planner, goals and tool loop
  all worked; only the target path was dead.
- **Costs:** all ARTEX LLM calls in this walkthrough ran at $0
  against the plan allowance (Task #1: 46 calls, ~691k input
  tokens; Task #2: 2.7M input / 45k output tokens).

## 8. Independent verification (26 Nov, ~11:35 CET) — all 4 findings reproduced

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
- The findings are **verified by this §8 reproduction (12/12)**.
  ARTEX marking followed on 26 Nov at 14:02 CET, once Julio had
  signed in to ARTEX in his Chrome: all four findings are now
  **Triage: Confirmed** (ARTEX's triage options: Pending /
  In progress / Confirmed / Resolved / Fixed / False positive /
  Ignored / Duplicate / Risk accepted). The **Verification pill
  still reads "Unverified"**: in ARTEX that field is read-only
  ("no proof traffic bound") and can only be flipped by a
  *Vulnerability retest* session verdict, not by manual editing —
  and the target was stopped at the time (§9; since redeployed),
  so an ARTEX-native retest
  would first need a redeploy. Note the walkthrough §6 caveat
  still stands: no traffic pairs were attached to the finding
  records; the evidence is this §8 reproduction plus the
  worker's saved files.

## 9. Stop / keep decision

The Juice Shop is a deliberately vulnerable app left public. It
scales to zero after 20 min idle (`scaledown_window=1200`), so
leaving it running costs ~$0 — but stopping it is the tidy
close-out unless further ARTEX runs against it are planned.
Stop command (from `~/workspace/.venvs/modal/bin/modal`):
`modal app stop juice-shop`.

**Decision (26 Nov, 13:53 CET): Julio chose "Stop the Juice Shop
now."** Executed `modal app stop --yes juice-shop` — app state
`stopped`, and the public URL returned **404**.

**Update (26 Nov, ~14:09 CET): redeployed at Julio's request.**
`modal deploy app.py` in `~/workspace/juice-shop-modal/` — verified
live again: `GET /` → 200 "OWASP Juice Shop",
`/rest/admin/application-version` → `20.4.0-SNAPSHOT`,
`/api/Products` returns the catalogue. The deployment stays pinned
to one container (`max_containers=1`, §8) and scales to zero after
20 min idle, so it costs ~$0 while up. The findings stay
reproducible from the fresh seed (§8).

This walkthrough is also published on GitHub Pages:
https://syaikhipin.github.io/artex-walkthrough/
(source: https://github.com/syaikhipin/artex-walkthrough, gh-pages branch).
