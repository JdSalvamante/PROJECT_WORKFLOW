---
name: academic-thesis-review
description: Multi-round review skill for academic master's and applied empirical theses. Uses a 3-round review strategy (macro structure, per-chapter deep review, inter-chapter consistency) with anti-anchoring iterative verification.
license: MIT
metadata:
  author: wmpluto
  version: "1.1.0"
  repository: https://github.com/wmpluto/academic-thesis-review-skill
allowed-tools: [read, write, edit, bash]
---

# Skill: Academic Thesis Review

## Description
Multi-round academic review of master's and applied empirical theses. Uses a 3-round review strategy (macro → per-chapter → inter-chapter consistency). Acts as a strict panel reviewer, producing actionable revision comments. Supports iterative version cycles.

## Prerequisites
- Thesis file in `.docx` or Markdown format.
- If `review_results.md` exists in the working directory, iterative mode is triggered automatically.

---

## Part I: Rules & Instructions

### Execution Order

```
Round 1 ─┐                             ┐
         ├─ (parallel or sequential) ───├→ Round 3 → Consolidate → User revises
Round 2 ─┘                             ┘
```

- **Round 1:** Reviews full thesis text. Output: macro structure review + chapter dependency map.
- **Round 2:** Reviews chapters sequentially in document order. Output: per-chapter issues + summary cards.
- **Round 3:** Inter-chapter consistency review based on dependency map from Round 1.
- All 3 rounds review the same text before consolidation.

### Severity Rubric
- 🔴 **Immediate fix** — threatens defense passage or credibility (data contradictions, unanswered research questions, method mismatch, unverified citations).
- 🟡 **Strongly recommended** — weakens academic quality (underdeveloped argument, weak literature link, terminology drift).
- 🟢 **Quality improvement** — wording, polish, or stylistic refinement.

---

## Phase 1: Text Extraction

Extract plain text from `.docx` via Python or read markdown files directly into working memory or `review_artifacts/`.

---

## Phase 2: Three-Round Review

### Round 1: Macro Structure Review
- Overall structure & flow
- Research Question → Objective → Deliverable chain
- Theory & literature utilization
- Scope & contribution validity
- Output: Chapter Dependency Map

### Round 2: Per-Chapter Deep Review
- Data consistency (actively recalculate arithmetic, sample sizes, percentages)
- Internal logic & claim-evidence alignment
- Methodological rigor & reproducibility
- Literature review gap grounding
- Writing quality & terminology precision

### Round 3: Inter-Chapter Consistency Review
- Reconcile promises in earlier chapters (e.g., Chapter 1) with delivery in later chapters.
- Cross-check assumptions, constraints, and data definitions.
