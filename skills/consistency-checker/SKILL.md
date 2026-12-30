---
name: consistency-checker
description: Systematic pre-submission consistency audit for academic manuscripts and theses. Performs exhaustive checks across 10 categories: cross-references (tables, figures, citations), variable definitions, sample sizes, methodology alignment, claim-evidence coherence, and common pitfalls.
allowed-tools: [read, write, edit, bash]
---

# Academic Manuscript and Thesis Consistency Audit

## Overview

Act as a meticulous academic referee, technical editor, and defense panel auditor. Perform an exhaustive line-by-line consistency and accuracy audit of all provided documents (chapters, verification tables, source files).

**Critical principles:**
- Do not summarize the paper.
- Do not assume correctness.
- Treat this as formal pre-defense quality control.

## 10 Audit Categories

### 1. Cross-Reference and Citation Audit
- Verify every cited author/year appears in the reference list.
- Check for orphan references (in bibliography but unreferenced in body).
- Verify in-text numbers, table numbers, and figure references.
- Flag unverified citations or reliance on unpublished data.

### 2. Table & Figure Audit
- Observation counts, sample sizes, and percentages are arithmetically consistent.
- Table and figure notes explain all acronyms and symbols.
- Text claims about tables/figures match the numbers shown.

### 3. Terminology and Acronym Inventory
- Each acronym defined at first use.
- Core concepts named consistently without semantic drift.

### 4. Sample and Scope Consistency
- Target populations, scope, and exclusions remain consistent across chapters.
- Stated constraints in Chapter 1 match the methodology in Chapter 3.

### 5. Methodology Alignment
- Research questions match objectives, methodology, and evaluation metrics.
- Promised analyses and architectural components are delivered.

### 6. Structural & Heading Coherence
- Chapter hierarchy and section numbering sequential and standard.

### 7. Cross-Document Coherence
- Main draft matches concept papers, verification tables, and requirements documents.

### 8. Factual and Quantitative Grounding
- All quantitative claims backed by observation, documented records, or explicitly tagged as pending estimates.

### 9. Tone and Defensive Language
- Objective, clear academic tone without ungrounded speculation or excessive self-apology.

### 10. Common Defense Pitfalls
- Overreliance on single unverified sources.
- Conflating proposed features with proven outcomes.
- Unsubstantiated claims of efficiency or security gains.
