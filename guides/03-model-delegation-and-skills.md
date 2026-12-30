# 03 — Balanced Model Delegation & Skill Matrix

A major goal of this workflow is **cost- and speed-efficient orchestration**: using `pro` where deep reasoning prevents expensive bugs, and `flash` where specifications are bounded and deterministic.

---

## Model Delegation Rubric (`pro` vs `flash`)

| Choose `pro` When... | Choose `flash` When... |
|---|---|
| Designing or modifying core state/financial/auth invariants (`js/store.js`, `js/auth.js`, `js/sync.js`) | Parallel read-only codebase exploration (`Explore` subagents) |
| Modifying central shell RBAC, DOM detachment, or session reconciliation (`js/ui/shell.js`) | Adding bounded HTML markup & CSS styling (`index.html`, `css/styles.css`) |
| Performing pre-planning gap analysis (`Metis`) or final plan verification (`Momus`) | Implementing clearly specified server routes or SW origin checks (`server/index.ts`, `sw.js`) |
| Authoring multi-layer E2E, VM DOM, and mocked-server security tests (`tests/v50-*.test.js`) | Applying localized view-level RBAC guards with exact line references (`js/ui/views/*.js`) |
| Executing release packaging, APK signing verification, and production deploy (`Wave 4`) | Mapping task assignments from an approved plan (`Curator`) |
| Running Plan Compliance (`F1`) or Code Quality / Security Audits (`F2`) | Running live Browser QA (`F3`) or deterministic Scope/Diff Audits (`F4`) |

**Target Balance**: Roughly **45–55% `pro` / 45–55% `flash`** across the full release (for example, LVS v5.0 uses **6 `pro` / 5 `flash`** across 11 work items).

---

## Subagent Type Selection

| Subagent Type | Capabilities | Best Used For |
|---|---|---|
| `self` | Full workspace read/write, shell commands, git, builds, MCP tools | Implementation tasks (Waves 1–4) |
| `research` | Read-only codebase inspection & search (no workspace mutations) | `Explore`, `Metis`, `Curator`, `Momus`, `F1`, `F2`, `F4` |
| `browser` | Built-in live webview browser (click, type, resize, console, screenshots; no shell) | `F3` Real Browser QA on live Railway or local preview URLs |

---

## Skill Catalog Used in This Workflow

### Planning & Orchestration Skills
| Skill | Phase | Core Discipline |
|---|---|---|
| `prometheus` | Planning | Interviews user, defines scope boundaries, drafts phased work plan; never writes code. |
| `explore` | Planning / F4 | Fast read-only mapping of directory structure, symbols, line ranges, and conventions. |
| `metis` | Planning | Pre-planning gap analysis, AI-slop detection, and mandatory Happy/Edge QA scenario generation. |
| `curator` | Planning | Maps plan tasks to optimal subagent types, models (`pro`/`flash`), skills, and non-overlapping file scopes. |
| `momus` | Planning | Adversarial plan verification: 100% file/line check, blocker detection, max 3 issues/pass, `APPROVE`/`REJECT` gate. |
| `atlas` | Execution | Wave-by-wave execution orchestrator, 4-phase QA tracking, escalation, and F1–F4 gating. |

### Engineering & Verification Skills
| Skill | Phase | Core Discipline |
|---|---|---|
| `test-driven-development` | Waves 1, 3 | Write failing/targeted assertions for core logic and negative security cases before declaring completion. |
| `verification-before-completion` | All Waves | Never claim "fixed" or "passing" without running real verification commands and checking exit codes/output. |
| `code-review-excellence` | Wave 2, F2 | Deep review for RBAC bypasses, XSS escaping, race conditions, and language/runtime pitfalls. |
| `systematic-debugging` | Retries / Bugfixes | Root-cause analysis before patching when a test, browser check, or production flow fails. |
| `frontend-design` | Wave 1 (`1.3`) | Cohesive, responsive, accessible HTML/CSS aligned with existing design tokens. |
| `use-railway` | Wave 4 | Deploy, inspect Railway build/runtime status, manage variables, and verify live endpoints. |
| `finishing-a-development-branch` | Wave 4 | Clean commit hygiene, full suite check, artifact verification, and safe push to `main`. |
| `multimodal-looker` | Wave 5 (`F3`) | Visual QA of desktop and mobile screenshots for layout wrapping, truncation, and contrast. |
