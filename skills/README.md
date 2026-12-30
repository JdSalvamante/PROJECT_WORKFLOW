# Included Skills Library (33 Skills)

Every skill in this folder is a self-contained `SKILL.md` (plus any supporting reference files) from the workflow used to plan, review, build, test, and ship the Laundry Verification System.

---

## How to Use These Skills

### Option A — Copy into Your Agent Skills Folder
Copy any individual skill folder (or the entire `skills/` directory) into your coding agent's skills root:
- **Antigravity (Global)**: `~/.gemini/antigravity/skills/<skill-name>/SKILL.md` (or package as a plugin via `/plugin`)
- **Workspace-Local (Any Project)**: `<project-root>/.agent/skills/<skill-name>/SKILL.md`
- **Other Coding Agents (Claude Code / Cursor / Codex)**: Copy the skill folders into your agent's configured skills directory (or import them via Antigravity's `migrate-agent-settings` skill).

### Option B — Reference Directly in Prompts
Even without installing them globally, you can point any AI coding assistant directly at a skill file (for example: *"Read `skills/prometheus/SKILL.md` and `skills/metis/SKILL.md` and follow their instructions to plan this feature."*).

---

## Categorized Skill Index

### 1. Core Planning & Multi-Agent Orchestration (The Workflow Backbone)
| Skill | Role in the Pipeline |
|---|---|
| [prometheus](./prometheus/SKILL.md) | Strategic planning consultant — interviews user, explores codebase, writes decision-complete plans (never writes code). |
| [explore](./explore/SKILL.md) | Fast read-only codebase researcher — maps files, symbols, line ranges, and conventions. |
| [metis](./metis/SKILL.md) | Pre-planning gap analyst — catches crashes, security holes, AI-slop patterns, and writes executable QA criteria. |
| [curator](./curator/SKILL.md) | Task-to-agent assignment specialist — creates balanced `pro`/`flash` delegation tables and file ownership boundaries. |
| [momus](./momus/SKILL.md) | Rigorous plan verifier — checks 100% of file/line references and gates execution (`APPROVE` / `REJECT`, max 3 issues/pass). |
| [atlas](./atlas/SKILL.md) | Execution orchestrator — dispatches parallel waves, enforces 4-phase QA, handles retries/escalations, and runs Final Verification Gates. |
| [using-superpowers](./using-superpowers/SKILL.md) | Session discipline — establishes skill discovery and mandatory skill invocation before acting. |
| [dispatching-parallel-agents](./dispatching-parallel-agents/SKILL.md) | Pattern for fanning out 2+ independent tasks cleanly without shared-state collisions. |
| [subagent-driven-development](./subagent-driven-development/SKILL.md) | Executing implementation plans with independent subagents in the current session. |
| [executing-plans](./executing-plans/SKILL.md) | Structured execution of written implementation plans with review checkpoints. |
| [writing-plans](./writing-plans/SKILL.md) | Creating structured, multi-step specs and implementation plans before touching code. |
| [writing-skills](./writing-skills/SKILL.md) | Authoring, editing, and verifying new reusable agent skills. |

### 2. Requirements, Architecture & Research
| Skill | Purpose |
|---|---|
| [brainstorming](./brainstorming/SKILL.md) | Explores user intent, tradeoffs, and design options before building features or changing behavior. |
| [grill-me](./grill-me/SKILL.md) | Relentless interactive interview to stress-test a plan and resolve every design decision branch. |
| [oracle](./oracle/SKILL.md) | Strategic technical advisor for architecture tradeoffs and complex multi-system debugging. |
| [librarian](./librarian/SKILL.md) | External research specialist for official docs, API references, and library pitfalls. |

### 3. Engineering, Testing, Debugging & Code Review
| Skill | Purpose |
|---|---|
| [test-driven-development](./test-driven-development/SKILL.md) | Write targeted/failing tests before implementation code for features and bugfixes. |
| [systematic-debugging](./systematic-debugging/SKILL.md) | Root-cause investigation discipline before proposing or applying bug fixes. |
| [verification-before-completion](./verification-before-completion/SKILL.md) | Evidence before assertions — run real verification commands before claiming anything passes. |
| [code-review-skill](./code-review-skill/SKILL.md) | Multi-language code review & security checklist (TypeScript, React, Python, Go, Java, Rust, etc.). |
| [requesting-code-review](./requesting-code-review/SKILL.md) | Pre-merge verification checklist when completing major features or tasks. |
| [receiving-code-review](./receiving-code-review/SKILL.md) | Rigorous technical verification when evaluating and acting on code review feedback. |

### 4. Git & Delivery Hygiene
| Skill | Purpose |
|---|---|
| [using-git-worktrees](./using-git-worktrees/SKILL.md) | Isolated git worktrees for parallel feature work with safety checks. |
| [finishing-a-development-branch](./finishing-a-development-branch/SKILL.md) | Structured completion workflow for merging, creating PRs, or cleaning up branches after tests pass. |

### 5. Frontend Design & Visual QA
| Skill | Purpose |
|---|---|
| [frontend-design](./frontend-design/SKILL.md) | Production-grade, distinctive web UI design without generic templates. |
| [design-taste-frontend](./design-taste-frontend/SKILL.md) | Anti-slop design direction and audit-first redesign guidance for landing pages and apps. |
| [multimodal-looker](./multimodal-looker/SKILL.md) | Visual QA and media analysis for screenshots, UI verification, accessibility, and design audits. |

### 6. Document, Financial & Academic Review Utilities
| Skill | Purpose |
|---|---|
| [officecli](./officecli/SKILL.md) | Inspect, proofread, create, and edit `.docx`, `.xlsx`, and `.pptx` Office files via CLI. |
| [receipt-logbook-auditing](./receipt-logbook-auditing/SKILL.md) | Audit financial receipts, invoices, and expense records against logbooks and ledgers. |
| [academic-thesis-review](./academic-thesis-review/SKILL.md) | 3-round review workflow for master's and empirical academic theses. |
| [consistency-checker](./consistency-checker/SKILL.md) | Exhaustive 10-category pre-submission consistency audit for manuscripts and theses. |
| [peer-review](./peer-review/SKILL.md) | Systematic scientific peer-review and methodology/statistics evaluation toolkit. |
| [thesis-writing](./thesis-writing/SKILL.md) | Structuring, drafting, and editing undergraduate through doctoral research write-ups. |
