---
name: peer-review
description: Systematic scientific peer review and thesis evaluation toolkit. Evaluate methodology, statistics, system design, reproducibility, ethics, figure/table integrity, reporting standards, and claim-evidence alignment.
allowed-tools: [read, write, edit, bash]
---

# Scientific Critical Evaluation and Peer Review

## Overview

Peer review is a systematic process for evaluating scientific manuscripts, theses, and research proposals. Assess methodology, statistics, system architecture, reproducibility, ethics, and reporting standards. Apply this skill for thesis and manuscript evaluation across disciplines with constructive, rigorous evaluation.

## When to Use This Skill

This skill should be used when:
- Conducting formal peer review or defense simulation of academic theses and manuscripts
- Evaluating research methodology, experimental design, and empirical rigor
- Auditing statistical analyses and empirical claims against data
- Evaluating system design, architectural justifications, and reproducibility
- Checking citations, claim-evidence alignment, and factual backing
- Simulating panel defense questions and stress-testing academic arguments

---

## Peer Review Workflow

Conduct review systematically through the following stages:

### Stage 1: Initial Assessment (Macro Scope)

Begin with a high-level evaluation to determine the thesis's scope, novelty, and defense safety.

**Key Questions:**
- What is the central research question, problem statement, or hypothesis?
- What are the main deliverables, findings, and conclusions?
- Is the work scientifically sound, empirically justified, and practically significant?
- Are there immediate fatal flaws (unsupported core claims, fabricated citations, unverified numbers)?

**Output:** Executive summary capturing the thesis's core argument, defense viability, and initial impression.

### Stage 2: Detailed Section-by-Section Review

Conduct a thorough evaluation of each section, documenting specific concerns, evidence gaps, and strengths.

#### Abstract and Problem Statement
- **Accuracy:** Does the abstract/intro accurately reflect the study's scope and actual deliverables?
- **Clarity:** Is the problem statement specific, measurable, and bounded?
- **Significance:** Is the institutional/social/scientific rationale justified with verified facts?

#### Literature Review & Theoretical Framework
- **Synthesis:** Is literature synthesized by themes and ideas rather than an annotated bibliography?
- **Currency & Relevance:** Are recent and seminal sources cited?
- **Gap Identification:** Does the review expose the precise gap that motivates this study?
- **Citation Integrity:** Are citations verified against actual published work, or are they unverified/hallucinated?

#### Methodology & Architecture
- **Justification:** Does the author justify *why* specific methods, technologies, or architectures were chosen?
- **Reproducibility:** Can another researcher or engineer replicate the design from the text provided?
- **Validity & Threats:** Are internal/external validity, sampling limitations, and constraints addressed?
- **Ethics & Compliance:** Are privacy (e.g., Data Privacy Act), consent, and security controls detailed?

#### Results, Implementation & Discussion
- **Claim-Evidence Alignment:** Are conclusions strictly supported by the empirical data or working system?
- **No Over-interpretation:** Are findings kept factual, saving interpretation for the Discussion?
- **Limitations:** Are boundaries, performance bottlenecks, and operational constraints candidly acknowledged?

### Stage 3: Consistency and Integrity Audit

- **Cross-References:** Every table, figure, and appendix referenced must exist and match text claims.
- **Terminology Stability:** Consistent naming conventions throughout (no drifting terminology).
- **Numbers and Statistics:** Arithmetic recalculation of percentages, counts, and reported metrics.

### Stage 4: Panel Defense Stress-Testing

Simulate defense panel questioning:
- Formulate the sharpest 3–5 questions a critical panelist will ask.
- Classify issues by severity:
  - 🔴 **CRITICAL**: Threatens defense passage (unverified citations, data contradictions, missing methodology).
  - 🟡 **SIGNIFICANT**: Weakens academic rigor; panel will likely challenge.
  - 🟢 **MINOR**: Formatting, polish, stylistic improvements.

## Report Structure

1. **Executive Assessment & Defense Viability**
2. **Critical Weaknesses (Showstoppers)**
3. **Section-by-Section Line Audit**
4. **Simulated Panel Defense Questions**
5. **Actionable Remediation Checklist**
