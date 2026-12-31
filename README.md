<p align="center">
  <img src="./assets/banner.svg" alt="Project Workflow — Planning to Production Blueprint" width="100%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Workflow-Multi--Agent%20Skill%20Pipeline-0f766e?style=for-the-badge" alt="Multi-Agent Skill Pipeline" />
  <img src="https://img.shields.io/badge/Skills-33%20Included-0284c7?style=for-the-badge" alt="33 Included Skills" />
  <img src="https://img.shields.io/badge/Model%20Split-~50%25%20Pro%20%2F%2050%25%20Flash-1d4ed8?style=for-the-badge" alt="Balanced Model Split" />
  <img src="https://img.shields.io/badge/Verification-4%20Parallel%20F--Gates-7c3aed?style=for-the-badge" alt="4 Parallel Gates" />
</p>

<p align="center">
  <strong>A battle-tested reference kit showing how a real offline-first POS, sync backend, and signed Android APK went from rough idea to live production using structured AI agent planning, adversarial review, parallel wave execution, and 4-gate verification.</strong>
</p>

> [!TIP]
> **New to AI workflows or coding? Start here first!**
> Read **[1st Phase: Planning (2-Minute Beginner Guide + Vocabulary)](./guides/1st-phase-planning-beginner.md)** — short, simple plain English with a mini dictionary for every tech word.

---

## Why This Repo Exists

Most AI-assisted projects fail the same way: jumping straight into code, missing edge cases, breaking old tests, and burning expensive model quota on repetitive edits.

This repository captures the **exact two-stage engineering workflow** we built and ran across real production releases (`v4.0` through `v5.0`) of a live Laundry & Cafe Verification System:

1. **Catch bugs in Markdown before touching code** — every feature passes through parallel codebase exploration, adversarial gap analysis (`Metis`), balanced model assignment (`Curator`), and a 100% file-and-line verification gate (`Momus`).
2. **Execute in conflict-free parallel waves** — `Atlas` dispatches workers with strictly non-overlapping file ownership, automated unit/DOM/mock-server tests, signed Android APK packaging, cloud deployment, and **four independent Final Verification Gates (`F1`–`F4`)**.

---

## Inside the Live System (Website Screenshots)

> All screenshots below are captured directly from the live web application running with sample demo shop data.

<p align="center">
  <img src="./assets/screenshots/03-admin-dashboard.png" alt="Owner Admin Dashboard Overview" width="100%" />
  <br />
  <em><strong>Admin Shop Overview</strong> — Real-time Grand Total Revenue, Cash in Drawer (after paid-outs), GCash/QR Expected, Laundry vs. Cafe breakdown, Low Stock alerts, and Monthly P&amp;L.</em>
</p>

| Counter POS (`Log Use`) | Day Close Reconciliation |
| :---: | :---: |
| <img src="./assets/screenshots/02-counter-pos.png" alt="Counter POS Log Use" width="100%" /> | <img src="./assets/screenshots/05-day-close.png" alt="Day Close Reconciliation" width="100%" /> |
| *One-tap washer/dryer logging, Full Service bundles, Side Sales, Cafe POS & live sync indicator.* | *Automated TALLIED check, cash drawer paid-out reconciliation & Staff Shift Cash Accountability.* |

| Expenses &amp; QR Verification Console | Staff PIN Login Gate |
| :---: | :---: |
| <img src="./assets/screenshots/04-expenses-qr.png" alt="Expenses and QR Verification Console" width="100%" /> | <img src="./assets/screenshots/01-login.png" alt="Staff PIN Login Screen" width="100%" /> |
| *Per-date audit view matching cash-drawer expenses and multi-bank / QRPh payment records.* | *Fast touch-friendly 4-digit PIN gate (extended in v5.0 with pre-registered Google Login for Admin &amp; Manager).* |

---

## The Full Pipeline at a Glance

```mermaid
flowchart TD
    IDEA["Raw Feature Idea / Bug Report"] --> P["1. Prometheus — Scope Lock & Requirements"]
    P --> E["2. Explore x2 — Parallel File & Line Mapping"]
    E --> M["3. Metis (pro) — Gap Analysis & Anti-Slop Audit"]
    M --> PLAN["Phased Plan (.sisyphus/plans/)"]
    PLAN --> C["4. Curator (flash) — Balanced pro/flash Assignments"]
    PLAN --> MO["5. Momus (pro) — 100% File/Line Verification"]
    MO -- "REJECT (max 3 issues/pass)" --> PLAN
    MO -- "VERDICT: APPROVE" --> AT["6. Atlas — Wave Execution Orchestrator"]

    AT --> W1["Waves 1..N: Parallel Workers (Disjoint Owned Files)"]
    W1 --> WT["Test Wave: Unit + VM DOM RBAC + Mock Server + Static Scans"]
    WT --> WR["Release Wave: Version Pins + Signed APK + Railway Deploy"]
    WR --> FV["Final Verification Wave (All 4 Must APPROVE)"]

    FV --> F1["F1: Plan Compliance (pro)"]
    FV --> F2["F2: Code Quality & Security (pro)"]
    FV --> F3["F3: Live Browser QA (flash)"]
    FV --> F4["F4: Scope Fidelity & Diff Audit (flash)"]
    F1 & F2 & F3 & F4 --> PROD["Verified Live Production Release"]
```

