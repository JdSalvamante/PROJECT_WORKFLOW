# Multi-Agent Orchestration Playbook

This guide explains **how the coordinator actually orchestrates multiple AI agents** from start to finish—without merge conflicts, wasted token spend, or hallucinated "it passes" claims.

---

## 1. End-to-End Agent Choreography (Sequence Diagram)

```mermaid
sequenceDiagram
    actor User
    participant Coord as Coordinator (Prometheus / Atlas)
    participant Exp as Explore x2 (research / flash)
    participant Metis as Metis (research / pro)
    participant Cur as Curator (research / flash)
    participant Mom as Momus (research / pro)
    participant W as Wave Workers (self / pro & flash)
    participant Gates as F1-F4 Gates (research & browser)

    User->>Coord: Feature request ("Plan only, don't code yet")
    Coord->>Exp: Parallel fan-out (Domain A + Domain B)
    Exp-->>Coord: Verified file paths, line ranges & test constraints
    Coord->>Metis: Audit draft against live codebase
    Metis-->>Coord: Critical/minor gaps, anti-slop risks & QA scenarios
    Coord->>Coord: Fold all Metis fixes into .sisyphus/plans/<slug>.md
    par Assignment + Adversarial Review
        Coord->>Cur: Generate balanced pro/flash wave table
        Coord->>Mom: Verify 100% file/line refs & blockers
    end
    Cur-->>Coord: .sisyphus/assignments/<slug>.md
    Mom-->>Coord: VERDICT: REJECT (max 3 issues)
    Coord->>Coord: Fix issues & sync assignments
    Coord->>Mom: Re-verify plan file only
    Mom-->>Coord: VERDICT: APPROVE
    Coord-->>User: Present approved plan & model delegation

    User->>Coord: "Execute the plan"
    Coord->>W: Wave 1 (3 parallel workers, disjoint Owned Files)
    W-->>Coord: Code + saved QA evidence (.sisyphus/evidence/)
    Coord->>W: Wave 2 (2 parallel workers, disjoint Owned Files)
    W-->>Coord: Integration + regression check evidence
    Coord->>W: Wave 3 (E2E + security + static guardrail tests)
    W-->>Coord: 100% test suite pass
    Coord->>W: Wave 4 (Version pins + signed APK + cloud deploy)
    W-->>Coord: Live deploy SUCCESS
    Coord->>Gates: Wave 5 (F1, F2, F3, F4 in parallel)
    Gates-->>Coord: ALL 4 -> VERDICT: APPROVE
    Coord-->>User: Verified production release report
```

---

## 2. The Four Core Orchestration Patterns

### Pattern A — Fan-Out / Fan-In Read-Only Discovery (`Explore`)
- Split codebase research by vertical slice (e.g., **Explorer 1**: data layer + auth + HTML markup; **Explorer 2**: shell RBAC + UI views + backend routes + test pins).
- Launch all explorers **in parallel in a single turn** on `flash` (`research` subagent).
- Synthesize their line-verified findings into a draft before invoking `Metis`.

### Pattern B — Parallel Review & Gate Loop (`Curator` + `Momus`)
- Once the full plan incorporates `Metis`'s gap analysis, launch `Curator` (`flash`) and `Momus` (`pro`) **simultaneously**.
- `Curator` assigns models, skills, and strict file locks.
- `Momus` checks every single file path, line number, DOM ID, and test assumption.
- If `Momus` returns `VERDICT: REJECT` (capped at 3 highest-severity issues per pass), fix every issue, sync the assignment file, and **reuse the exact same `Momus` subagent conversation** (`send_message`) so it remembers Pass 1 and verifies cleanly on Pass 2.

### Pattern C — Disjoint-Ownership Parallel Waves (`Atlas`)
Parallel write agents only stay safe when **file ownership is mutually exclusive inside every wave**:

