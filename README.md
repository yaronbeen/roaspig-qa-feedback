# ROASPIG QA Feedback — Consolidated Report

**Date:** 07/04/2026  
**Testers:** Estifanos F., Raz Muhammad, Yunus, Thomas Duringer, Jelena P., Milena Kireva, Mones Ardehniri  
**Total items:** 151 (45 bugs · 48 UX/confusion · 58 improvements)

## Files

| File | Description |
|---|---|
| `consolidated-feedback.csv` | Primary deliverable — all items, deduplicated, with tester attribution, category, severity, reproducibility, and cross-tester duplicate flags |
| `consolidated-feedback.md` | Human-readable version with full descriptions grouped by category and cross-tester duplicate summary |

## CSV Columns

| Column | Description |
|---|---|
| `ID` | Original tester ID (e.g. `TD_001`, `JP_I03`, `RS-116`) |
| `Tester` | Full tester name |
| `Category` | `Bug` / `UX / Confusion` / `Improvement` |
| `Type` | `Bug` / `Confusion` / `Improvement` (as filed by tester) |
| `Feature / Area` | Screen or feature the item relates to |
| `Description` | Full description as written by the tester |
| `Severity / Impact` | `High` / `Medium` / `Low` (for UX and improvement items) |
| `Reproducibility` | `Always` / `Sometimes` / `Once` (for bugs) |
| `Cross-Tester Duplicate` | `Yes` if the same issue was independently reported by another tester |
| `Link / Context` | Screenshot, video, or jam.dev link provided by the tester |
| `Notes` | Merge notes, overlap flags, or additional context |

## Tester Prefixes

| Prefix | Tester |
|---|---|
| `EF_` | Estifanos F. |
| `AH_` | Raz Muhammad (non-standard sheet, no QA Report tab) |
| `yb_` | Yunus |
| `TD_` | Thomas Duringer |
| `TD_GF_` | Thomas Duringer (general feedback file) |
| `JP_` | Jelena P. |
| `MK_` | Milena Kireva |
| `RS-` | Mones Ardehniri (used RS- prefix instead of initials) |

## Deduplication Notes

- Intra-tester duplicates (same issue filed in both QA Report and Improvement Suggestions sheets) were merged, keeping the bug-sheet version
- Cross-tester duplicates are **kept** and flagged — independent reports from different testers are a signal of priority, not noise
- Items marked `Cross-Tester Duplicate = Yes` are the highest-priority candidates for immediate action