---

## Choose Your Reading Path

| If You Want To... | Start With |
|---|---|
| **Start as a total beginner (short + plain-English vocabulary)** | **[1st Phase: Planning (Beginner Friendly)](./guides/1st-phase-planning-beginner.md)** |
| **Understand the whole system from idea to production** | [00 — System Blueprint Overview](./guides/00-system-blueprint-overview.md) -> [06 — Production & Deployment Playbook](./guides/06-production-and-deployment-playbook.md) |
| **Replicate our AI agent planning & execution workflow** | [01 — Planning Pipeline](./guides/01-planning-pipeline.md) -> [02 — Execution & QA Pipeline](./guides/02-execution-and-qa-pipeline.md) -> [03 — Model Delegation & Skills](./guides/03-model-delegation-and-skills.md) |
| **See exact agent choreography, prompts & real wave orchestration** | [orchestration/README.md — Multi-Agent Orchestration Playbook](./orchestration/README.md) |
| **Copy-paste prompts & templates into your own project right now** | [04 — Reusable Prompts & Templates](./guides/04-reusable-prompts-and-templates.md) |
| **Install all 33 reusable AI skills directly into your setup** | [skills/README.md — Full 33-Skill Library](./skills/README.md) |
| **See real proof of bugs caught before coding started** | [05 — LVS Case Study (v4.8, v4.9 & v5.0)](./guides/05-lvs-case-study.md) |

---

## Complete Guide Map

| # | Guide | Focus |
|---|---|---|
| `START` | **[1st-phase-planning-beginner.md](./guides/1st-phase-planning-beginner.md)** | **1st Phase: Planning (Beginner Guide)** — 2-minute plain-English intro to planning before coding, plus a simple vocabulary table for every tech word. |
| `00` | [00-system-blueprint-overview.md](./guides/00-system-blueprint-overview.md) | Real-world shop problem, offline-first architecture, tech stack rationale (ES5 SPA + PWA + Bun/SQLite + Android APK), repo map, and v1–v5.0 evolution. |
| `01` | [01-planning-pipeline.md](./guides/01-planning-pipeline.md) | Stage A: `Prometheus -> Explore -> Metis -> Curator -> Momus`, draft lifecycle, and pre-code approval checklist. |
| `02` | [02-execution-and-qa-pipeline.md](./guides/02-execution-and-qa-pipeline.md) | Stage B: `Atlas` parallel waves, mutually exclusive file ownership, 4-phase per-task QA, `flash -> pro` escalation, and `F1–F4` release gates. |
| `03` | [03-model-delegation-and-skills.md](./guides/03-model-delegation-and-skills.md) | Balanced `pro` vs `flash` decision rubric (~50/50 split), subagent type guide (`self`, `research`, `browser`), and full skill matrix. |
| `04` | [04-reusable-prompts-and-templates.md](./guides/04-reusable-prompts-and-templates.md) | Ready-to-use prompts for discovery, planning, execution, and debugging, plus Markdown skeletons for plans and assignments. |
| `05` | [05-lvs-case-study.md](./guides/05-lvs-case-study.md) | Real release metrics (`395/395` `bun test` + `278/278` store tests), 8 high-severity bugs caught by `Metis` & `Momus` before coding, and permanent invariants. |
| `06` | [06-production-and-deployment-playbook.md](./guides/06-production-and-deployment-playbook.md) | Local testing without live paid APIs, PWA cache bumps, pinned Android APK signing, Railway Docker deployment, env vars, and post-deploy checks. |

---

## Included Skills Library (`skills/` — 33 Ready-to-Use Skills)

This repository includes the full set of **33 modular skills** powering the workflow—from `prometheus`, `explore`, `metis`, `curator`, `momus`, and `atlas` to `test-driven-development`, `systematic-debugging`, `verification-before-completion`, `code-review-skill`, `frontend-design`, and `multimodal-looker`.

