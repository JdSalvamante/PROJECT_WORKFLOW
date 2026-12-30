# 01 — The Planning Pipeline (`Prometheus -> Explore -> Metis -> Curator -> Momus`)

Stage A turns a rough user request into a **decision-complete, line-verified execution plan** with zero code edits.

---

## Stage-by-Stage Breakdown

### Step 1: `Prometheus` — Scope Clarification & Planning Lead
- **Role**: Strategic planning consultant (never writes production code).
- **What it does**:
  - Interviews the user on ambiguous design choices (e.g., which tabs a `Manager` can access, whether Attendants stay on 4-digit PINs, how Google Sign-In should sit on the login screen).
  - Locks **In-Scope (Must-Have)** and **Out-of-Scope (Must-NOT-Do)** boundaries explicitly.
  - Creates a temporary working draft in `.sisyphus/drafts/<feature-slug>.md`.

### Step 2: `Explore` — Parallel Read-Only Codebase Mapping
- **Subagent Type**: `research` | **Model**: `flash` (2+ agents in parallel).
- **What it does**:
  - Splits the codebase by domain (for example, Explorer 1 maps `js/store.js`, `js/auth.js`, and `index.html`; Explorer 2 maps `js/ui/shell.js`, `js/ui/views/*.js`, `server/index.ts`, release pins, and existing test guardrails).
  - Returns **exact file paths, verified line ranges, function names, DOM IDs, and existing test constraints**.
  - Eliminates guesswork so later tasks never invent non-existent files or attributes.

### Step 3: `Metis` — Pre-Planning Gap Analysis & Anti-Slop Review
- **Subagent Type**: `research` | **Model**: `pro`.
- **What it does**:
  - Audits the draft against the live codebase before the final plan is written.
  - Categorizes findings into:
    - **Critical Gaps** (crashes, security bypasses, sync races, broken existing tests)
    - **Minor Gaps** (missing UX actions, layout edge cases, error handling)
    - **AI-Slop / Anti-Pattern Risks** (client-side JWT decoding, ES6 leaks in ES5 files, unescaped `innerHTML`, live-network tests, hardcoded secrets)
    - **Mandatory QA Scenarios** (concrete Happy Path + Edge/Failure Path assertions for every task)
    - **Assumptions Requiring Validation**
- **How findings are handled**: `Prometheus` silently incorporates every Critical and Minor fix directly into `.sisyphus/plans/<feature-slug>.md` so workers receive one clean, authoritative spec.

### Step 4: `Curator` — Task-to-Agent & Model Delegation
- **Subagent Type**: `research` | **Model**: `flash`.
- **What it does**:
  - Reads the completed plan at `.sisyphus/plans/<feature-slug>.md`.
  - Produces `.sisyphus/assignments/<feature-slug>.md` containing:
    - Wave-by-wave assignment table (`Task`, `Wave`, `Subagent Type`, `Model`, `Role Title`, `Primary Skills`, `Owned Files`, `Exit Gate`).
    - Explicit justification for why each task got `pro` vs `flash` and which alternatives were rejected.
    - Orchestrator delegation playbook (write-conflict prevention, retry/escalation rules, commit hygiene).

### Step 5: `Momus` — Rigorous Plan Verification & Approval Gate
- **Subagent Type**: `research` | **Model**: `pro` (runs in parallel with `Curator`).
- **What it does**:
  - Independently opens every file cited in the plan and verifies **100% of file paths, line ranges, symbol names, DOM IDs, and test compatibility**.
  - Checks for cross-wave file write conflicts, missing null-safety in test sandboxes, and non-executable QA scenarios.
  - Returns **`VERDICT: APPROVE`** or **`VERDICT: REJECT`** with at most **3 highest-severity issues per pass**.
- **Rejection Loop**:
  1. Fix all reported issues in `.sisyphus/plans/<feature-slug>.md` (and sync `.sisyphus/assignments/<feature-slug>.md` if file ownership changed).
  2. Re-submit **only the plan file path** to the same `Momus` conversation ID.
  3. Repeat until `Momus` returns **`VERDICT: APPROVE`**.

---

## Planning Artifact Lifecycle & Cleanup

| Path | Purpose | Lifecycle |
|---|---|---|
| `.sisyphus/drafts/<slug>.md` | Scratch working requirements during discovery + Metis | **Deleted** immediately after Momus approves |
| `.sisyphus/plans/<slug>.md` | Final Momus-approved phased plan | Kept locally for `Atlas` execution; never committed |
| `.sisyphus/assignments/<slug>.md` | Final Curator agent & model delegation map | Kept locally for `Atlas` execution; never committed |

### Planning Exit Checklist
- [ ] `Metis` critical & minor gaps resolved in the plan.
- [ ] `Curator` assignment table matches the plan's exact task IDs and `Files Owned`.
- [ ] `Momus` returned **`VERDICT: APPROVE`** with 100% file/line verification.
- [ ] `.sisyphus/drafts/<slug>.md` deleted.
- [ ] `git diff --name-only` is completely empty (confirming zero premature source edits).
