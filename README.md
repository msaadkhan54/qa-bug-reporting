# Bug Reporting & Release Notes — Assignment No. 3

**Author:** Muhammad Saad Khan  
**Program:** 10Pearls SHINE Internship — Quality Assurance (Manual + Automation)  
**Deliverable:** `Assignment_3_Bug_Reports_and_Release_Notes.xlsx`  
**Repository:** `https://github.com/msaadkhan54/qa-bug-reporting-assignment-3`

---

## Project Overview

This repository contains the complete **Assignment No. 3 (Bug Reporting)** deliverable for the **10Pearls SHINE QA Internship**. It documents **14 distinct software defects (`BUG-001` – `BUG-014`)** discovered through exploratory testing across four publicly available QA demo applications:

* **Buggy Cars Rating:** `https://buggy.justtestit.org/`
* **ParaBank:** `https://parabank.parasoft.com/parabank`
* **TutorialsNinja Demo:** `https://tutorialsninja.com/demo`
* **OrangeHRM Demo:** `https://opensource-demo.orangehrmlive.com/`

Each defect is documented using an industry-standard bug report structure, complete with severity/priority classification, reproducible steps, expected vs. actual results, and an executive **Release Notes & Summary** dashboard inside the Excel workbook.

---

## Workbook Structure

| Worksheet Tab | Contents |
| :--- | :--- |
| **`Bug Reports`** | 14 structured defects (`BUG-001` – `BUG-014`) with **Bug ID**, **Application / Module**, **Bug Type**, **Title / Summary**, **Description**, **Steps to Reproduce**, **Expected Result**, **Actual Result**, **Severity**, **Priority**, **Environment**, and **Status**. Includes dropdown data validations, conditional formatting badges, frozen headers, and AutoFilter. |
| **`Release Notes & Summary`** | Dynamic KPI dashboard powered by Excel formulas (`COUNTA`, `COUNTIF`), **Severity Breakdown** table + column chart, **Defect Type Breakdown** table + pie chart, and **Executive Release Notes** summarizing risks and quality observations. |

---

## Defect Summary

### By Severity
| Severity | Count | Share | Highlighted Issues |
| :--- | :---: | :---: | :--- |
| **Critical** | `1` | `7.1%` | `BUG-005` — ParaBank Fund Transfer accepts negative/zero amounts (`-$500`). |
| **High** | `4` | `28.6%` | `BUG-001` (Buggy Cars Rating), `BUG-006` (ParaBank), `BUG-007` (ParaBank), `BUG-009` (TutorialsNinja). |
| **Medium** | `4` | `28.6%` | `BUG-002`, `BUG-003`, `BUG-012`, `BUG-013`. |
| **Low** | `5` | `35.7%` | `BUG-004`, `BUG-008`, `BUG-010`, `BUG-011`, `BUG-014`. |
| **Total** | **`14`** | **`100.0%`** | **All open (`Status: Open`)** |

### By Defect Type
* **Functional:** `5`
* **Validation:** `4`
* **UI / Visual:** `3`
* **Usability:** `2`

---

## Key Quality Observations

1. **Input Validation & Transactional Integrity (Highest Risk):** Both ParaBank (`BUG-005`, `BUG-006`) and TutorialsNinja (`BUG-009`) lack strict client-side and server-side numeric/positive-amount validation, allowing invalid data into financial and cart workflows.
2. **Error Handling & Security Hygiene:** Buggy Cars Rating (`BUG-001`) exposes raw backend exception messages instead of inline password policy guidance, and ParaBank (`BUG-007`) returns generic internal server errors on special characters or blank login attempts.
3. **UI/UX & Responsive Polish:** Minor layout issues including horizontal text overflow on unbroken comments (`BUG-004`), uneven product card heights (`BUG-011`), and date-picker clipping on `1366x768` viewports (`BUG-014`).

---

## How to Review This Repository

1. Download **`Assignment_3_Bug_Reports_and_Release_Notes.xlsx`**.
2. Open the **`Release Notes & Summary`** tab first for the executive KPI cards, charts, and written release notes.
3. Switch to the **`Bug Reports`** tab to inspect or filter individual defects (`BUG-001` – `BUG-014`) by **Application**, **Bug Type**, **Severity**, **Priority**, or **Status**.