Browse the categorized catalog and installation instructions in **[skills/README.md](./skills/README.md)**.

---

## Multi-Agent Orchestration Kit (`orchestration/`)

Want to see the exact turn-by-turn agent choreography, file-lock contracts, retry/escalation rules, and copy-paste delegation prompts?
- **[orchestration/README.md](./orchestration/README.md)** — Sequence diagram, 4 orchestration patterns (Fan-Out Discovery, Parallel Review Loop, Disjoint-Ownership Waves, Unanimous F1–F4 Gates), subagent brief anatomy, and escalation state machine.
- **[orchestration/prompt-pack.md](./orchestration/prompt-pack.md)** — Ready-to-use delegation briefs for `Explore`, `Metis`, `Curator`, `Momus`, parallel `Wave Workers`, and `F1–F4`.
- **[orchestration/example-v50-assignments.md](./orchestration/example-v50-assignments.md)** — Real sanitized 5-wave, 11-item (`6 pro` / `5 flash`) orchestration matrix from LVS v5.0.

---

## Proof It Works: 8 Bugs Killed Before Line 1 of Code

During a single planning pass (LVS v5.0: Clean QR Payments + Manager Role + Pre-Registered Google Login), our adversarial review gates stopped all of these **before any source file was touched**:

| Caught By | Real Bug Prevented | Impact Avoided |
|---|---|---|
| **Metis** | Missing `id="dash-pnl-card"` + unguarded P&L DOM writes in `renderDashboard()` | Runtime `TypeError` crashing Dashboard for every Manager login |
| **Metis** | `findStaffByPinHash(null / "")` matching PINless Google-only Managers | Critical authentication bypass without a PIN |
| **Metis** | `1500ms` sync debounce killed when Admin logs out right after adding a Manager | Stale SQLite DB causing `403 Forbidden` on first Google login |
| **Metis** | Google `tokeninfo` returning `"email_verified": "true"` as a string + SW intercepting GSI | Valid Google logins rejected & offline Service Worker crash |
| **Metis** | Unguarded `Unlock Morning / Closing` cash buttons inside `close.js` | Manager could unlock and overwrite locked shift cash counts |
| **Momus** | Existing `v40` Suite 7 test seeded an `attendant` for cycle-mode toggle | Immediate CI failure when locking cycle-mode to Admin |
| **Momus** | Missed `#dash-alert-queue`, `#dash-alert-rewards`, and `switchTab()` button label | Broken Manager Overview chips & relabeled portal button |
| **Momus** | Wrong keypad attribute citation (`data-k` vs actual `data-key`) | Eliminated broken test/UI selector assumptions |

---

## 60-Second Quickstart (Copy-Paste Prompts)

<details>
<summary><strong>Step 1 — Explore & Align First (Zero Code Edits)</strong></summary>

```text
I want to add [DESCRIBE FEATURE OR BUG FIX].
Before implementing anything, inspect the codebase to see what parts are affected, explain your recommendation, and ask me any clarifying questions. Do not implement anything yet.
```

</details>

<details>
<summary><strong>Step 2 — Run the Planning Pipeline (Prometheus -> Metis -> Curator -> Momus)</strong></summary>

```text
Plan this using skills (Prometheus, Explore, Metis, Curator, Momus). Create phases/waves for the plan and assign agents and models (balanced pro vs flash) to each phase — orchestration and model delegation only, no implementation yet. Report back to me once Momus approves the plan.
```

</details>

<details>
<summary><strong>Step 3 — Execute Waves & Ship with Final Verification (Atlas -> F1-F4)</strong></summary>

```text
Execute the approved plan using skills (Atlas orchestration, wave-by-wave delegation, full tests, release/deploy, and Final Verification Wave F1-F4). Report back to me once done with all verdicts and evidence.
```

</details>

More prompts and full plan/assignment Markdown templates live in [guides/04-reusable-prompts-and-templates.md](./guides/04-reusable-prompts-and-templates.md).

---

## Core Engineering Rules We Never Break

1. **Plan First, Code Second** — Zero source edits until `Momus` returns `VERDICT: APPROVE` with 100% file/line verification.
2. **Disjoint File Ownership Per Wave** — Parallel workers in the same wave never edit the same file.
3. **Balanced Model Spend** — `pro` handles architecture, auth/RBAC, E2E tests, releases, and security reviews; `flash` handles exploration, bounded endpoints, markup/CSS, localized views, browser QA, and diff audits.
4. **Evidence Over Claims** — Every task saves real command/test evidence; no release ships unless **F1, F2, F3, and F4 all APPROVE**.
5. **Clean Git History** — Local agent plans, drafts, and QA logs stay outside production release commits.
