---
name: receipt-logbook-auditing
description: Use when auditing financial receipts, invoices, expense records, and reconciling them against logbooks or ledgers
---

# Receipt & Logbook Auditing Protocol

A rigorous, zero-hallucination protocol for extracting, reconciling, and verifying physical receipts against physical or digital logbooks.

## Core Invariants

1. **Arithmetic Invariant**: 
   - Every receipt line: $\text{Quantity} \times \text{Unit Price} = \text{Line Total}$.
   - Receipt total: $\sum \text{Line Totals} + \text{Tax} - \text{Discounts} = \text{Receipt Total}$.
   - NEVER assume math is correct on printed receipts; always recompute.
2. **Reconciliation Invariant**:
   - Each logged entry must have an identifiable source receipt.
   - $\text{Receipt Total} == \text{Logbook Amount}$. If variance $\neq 0$, flag as Discrepancy.
3. **Temporal Invariant**:
   - Date must fall within the audit window (e.g., Sept 12 to Oct 15).
   - Log date should be on or reasonably after receipt date (never predated).
4. **Routing & Custody Invariant**:
   - Log entry must specify Source/Origin (where it came from) and Destination (where it is going).
   - Log entry must specify purpose/item classification.
5. **Completeness & Uniqueness**:
   - No orphan receipts (receipt exists with no corresponding logbook row).
   - No phantom log rows (log entry with no physical receipt).
   - Flag duplicate invoice/receipt numbers or identical amounts on the same day.

## Audit Workflow

```
1. Image Extraction (Multimodal OCR)
   ├─ receipts/  → Parse: Receipt #, Date, Vendor, Line Items, Computed Total, Stated Total
   └─ logbooks/  → Parse: Entry #, Date, Ref #, Source, Destination, Recorded Amount
          │
2. Structured Data Generation
   └─ Export to normalized JSON / CSV (receipts.json, logbooks.json)
          │
3. Automated Script Verification (Python)
   ├─ Recompute line-item math and totals
   ├─ Join on Receipt #, Date, or Reference
   ├─ Calculate Variances (Receipt - Logbook)
   └─ Identify Duplicates, Orphan Receipts, Phantom Logs
          │
4. Formal Audit Report Generation
   ├─ Executive Summary (Total receipts, Total logged, Net discrepancy)
   ├─ Discrepancy Matrix (Itemized mismatches with file references)
   ├─ Unreconciled Items (Missing receipts, unlogged entries)
   └─ Clean Reconciliation Ledger
```

## Discrepancy Severity Classifications

- **HIGH (Red)**:
  - Cash variance between receipt and logbook ($\Delta > 0$).
  - Phantom entry (log entry has no supporting receipt).
  - Out-of-period transaction.
  - Duplicate receipt claimed multiple times.
- **MEDIUM (Yellow)**:
  - Arithmetic error on the receipt itself (vendor miscalculation).
  - Missing routing metadata (source or destination blank in logbook).
  - Date mismatch between receipt and log entry (>2 business days).
- **LOW (Blue)**:
  - Illegible vendor name or missing receipt number where amount and date match cleanly.
  - Minor rounding differences ($\le 0.05$).
