# 02 — Execution & Final Verification Pipeline (`Atlas` + `F1–F4`)

Stage B starts **only after** the plan has `Momus` approval and the user tells the agent to execute.

---

## How `Atlas` Orchestrates Waves

`Atlas` acts as a pure execution coordinator: it dispatches workers wave by wave, checks evidence between waves, handles retries/escalations, and gates completion on the Final Verification Wave.

### Standard 5-Wave Structure

1. **Wave 1 — Parallel Foundation (Data, Server, Markup/CSS)**
   - Independent subsystems run concurrently (`1.1`, `1.2`, `1.3`).
   - Strict mutually exclusive `Files Owned` prevents merge conflicts.
   - Exit Gate: Every task passes its targeted unit/DOM/endpoint tests and writes evidence to `.sisyphus/evidence/`.
2. **Wave 2 — Parallel Integration (Shell / Views / Controllers)**
   - Unlocked only after Wave 1 is green.
   - Connects UI controllers and views to Wave 1 primitives (`2.1`, `2.2`).
   - Contract Rule: Wave 2 workers NEVER hotfix Wave 1 files silently; if an upstream contract is missing, `Atlas` halts Wave 2, patches Wave 1 cleanly, re-verifies Wave 1, and resumes.
3. **Wave 3 — Automated E2E, Security & Static Guardrails**
   - Single `pro` worker (`3.1`) updates legacy version pin bounds (if needed) and writes the release's dedicated test file (e.g., `tests/v49-*.test.js`, `tests/v50-*.test.js`).
   - Exit Gate: 100% of `bun test` + `bun tests/store.test.js` pass with zero failures and zero live external network calls.
4. **Wave 4 — Release Packaging, Build & Deployment**
   - Single `pro` worker (`4.1`) bumps version pins atomically (`sw.js`, `AndroidManifest.xml`, `build_apk.py`), rebuilds and verifies the signed Android APK against the pinned keystore SHA-256, re-runs the full test suite, commits cleanly (zero `.sisyphus/` files staged), pushes to `main`, and verifies Railway deployment status `SUCCESS`.
5. **Wave 5 — Final Verification Wave (`F1`–`F4` in Parallel)**
   - Four independent read-only auditors inspect the shipped commit and live deployment concurrently.

---

## Per-Task 4-Phase QA Gate

Before any implementation worker reports "done", it must verify all four checks:

1. **Syntax & Static Guardrails**: ES5 compliance (`new Function` parse + regex in browser `js/`), zero emojis, zero inline `on*=` attributes, `esc()` XSS escaping, unique HTML IDs.
2. **Happy-Path Verification**: Execute the plan's exact happy-path test command/scenario and verify actual output.
3. **Edge & Failure-Path Verification**: Execute negative cases (invalid input, unauthorized role, missing headers, empty DB, offline mode, lock enforcement).
4. **Evidence Capture**: Save command/test outputs into `.sisyphus/evidence/task-<id>-*.txt` (unstaged, never committed).

---

## Retry & Model Escalation Rules

- **`flash` -> `pro` Escalation**: If a `flash` worker fails verification twice on the same defect, `Atlas` stops retrying on `flash` and escalates the task to `pro` with `systematic-debugging` and the exact failing logs.
- **Wave 5 Rejection Recovery**:
  - If `F1`, `F2`, or `F4` returns `REJECT`, `Atlas` routes the exact `file:line` findings to a `pro` implementer, applies the minimal fix, re-runs the full test suite (and APK rebuild/deploy if app assets changed), and re-runs the failed gate(s) plus `F4`.
  - If `F3` (live browser QA) fails due to Railway rollout lag, confirm deployment status is `SUCCESS` and re-run `F3` once; if a real UI or console defect is found, escalate to `pro` to fix and re-deploy.

---

## Final Verification Wave (`F1`–`F4`)

All four gates run in parallel and **ALL FOUR must return `VERDICT: APPROVE`** before reporting completion to the user:

| Gate | Subagent Type | Model | What It Verifies |
|---|---|---|---|
| **F1 — Plan Compliance Audit** | `research` | `pro` | Audits `HEAD` against every Must-Have, Must-NOT-Do, Acceptance Criterion, and release pin in `.sisyphus/plans/<slug>.md`. |
| **F2 — Code Quality & Security Review** | `research` | `pro` | Audits `git diff HEAD~1..HEAD` for auth/RBAC bypasses, XSS escaping, ES5 safety, unhandled promise rejections, error status codes, and zero emojis. |
| **F3 — Real Browser QA** | `browser` | `flash` | Opens the live deployed URL on desktop and mobile (`390px`), exercises new UI flows (read-only on production data), checks zero console/SW errors, and captures screenshot evidence. |
| **F4 — Scope Fidelity & Diff Cleanliness** | `research` | `flash` | Verifies `git diff --name-only HEAD~1..HEAD` touches ONLY planned files, `git diff --name-only HEAD~1..HEAD -- .sisyphus` is empty, untouched invariants remain untouched, and `git status` is clean. |

---

## Zero `.sisyphus/` Commit Hygiene

Because `.sisyphus/` stores local plans, assignments, and QA logs, release commits must enforce:
1. Stage release deliverables explicitly by path (never blind `git add -A`).
2. Before `git commit`: confirm `git diff --cached --name-only -- .sisyphus` outputs nothing.
3. After `git commit` + push: `F4` verifies `git diff --name-only HEAD~1..HEAD -- .sisyphus` outputs nothing.
