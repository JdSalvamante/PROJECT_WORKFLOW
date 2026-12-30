# Real Orchestration Artifact Example: LVS v5.0 Wave & Model Assignments

This is a sanitized copy of the actual `Curator` assignment matrix produced for **LVS v5.0 (Clean QR Payments, Manager Role & Pre-Registered Google Login)** after `Momus` approved the phased plan.

---

## 1. Executive Summary

- **Total Waves**: 5 (4 implementation/test/release waves + 1 Final Verification Wave)
- **Total Work Items**: 11 (7 implementation tasks + 4 read-only verification gates)
- **Balanced Model Split**:
  - **`pro` (6 items / 54.5%)**: `1.1`, `2.1`, `3.1`, `4.1`, `F1`, `F2`
  - **`flash` (5 items / 45.5%)**: `1.2`, `1.3`, `2.2`, `F3`, `F4`
- **Subagent Distribution**:
  - `self` (7 write tasks): `1.1`, `1.2`, `1.3`, `2.1`, `2.2`, `3.1`, `4.1`
  - `research` (3 read-only audit gates): `F1`, `F2`, `F4`
  - `browser` (1 live browser QA gate): `F3`
- **Critical Path**: `1.1` -> `2.1` -> `3.1` -> `4.1` -> `F1–F4`

---

## 2. Wave-by-Wave Assignment Table

| Task | Wave | Subagent Type | Model | Role Title | Primary Skills | Owned Files (Disjoint Per Wave) | Concrete Gate / Exit Condition |
|------|------|---------------|-------|------------|----------------|---------------------------------|--------------------------------|
| `1.1` | Wave 1 | `self` | `pro` | Core Store, Auth & Sync Architect | `test-driven-development`, `verification-before-completion` | `js/store.js`, `js/auth.js`, `js/sync.js` | Store + sync unit tests pass (`0` failures); zero `amount === 0` Full Service QR rows; `findStaffByPinHash(null/'')` returns `null`; ES5 valid. |
| `1.2` | Wave 1 | `self` | `flash` | Backend Auth Endpoint & SW Engineer | `verification-before-completion`, `systematic-debugging` | `server/index.ts`, `sw.js` (origin skip only) | `verifyGoogleIdToken` exported & mocked `200`/`400`/`401`/`403`/`405`/`502`/`503` matrix passes; empty DB returns `403`; `sw.js` skips cross-origin URLs. |
| `1.3` | Wave 1 | `self` | `flash` | Login & Staff Form Markup/CSS Specialist | `frontend-design`, `verification-before-completion` | `index.html`, `css/styles.css` | Login tab switcher, `#dash-pnl-card`, `#staff-email-row`, `.role-badge.manager` present; zero duplicate IDs; zero inline `on*=`; zero emojis. |
| `2.1` | Wave 2 | `self` | `pro` | Shell RBAC & Auth Session Controller | `code-review-excellence`, `verification-before-completion` | `js/ui/shell.js` | `SURFACES.manager` detaches Owner-only tabs/P&L safely; `renderDashboard()` null-safe; `adoptServerData()` logs out deactivated users; `logout()` calls `disableAutoSelect()`. |
| `2.2` | Wave 2 | `self` | `flash` | View RBAC & Staff Email CRUD Engineer | `verification-before-completion`, `code-review-excellence` | `js/ui/views/{machines,expenses-qr,loyalty,close,counter}.js` | Manager email-only CRUD + `pushNow`; `expenses-qr` & `loyalty` allow Manager where specified; `close.js` locks Unlock/CycleMode/Baseline to Admin only. |
| `3.1` | Wave 3 | `self` | `pro` | E2E, Security & Static Guardrail QA Lead | `test-driven-development`, `verification-before-completion` | `tests/v40-*.test.js`, `tests/v49-*.test.js`, `tests/v50-*.test.js` | Legacy release pins monotonic; full `v50` E2E + VM DOM + mocked server + static ES5 suite passes (`0` failures, zero live network calls). |
| `4.1` | Wave 4 | `self` | `pro` | Release Manager, APK Signer & Deployer | `use-railway`, `finishing-a-development-branch`, `verification-before-completion` | `sw.js` (cache bump), `AndroidManifest.xml`, `build_apk.py`, `LaundryPOS.apk`, `tests/v50-*.test.js` | Synchronized v5.0 version pins; APK signed with pinned keystore; full test suite green; clean commit (zero `.sisyphus/`); Railway deploy `SUCCESS`. |
| `F1` | Wave 5 | `research` | `pro` | Plan Compliance Auditor | `verification-before-completion`, `atlas` | Read-only | `VERDICT: APPROVE` with `file:line` audit of every requirement. |
| `F2` | Wave 5 | `research` | `pro` | RBAC & Auth Security Reviewer | `code-review-excellence`, `verification-before-completion` | Read-only | `VERDICT: APPROVE` confirming ES5, null-PIN safety, server claim validation, escaping, zero `on*=`. |
| `F3` | Wave 5 | `browser` | `flash` | Live Production Browser QA Specialist | `verification-before-completion`, `multimodal-looker` | Read-only browser | `VERDICT: APPROVE` with desktop + `390px` mobile screenshots, zero console/SW errors, active cache version. |
| `F4` | Wave 5 | `research` | `flash` | Scope Fidelity & Diff Cleanliness Auditor | `verification-before-completion`, `explore` | Read-only | `VERDICT: APPROVE` verifying only planned files touched, zero `.sisyphus/` in git history, clean `git status`. |

---

## 3. Why This Split Works

- **Zero Concurrent File Collisions**: Inside Wave 1 (`1.1`, `1.2`, `1.3`) and Wave 2 (`2.1`, `2.2`), no two workers share a file. Shared files like `sw.js` are touched sequentially across waves (`1.2` in Wave 1 -> `4.1` in Wave 4).
- **Right-Sized Models**: Complex state/security/orchestration code (`js/store.js`, `js/ui/shell.js`, full E2E suite, release/deploy, compliance & security audits) uses `pro`, while cleanly bounded specs (endpoint matrix, HTML/CSS additions, view guards, browser QA, diff audit) run fast and cheaply on `flash`.
- **Fail-Safe Escalation**: If any `flash` worker fails verification twice on the same bug, `Atlas` automatically escalates the task to `pro` with `systematic-debugging` and exact logs.
