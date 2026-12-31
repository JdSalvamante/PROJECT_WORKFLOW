# 1st Phase: Planning (Beginner Friendly Guide)

> **Reading time:** ~2 minutes. No coding experience needed.

---

## The Golden Rule

**Never let the AI write code right away.**

Think of building an app like building a house. You draw the **blueprint** first before buying bricks. In software, **1st Phase: Planning** is drawing that blueprint with AI so nothing breaks later.

---

## The 5 Simple Steps of Phase 1

```mermaid
flowchart LR
    A["1. Share Your Idea"] --> B["2. AI Reads Your Files"]
    B --> C["3. AI Spots Hidden Problems"]
    C --> D["4. Split the Work"]
    D --> E["5. Final Approval Check"]
    E -- "Found a mistake" --> C
    E -- "APPROVE" --> F["Ready to Build!"]
```

### Step 1 — Talk It Out (`Prometheus`)
- Tell the AI what you want in plain words.
- **Example:** *"I want a Manager account and a Login with Google button. Don't code yet."*
- The AI asks a few quick questions so you both agree on what to build and what **not** to touch.

### Step 2 — Check Existing Files (`Explore`)
- Helper AIs read your project folders first.
- They find the exact files and line numbers so nobody guesses.

### Step 3 — Hunt for Hidden Traps (`Metis`)
- A second AI acts like a strict checker and asks: *"What could go wrong?"*
- It catches bugs **before** any code is written (like a missing button ID or a login loophole).

### Step 4 — Split the Work (`Curator`)
- The big plan is split into small, safe steps (**Waves**).
- Hard tasks go to the smarter AI (**Pro**). Easy tasks go to the faster AI (**Flash**).

### Step 5 — Final Blueprint Check (`Momus`)
- One last AI double-checks every file name and step in the plan.
- If anything is wrong, it says **REJECT** and we fix the plan.
- Only when it says **APPROVE** do we move to building!

---

## Try It Yourself (Copy-Paste Prompt)

Paste this into your AI assistant on any project:

```text
I want to add [YOUR IDEA HERE].
Do NOT write any code yet.
1. Ask me any clarifying questions first.
2. Check my files to see what parts are affected.
3. Make a simple step-by-step plan and check for anything that could go wrong.
```

---

## Beginner Vocabulary (Plain English)

Whenever you see these words in the rest of this repo, here is what they really mean:

| Word | Plain English Meaning |
|---|---|
| **Prompt** | The message or instruction you type to the AI. |
| **AI Agent** | An AI helper that can read files, run commands, and finish tasks for you. |
| **Subagent** | A specialist mini-agent launched to do one focused job (like checking files or testing a webpage). |
| **Skill** | A saved checklist (`SKILL.md`) that teaches the AI how to do one job the right way. |
| **Codebase** | All the folders and files that make up your app. |
| **Plan / Spec** | A written checklist describing what to build, which files to edit, and how to test it. |
| **Bug** | A mistake in the code that makes the app crash or act wrong. |
| **Edge Case** | An unusual situation that could break the app (like clicking Save twice, losing Wi-Fi, or typing an empty password). |
| **Pro vs. Flash** | Two AI model speeds: **Pro** thinks deeper (for hard work); **Flash** is faster and cheaper (for simple work). |
| **Wave** | A group of small tasks that can be done safely at the same time without stepping on each other's files. |
| **RBAC** | *Role-Based Access Control* — rules that decide who can see what (example: Owner sees everything, Staff sees only the counter). |
| **QA (Quality Assurance)** | Testing the app to prove everything really works before real users touch it. |
| **Production** | The real, live website or app that actual customers and staff use every day. |

---

## Watch & Learn (Verified Beginner Resources)

> **Best way to start:** Watch just the **first 2 videos** so you do not get overwhelmed.

### Step A — What Is an AI Agent?
1. [AI Agents Explained: A Complete Beginner's Guide (YouTube — Oxylabs)](https://www.youtube.com/watch?v=F0oOqtpY9Ps) — Simple difference between a normal chatbot and an AI agent.
2. [IBM Technology: AI Agents Explained (YouTube Playlist)](https://www.youtube.com/playlist?list=PLOspHqNVtKAB6AzNie7BrFhbg4dv4Gfz8) — Short whiteboard explainers with zero heavy jargon.

### Step B — Why Plan Before Coding?
3. [How to Plan AI Apps Properly Before You Code: Spec vs One-Shot AI Coding (YouTube — Unlearn)](https://www.youtube.com/watch?v=0aJYGmngu4Y) — Side-by-side comparison showing why planning first beats one-shot prompting.
4. [Beginner's Guide to Spec-Driven Development (YouTube — Philipp Lackner)](https://www.youtube.com/watch?v=9MImID9o8MQ) — Step-by-step intro to turning an idea into a written plan before coding.
5. [Full Walkthrough: Workflow for AI Coding — Matt Pocock (YouTube — AI Engineer)](https://www.youtube.com/watch?v=-QFHIoCo-Ko) — Covers asking clarifying questions ("grill sessions"), researching files, and slicing work into small steps.
6. [Full Course: Spec-Driven Development with Coding Agents (YouTube — DeepLearningAI)](https://www.youtube.com/watch?v=hy8UstR2NEg) — Deeper course when you are ready to level up.

### Step C — Free Short Reading Guides
- [Google Cloud: What Is Prompt Engineering?](https://cloud.google.com/discover/what-is-prompt-engineering) — 5-minute intro to writing clear AI instructions.
- [Google Prompting Guide 101 (Free PDF)](https://services.google.com/fh/files/misc/gemini_for_workspace_prompt_guide_october_2024_digital_final.pdf) — Easy formula (`Persona + Task + Context + Format`).
- [Anthropic: Building Effective AI Agents](https://resources.anthropic.com/building-effective-ai-agents) — The engineering playbook behind our planner + worker + checker workflow.

---

## Ready for the Next Step?
- Want to see what the finished app looks like? -> [00 — System Blueprint Overview](./00-system-blueprint-overview.md)
- Want the deeper version of Phase 1? -> [01 — Planning Pipeline](./01-planning-pipeline.md)
