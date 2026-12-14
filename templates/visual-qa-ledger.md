# Visual QA & Fidelity Ledger

Run after every generation batch or UI build. An asset or section is **not** `approved` until all applicable checks pass at 100%, thumbnail, and responsive sizes.

---

## 1. Asset / Section Audit Table

| ID / Section | Render Contract / Type | Reference Source | Top Findings (Slop / 6-Axis / Contrast / Crop) | Action | State |
|---|---|---|---|---|---|
| `01-hero` | `C1 integrated-scene` | `refs/01-hero.png` | `<list concrete findings; never write "none" without proof>` | `fix` / `edit` / `none` | `generated` / `approved` |
| `02-...` | | | | | |

---

## 2. Two-Round Polish Log

### Round 1
- **Screenshots / Images Inspected**: `<paths + viewports>`
- **Top 3 Most Damaging Defects**:
  1.
  2.
  3.
- **Fixes Applied**:

### Round 2
- **Re-inspected Outputs**: `<paths + viewports>`
- **Remaining Defects / Accepted Deviations**:
- **Cover-the-Logo & Grey-Block Test**: `PASS` / `FAIL` (`<why>`)

---

## 3. Captured Taste Rules (If User Corrected Output)

- **Rule**: `<class-level rule with exact token/value>`
  - **Why**: `<user's words or *inferred*>`
  - **Scope**: `component` | `brand` | `global`