```text
Wave 1 (Parallel — ZERO overlapping files):
  Worker 1.1 [pro]   -> js/store.js, js/auth.js, js/sync.js
  Worker 1.2 [flash] -> server/index.ts, sw.js (origin skip only)
  Worker 1.3 [flash] -> index.html, css/styles.css

  --- WAVE 1 EXIT GATE (all targeted tests + evidence saved) ---

Wave 2 (Parallel — ZERO overlapping files):
  Worker 2.1 [pro]   -> js/ui/shell.js
  Worker 2.2 [flash] -> js/ui/views/{machines,expenses-qr,loyalty,close,counter}.js

  --- WAVE 2 EXIT GATE (regression suites + evidence saved) ---

Wave 3 (Sequential — Full E2E & Security Tests):
  Worker 3.1 [pro]   -> tests/v40-*, tests/v49-*, tests/v50-*

Wave 4 (Sequential — Release Packaging & Deploy):
  Worker 4.1 [pro]   -> sw.js (cache bump), AndroidManifest.xml, build_apk.py, APK, Deploy
```

**Contract Rule**: A Wave 2 worker is **strictly forbidden** from silently editing a Wave 1 file to "hotfix" a missing helper or DOM ID. If a contract gap surfaces, it reports back to `Atlas`, which patches the Wave 1 owner cleanly, re-verifies Wave 1, and resumes Wave 2.

### Pattern D — Unanimous 4-Gate Final Verification (`F1–F4`)
After Wave 4 deploys, `Atlas` dispatches four read-only specialists in parallel:
- **F1 (`research` / `pro`)**: Plan Compliance Audit (every Must-Have & Must-NOT-Do verified in `HEAD`).
- **F2 (`research` / `pro`)**: Code Quality & Security Audit (auth/RBAC bypasses, XSS, language guardrails, error handling).
- **F3 (`browser` / `flash`)**: Live Real Browser QA (desktop + `390px` mobile screenshots, zero console/SW errors, zero mutation of production data).
- **F4 (`research` / `flash`)**: Scope Fidelity & Diff Audit (`git diff --name-only HEAD~1..HEAD` matches plan, zero `.sisyphus/` files in git history).

Every single gate must output **`VERDICT: APPROVE`**.

---

## 3. Anatomy of a High-Reliability Subagent Brief

Every delegated worker prompt includes these 6 mandatory blocks so the agent cannot drift:

1. **Role & Skill**: Name the exact role and `SKILL.md` discipline to follow.
2. **Strict Write Scope (`Owned Files`)**: Exact list of files the worker is allowed to edit (and explicit rule: *do not modify any file outside this list*).
3. **Verified Line Anchors**: Exact `file:line` references verified by `Explore` and `Momus`.
4. **Invariants (`Must NOT Do`)**: Hard project rules (e.g., strict ES5, zero emojis, zero inline `on*=`, zero live external HTTP calls in tests).
5. **Executable Verification Gate**: Exact commands to run (`bun test ...`) plus Happy Path and Edge/Failure Path assertions.
6. **Output Contract**: What to save in `.sisyphus/evidence/` and what structured summary/verdict to return to the coordinator.

---

## 4. Failure, Retry & Escalation Protocol

```mermaid
flowchart LR
    RUN["Worker Runs Task"] --> QA{"4-Phase QA Passes?"}
    QA -- "Yes" --> NEXT["Save Evidence -> Advance Wave"]
    QA -- "No (Attempt 1)" --> FIX["Retry Same Worker with Failing Output"]
    FIX --> QA2{"Passes Now?"}
    QA2 -- "Yes" --> NEXT
    QA2 -- "No (Attempt 2 on flash)" --> ESC["Escalate to pro + systematic-debugging"]
    ESC --> QA3{"Passes?"}
    QA3 -- "Yes" --> NEXT
    QA3 -- "Blocked / Upstream Mismatch" --> HALT["Halt Wave -> Patch Upstream Owner -> Re-verify"]
```

- **Zero Polling**: Launch all independent subagents in one turn, then stop calling tools and let the reactive message system wake the coordinator as each worker completes.
- **Keep Subagent Context Alive**: Reuse an existing subagent's conversation ID via `send_message` for follow-ups (like `Momus` Pass 2 or resuming a paused `browser` session) instead of spawning a blank duplicate.
- **Zero Premature Claims**: Neither workers nor the coordinator may mark a wave done without concrete command output or host-verified browser facts.

---

## Companion Files in This Folder

- [prompt-pack.md](./prompt-pack.md) — Ready-to-use delegation prompts for `Explore`, `Metis`, `Curator`, `Momus`, `Wave Workers`, and `F1–F4`.
- [example-v50-assignments.md](./example-v50-assignments.md) — Complete real-world Curator assignment table & Atlas orchestration playbook from LVS v5.0 (sanitized).
