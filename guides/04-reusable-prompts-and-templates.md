# 04 — Reusable Prompts & Templates

Use these copy-paste prompts to run the exact same workflow on any future feature or repository.

---

## Copy-Paste User Prompts

### 1. Discovery & Design Alignment (No Coding Yet)
```text
I want to add [DESCRIBE FEATURE OR BUG FIX].
Before implementing anything, inspect the codebase to see what parts are affected, explain your recommendation, and ask me any clarifying questions. Do not implement anything yet.
```

### 2. Full Phased Planning + Agent/Model Delegation (`Prometheus -> Momus`)
```text
Plan this using skills (Prometheus, Explore, Metis, Curator, Momus). Create phases/waves for the plan and assign agents and models (balanced pro vs flash) to each phase — orchestration and model delegation only, no implementation yet. Report back to me once Momus approves the plan.
```

### 3. Autonomous Wave Execution (`Atlas -> F1–F4`)
```text
Execute the approved plan using skills (Atlas orchestration, wave-by-wave delegation, full tests, release/deploy, and Final Verification Wave F1-F4). Report back to me once done with all verdicts and evidence.
```

### 4. Bug Investigation Before Planning
```text
We encountered an issue: [DESCRIBE SYMPTOM].
Explain why this is happening by checking the relevant code paths, and check if fixing it affects any other parts of the app. Do not edit code yet.
```

---

## Template 1: Phased Plan Skeleton (`.sisyphus/plans/<slug>.md`)

```markdown
# <Release / Feature Name>

## TL;DR
> **Quick Summary**: One-paragraph summary of what changes and why.
> **Deliverables**: Bulleted list of files and observable outcomes.
> **Estimated Effort**: Small / Medium / Large
> **Parallel Execution**: YES — N waves
> **Critical Path**: Task 1.1 -> Task 2.1 -> Task 3.1 -> Task 4.1 -> F1-F4

---

## Context
### Original Request
- Confirmed user requirements (numbered list).

### Architectural Decisions & Metis Guardrails Incorporated
- Key edge cases, security invariants, and repository rules.

### Scope Boundaries (Must NOT Do)
- Explicit exclusions to prevent scope creep.

---

## Execution Strategy
### Parallel Execution Waves
- Wave 1 (Parallel): Task 1.1 [pro], Task 1.2 [flash], ...
- Wave 2 (Parallel): Task 2.1 [pro], Task 2.2 [flash]
- Wave 3 (Tests): Task 3.1 [pro]
- Wave 4 (Release/Deploy): Task 4.1 [pro]
- Wave 5 (Final Verification — Parallel): F1 [pro], F2 [pro], F3 [flash], F4 [flash]

### Dependency Matrix
| Task | Depends On | Blocks | Parallel Group |
|---|---|---|---|

---

## TODOs
- [ ] **Task X.Y: <Imperative Title>**
  - **Assigned Model**: `pro` | `flash`
  - **Files Owned**: `path/to/file1`, `path/to/file2`
  - **Exact Line References**: `path/to/file1:10-40` (`symbolName`)
  - **What to Do**: Concrete numbered steps.
  - **Must NOT Do**: Guardrails specific to this task.
  - **Acceptance Criteria**: Objective pass/fail conditions.
  - **QA Scenarios**:
    - **Happy Path**: Tool, exact steps/assertions, evidence path `.sisyphus/evidence/task-X-Y-happy.txt`.
    - **Edge/Failure Path**: Tool, exact negative assertions, evidence path `.sisyphus/evidence/task-X-Y-edge.txt`.

---

## Final Verification Wave (Wave 5 — ALL Must APPROVE)
- [ ] **F1. Plan Compliance Audit** (`research` / `pro`)
- [ ] **F2. Code Quality & Security Review** (`research` / `pro`)
- [ ] **F3. Real Browser QA** (`browser` / `flash`)
- [ ] **F4. Scope Fidelity & Diff Cleanliness Audit** (`research` / `flash`)
```

---

## Template 2: Curator Assignment Table (`.sisyphus/assignments/<slug>.md`)

```markdown
# Agent Assignments: <Release / Feature Name>

Source Plan: `.sisyphus/plans/<slug>.md`

## Executive Summary
- Total Waves: N
- Total Work Items: X tasks + 4 F-gates
- Model Split: A `pro` / B `flash`

## Wave-by-Wave Assignment Table
| Task | Wave | Subagent Type | Model | Role Title | Primary Skills | Owned Files | Concrete Gate / Exit Condition |
|---|---|---|---|---|---|---|---|
| `1.1` | Wave 1 | `self` | `pro` | ... | ... | ... | ... |
| `F1` | Wave 5 | `research` | `pro` | Plan Compliance Auditor | `verification-before-completion`, `atlas` | Read-only | `VERDICT: APPROVE` |
| `F2` | Wave 5 | `research` | `pro` | Code Quality & Security Reviewer | `code-review-excellence`, `verification-before-completion` | Read-only | `VERDICT: APPROVE` |
| `F3` | Wave 5 | `browser` | `flash` | Real Browser QA Specialist | `verification-before-completion`, `multimodal-looker` | Read-only browser | `VERDICT: APPROVE` |
| `F4` | Wave 5 | `research` | `flash` | Scope Fidelity Auditor | `verification-before-completion`, `explore` | Read-only | `VERDICT: APPROVE` |
```

---

## Template 3: Momus Re-Verification Prompt

When `Momus` returns `VERDICT: REJECT`, fix all reported issues (max 3 per pass) and send this message back to the **same** Momus subagent conversation ID:

```text
I have resolved all [N] issues from your review in `<absolute-path-to-plan.md>`.
Please re-verify ONLY that plan file path and return your verdict (`VERDICT: APPROVE` or `VERDICT: REJECT`).
```
