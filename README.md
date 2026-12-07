# HOA Budget Template, Cost Allocation & Accounting Spreadsheet (Excel)

<img width="1080" height="790" alt="HOA Budget Template, Cost Allocation and Accounting Spreadsheet Overview" src="https://github.com/user-attachments/assets/2ba64fec-7b91-4e8a-944f-7830f80be4c8" />

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
![Platform](https://img.shields.io/badge/Platform-Microsoft%20Excel%20(365%20%2F%202021%2B)-informational.svg)
![Category](https://img.shields.io/badge/Category-HOA%20Accounting%20%26%20Property%20Management-success.svg)
![Skill Level](https://img.shields.io/badge/Skill%20Level-Beginner%20Friendly%20(No%20Formula%20Editing)-brightgreen.svg)

An all-in-one **HOA budget template, cost allocation model, and operational accounting workbook in Microsoft Excel** built for self-managed homeowners associations, condo and townhome boards, and small property managers. Turn raw bank CSV exports and approved annual budgets into categorized HOA operating and reserve expenses, automated pro-rata owner fee assessments, exception-checked accounts payable logs, and board-ready Budget vs. Actual variance reports—without monthly property management SaaS fees or manual formula maintenance.

> **Try the workflow:** [Open the interactive browser trial](https://hyvoid.github.io/hoa-budget-accounting-spreadsheet/) — Explore a representative HOA expense categorization, variance, and allocation workflow in your browser. This GitHub Pages experience demonstrates the problem-solving process; it does not include the full analysis capabilities, persistent records, or multi-sheet validation engine of the Excel workbook.
>
> **Use the Excel workbook:** [Get the HOA Budget & Accounting Excel Workbook (.xlsx)](https://theseusworkshop.com/l/stwjpi?utm_source=github&utm_medium=GitHub%20README) — Download the complete, reusable offline Microsoft Excel workbook (Excel 365 / 2021+) with pre-built dynamic-array formulas, customizable vendor mapping rules, full duplicate/anomaly validation, and board reporting tabs.

<img width="1436" height="790" alt="HOA Budget Template Excel Dashboard and Cost Allocation Calculator Preview" src="https://github.com/user-attachments/assets/17079dbe-86aa-4257-982c-c87d497cb5af" />

---

## Browser Trial vs. Excel Workbook at a Glance

The GitHub Pages browser trial and the downloadable Excel workbook address the same HOA financial control workflow, but they serve different purposes. The browser trial lets you walk through a representative input-to-output flow online to see how the methodology works, while the **Excel Workbook (`.xlsx`)** is the full operational tool containing all 11 structured worksheets across five architectural layers for recurring monthly closes and multi-year HOA recordkeeping.

| Capability / Component | Browser Trial (GitHub Pages) | Excel Workbook (`.xlsx`) |
| :--- | :---: | :---: |
| **Best For** | Exploring a representative HOA categorization and allocation flow before adopting the workbook | Running recurring monthly HOA bookkeeping, reserve tracking, vendor audits, and board reporting on real community data |
| **Privacy & Offline Use** | Runs in a web browser; do not upload production or confidential HOA data without independently reviewing current data-handling behavior (this README does not claim local-only processing or zero retention) | Runs locally offline in Microsoft Excel (365 / 2021+); files stay on your own device or chosen storage |
| **Save & Reuse Work** | Single-session walkthrough; not built for permanent multi-month or multi-year recordkeeping | Reusable local `.xlsx` file supporting up to ~50,000 transaction rows/year and ~2,000 residential units across fiscal years |
| **Core Architecture** | Simplified, representative web logic | Complete 11-sheet, 5-layer workbook (`SYS`, `DIM`, `INP`, `ENG`, `RPT`, `DASH`) with dynamic-array formulas |
| **Chart of Accounts & Vendor Keyword Mapping** | Representative expense categorization walkthrough | Customizable `DIM_CostMapping` dictionary + automated `ENG_CostCleansing` classification with explicit `Unmapped` routing |
| **Operating Budget vs. Actual & Variance Alerts** | Illustrative variance view | Full 12-month `RPT_MonthlySummary` matrix + `RPT_BudgetVariance` with configurable overrun thresholds and burn-rate alerts |
| **Pro-Rata Owner Cost Allocation** | Basic allocation demonstration | Full `DIM_Owners` & `ENG_Allocation` engine computing square-footage, equal-share, and custom-weighted assessments side by side |
| **Accounts Payable Duplicate & Exception Audit** | — *(full audit layer requires Excel)* | Dedicated `SYS_Validation` engine flagging same-payee/same-amount duplicate windows, unmapped entries, and negative reversals |
| **Board Management Dashboard** | Representative summary view | Complete `DASH_Management` KPI and Top-5 budget overrun view driven downstream from validated reporting sheets |
| **Access** | [Open Browser Trial](https://hyvoid.github.io/hoa-budget-accounting-spreadsheet/) | [Get Excel Workbook (.xlsx)](https://theseusworkshop.com/l/stwjpi?utm_source=github&utm_medium=GitHub%20README) |

---

## What It Helps You Track

Instead of manually sorting an unstructured bank ledger or paying recurring per-unit fees for enterprise HOA software, this workbook maps common homeowners association financial bottlenecks directly to structured inputs, controls, and board-ready outputs:

| Common HOA Financial Pain Point | What the Workbook Handles (Inputs, Rules & Controls) | Result or Board Decision Supported |
| :--- | :--- | :--- |
| **Messy Bank CSV Exports & Uncategorized Spend** | **Chart of Accounts (COA) & Keyword Mapping (`DIM_CostMapping`, `ENG_CostCleansing`)** across landscaping, utilities, insurance, pool, legal, and reserve categories | Automatically standardizes dates and maps raw bank descriptions into consistent Operating vs. Reserve categories while isolating unmapped rows |
| **Unexpected Maintenance & Utility Overruns** | **Monthly & YTD Budget vs. Actual Variance (`RPT_MonthlySummary`, `RPT_BudgetVariance`)** tracking YTD spend, burn rate, remaining budget %, and threshold alerts | Highlights specific overspending cost centers early—before reserve balances are silently depleted |
| **Disputed HOA Dues & Special Assessments** | **Unit-Level Cost Pools & Pro-Rata Allocation (`DIM_Owners`, `ENG_Allocation`)** supporting square footage, equal share, and custom unit weightings | Produces transparent, auditable homeowner assessments aligned with your community's CC&R rules |
| **Double-Paid Vendor Bills & Unnoticed Reversals** | **Accounts Payable Exception Audit (`SYS_Validation`)** checking same-payee, same-amount payments within a configurable date window plus credits and refunds | Quarantines suspected duplicate payments, negative reversals, and unmapped rows for treasurer review before reports go to the board |
| **Long, Unfocused HOA Board Meetings** | **Executive KPI & Top-5 Overrun Summary (`DASH_Management`)** combining total cash burn, cost per unit, health indicators, and ranked variances | Condenses general ledger detail into a 1-page board review so volunteer directors can focus on the top financial priorities |

---

## Quick Start Workflow

The Excel workbook is structured so that volunteer treasurers and property managers can run a consistent monthly close without writing `VLOOKUP` formulas, refreshing Pivot Tables, or dragging formulas down rows.

### Step 1: Configure Fiscal Period, Thresholds & Allocation Rules (`SYS_Parameters`)
Set your active fiscal year, reporting month, currency, budget overrun warning threshold (for example, 10%), duplicate-payment lookback window (in days), and default HOA dues allocation method (square footage or equal split). These central parameters control every downstream sheet automatically.

### Step 2: Maintain Master Data (`DIM_CostMapping` & `DIM_Owners`)
Set up your community's unit roster—including unit IDs, owner names, square footage, and allocation weights—along with your vendor keyword-to-category mapping dictionary. Once configured, you only update these tables when units change hands or a new recurring vendor appears.

### Step 3: Paste Raw Bank Transactions & Approved Budgets (`INP_Transactions` & `INP_Budget`)
Export your monthly checking or reserve account activity from your bank and paste raw transaction rows (date, reference, payee, description, amount) into `INP_Transactions`, alongside your approved monthly and annual budget in `INP_Budget`. Positive amounts represent expenses; negative amounts represent refunds, credits, or reversals.

### Step 4: Run Exception Checks (`SYS_Validation`)
Before trusting any totals, inspect `SYS_Validation`. The workbook automatically surfaces suspected duplicate vendor payments within your configured date window, flags negative reversals, and isolates any `Unmapped` transactions so you can add a keyword rule in `DIM_CostMapping` instead of overriding formulas.

### Step 5: Review Reports & Issue Board Outputs (`RPT_*`, `ENG_Allocation`, `DASH_Management`)
Review the 12-month expenditure matrix (`RPT_MonthlySummary`), ranked Budget vs. Actual overruns (`RPT_BudgetVariance`), and unit-level cost allocations (`ENG_Allocation`). Use `DASH_Management` to walk board members through total cash burn, top variances, and immediate action items.

> **Trying the workflow first?** You can experience a simplified walkthrough of Steps 3–5 using sample data in the [GitHub Pages browser trial](https://hyvoid.github.io/hoa-budget-accounting-spreadsheet/). Persistent master tables, configurable duplicate-window validation, full 12-month matrices, and multi-period reuse require the [Excel workbook (.xlsx)](https://theseusworkshop.com/l/stwjpi?utm_source=github&utm_medium=GitHub%20README).

---

## The Business Logic & Methodology

### The Industry Logic Behind HOA Financial Control (and 4 Costly Blind Spots)

> **Operational Principle:** Self-managed HOA financial crises rarely happen because money disappears overnight—they happen when aggregate bank balances, informal cost splits, and unvalidated ledgers mask category-level deficits until cash reserves are already under strain.

Most basic HOA spreadsheets fail not because of broken arithmetic, but because they leave four structural blind spots unchecked:

#### 1. The "Cash in the Bank" Illusion (Total Balance vs. Category Burn Rate)
- **What happens in practice:** A board looks at a single checking balance—for example, $60,000 in the bank—and concludes the association is comfortably on budget.
- **Why the common approach fails:** A lump-sum bank balance blends long-term capital reserves (such as $45,000 earmarked for future roof replacement) with current operating cash, while hiding category-level overspending.
- **The consequence:** By late summer, landscaping or utility categories may have already consumed 140% of their annual budget, forcing last-minute reserve borrowing or sudden dues hikes.
- **How this workbook addresses it:** `RPT_MonthlySummary` and `RPT_BudgetVariance` separate expenditure by Chart of Accounts category, track YTD burn rate against YTD approved budget, and trigger threshold-based overrun alerts (`🔴`, `🟡`, `🟢`) the month a category drifts off plan.

#### 2. The "Equal Split" Trap (Violating CC&R Cost Allocation Rules)
- **What happens in practice:** When a shared exterior repair, master insurance bill, or private road expense arrives, a volunteer divides the total equally by the number of units.
- **Why the common approach fails:** Many condo, townhome, and planned community CC&Rs legally mandate allocation by **unit square footage** or **percentage of ownership interest** rather than equal split per door.
- **The consequence:** Manual calculator work leads to rounding discrepancies, under-collected assessments, or homeowner challenges from smaller-unit owners who were overcharged.
- **How this workbook addresses it:** `ENG_Allocation` links the active period's eligible common-cost pool directly to `DIM_Owners`, computing square-footage and equal-share assessments side by side so the board can verify both views and apply the governing rule consistently.

#### 3. Silent Money Leaks (Duplicate Vendor Invoices & "Miscellaneous" Dumping)
- **What happens in practice:** Volunteer treasurers typically rotate every 12 to 24 months. During handoffs, a recurring landscaping invoice, pool bill, or repair deposit gets paid twice—or unfamiliar bank debits are parked in a catch-all "Miscellaneous" row.
- **Why the common approach fails:** Standard ledger tabs sum every row indiscriminately without checking for repeated payee/amount patterns or uncategorized descriptions.
- **The consequence:** Duplicate payments go unrecovered, refunds distort true operating spend, and year-end reviews require hours of manual receipt hunting.
- **How this workbook addresses it:** `ENG_CostCleansing` refuses to hide unmatched descriptions—explicitly routing them to an `Unmapped` state—while `SYS_Validation` scans the ledger for same-payee, same-amount payments inside your configured day window and isolates negative credits/reversals for sign-off.

#### 4. Board Meeting Analysis Paralysis (Drowning in Rows Instead of Decisions)
- **What happens in practice:** Volunteer directors receive a 400-row bank printout at a monthly board meeting.
- **Why the common approach fails:** Unfiltered transaction lists treat a $25 supply purchase and a $9,000 recurring water-leak overrun with equal visual weight.
- **The consequence:** Meetings stall on minor receipts while structural budget overruns go unaddressed until the Annual General Meeting (AGM).
- **How this workbook addresses it:** `RPT_BudgetVariance` ranks categories by absolute overrun, and `DASH_Management` surfaces the Top-5 overruns, total cash burn, and system validation health at the top of the report—turning raw transactions into a prioritized decision funnel.

---

### Why HOA Accounting Principles Sound Simple — But Manual Spreadsheets Break Down

Categorizing expenses, checking budgets, and splitting costs across units looks easy in Month 1. It breaks down over a real fiscal year because six operational factors interact continuously across tabs, months, and volunteer handoffs:

| Interacting Factor | What Goes Wrong in a DIY Spreadsheet / Manual Process | How This Workbook Handles It |
| :--- | :--- | :--- |
| **Inconsistent Bank Descriptions & Vendor Names** | Treasurers manually re-type categories for hundreds of rows every month; inconsistent spelling splits one expense across multiple labels | `DIM_CostMapping` centralizes keyword-to-category rules; `ENG_CostCleansing` auto-classifies rows via `XLOOKUP`/`SEARCH` and flags unrecognized items as `Unmapped` |
| **Shifting Reporting Periods (MTD vs. YTD)** | Updating from August to September requires manually editing `SUM` ranges across summary, variance, and allocation sheets | `SYS_Parameters!C5:C6` controls the active year and month centrally, automatically updating `ENG_Allocation`, `RPT_MonthlySummary`, `RPT_BudgetVariance`, and `DASH_Management` |
| **Mixed Allocation Policies Across Units** | Copying a unit list into ad-hoc assessment tabs causes broken weights, rounding drift, and hidden formulas when comparing equal vs. square-footage splits | `DIM_Owners` stores unit areas and weights once; `ENG_Allocation` calculates square-footage and equal-share obligations in parallel from the same active cost pool |
| **Duplicate Payments, Refunds & Credits** | Negative reversals silently net against unrelated costs, and double-paid vendor bills vanish inside long bank exports | `SYS_Validation` applies a configurable `COUNTIFS` lookback window (`SYS_Parameters!C8`) for potential duplicates and isolates negative/unmapped records into an exception queue |
| **Growing Transaction Lists** | Pasting new rows requires dragging formulas down manually—one missed cell quietly drops expenses from totals | Dynamic-array formulas (`LET`, `FILTER`, `BYROW`, `MAKEARRAY`, `HSTACK`) expand automatically as new transactions and units are pasted |
| **Mixed Calculation & Presentation Tabs** | Editing a chart or board summary accidentally overwrites live accounting formulas during meeting prep | A strict one-directional 5-layer architecture keeps `DASH_Management` purely downstream of validated reporting sheets |

---

### Everyday DIY Spreadsheets vs. This Workbook

| Real-World Challenge | Common DIY / Manual Approach | How This Workbook Handles It |
| :--- | :--- | :--- |
| **Monthly Transaction Categorization** | Manually reading bank CSVs and typing categories row by row, leading to inconsistent labels across treasurers | Automated keyword matching in `ENG_CostCleansing` driven by a maintainable `DIM_CostMapping` dictionary |
| **Budget vs. Actual Monitoring** | Checking aggregate totals quarterly or discovering category deficits at year-end | Automated monthly matrix (`RPT_MonthlySummary`) and ranked YTD variance alerts (`RPT_BudgetVariance`) tied to a central warning threshold |
| **Duplicate Bill & Reversal Checks** | Visual spot-checking of long transaction lists or relying on memory | Dedicated `SYS_Validation` exception table scanning for same-payee/same-amount windows, unmapped rows, and negative entries |
| **Dues & Special Assessment Modeling** | Rebuilding manual formulas per repair project, often exposing only one split method | Parallel square-footage and equal-share allocation engine (`ENG_Allocation`) linked to `DIM_Owners` |
| **AGM & Board Packet Preparation** | Spending hours reformatting raw tables and charts before every board meeting | Downstream `DASH_Management` view automatically surfacing KPIs, validation status, and Top-5 overruns once new rows are pasted |

---

## Who Uses This Workbook & Supported Scenarios

### Intended Users

- **Volunteer HOA Board Treasurers & Presidents:** Self-managed neighborhood volunteers who inherited the books without formal accounting software and need a clear, repeatable workflow to track dues, control vendor spending, and present transparent financials at board meetings and AGMs.
- **Self-Managed Condo & Townhome Associations (10–250+ Units):** Boards sharing roof, elevator, pool, landscaping, and master insurance costs that need an auditable **condo fee and special assessment calculator** aligned with unit square footage or ownership percentages.
- **Independent Property Managers & Boutique Portfolio Operators:** Managers overseeing 5–20 smaller residential associations (HOAs, POAs, Co-ops) who want standardized monthly reporting without enterprise per-unit subscription fees.
- **Real Estate Bookkeepers & Fractional CPAs:** Practitioners organizing uncategorized year-end HOA bank statements for annual financial reviews or HOA tax preparation (such as Form 1120-H prep).

### High-Stakes Community Scenarios

1. **Modeling an Emergency HOA Special Assessment (Roof, Road, or Structural Repair):** Paste a major repair quote into the cost allocation workflow to compare per-unit homeowner obligations under square-footage weighting vs. equal split—and evaluate how much your reserve fund can absorb before adjusting regular dues.
2. **Cleaning Up Messy HOA Books After Developer Turnover or Treasurer Resignation:** Use `DIM_CostMapping` keyword rules and `SYS_Validation` exception checks to turn 12 months of raw bank CSVs into a categorized income-and-expense summary and audit trail.
3. **Auditing Vendor Contracts & Explaining HOA Dues Increases:** Use `RPT_BudgetVariance` and the 12-month expenditure matrix to show homeowners exact dollar-for-dollar drivers behind utility, insurance, or landscaping increases—grounding board votes in verifiable numbers.

### Scope & Operating Boundaries

- **Software Requirement:** Built for **Microsoft 365 or Excel 2021+** (relies on dynamic-array functions such as `LET`, `FILTER`, `XLOOKUP`, `BYROW`, `MAKEARRAY`, `HSTACK`, and `VSTACK`). Older versions such as Office 2016 may display `#NAME?` errors.
- **Operating Envelope:** Designed for up to approximately **50,000 transaction rows per fiscal year** and **2,000 owner units**.
- **Out of Scope:** This workbook is a **decision-support and operational control layer**, not a statutory GAAP accounting system, tax filing platform, or automated ACH dues-collection ERP. Larger master-planned communities requiring live bank feeds, automated resident billing portals, or multi-user concurrent database access should use dedicated ERP software.

---

## Technical Details

<details>
<summary>For technical reviewers, Excel practitioners, and collaborators</summary>

### Browser Trial vs. Full Workbook Scope

The GitHub Pages browser trial implements a simplified client-side walkthrough to demonstrate how raw HOA transactions flow into categorized budgets, variance indicators, and unit allocations. It intentionally omits the full 11-worksheet Excel architecture, persistent master dictionaries, configurable multi-day duplicate-detection controls, and multi-period dynamic-array reporting layers documented below.

### Workbook Architecture

The Excel workbook follows a deliberately one-directional architecture:

```text
Configuration & Master Data
        │
        ├── SYS_Parameters
        ├── DIM_CostMapping
        └── DIM_Owners
                │
                ▼
Raw Input
        │
        ├── INP_Transactions
        └── INP_Budget
                │
                ▼
Calculation & Validation
        │
        ├── ENG_CostCleansing
        ├── ENG_Allocation
        └── SYS_Validation
                │
                ▼
Reporting
        │
        ├── RPT_MonthlySummary
        └── RPT_BudgetVariance
                │
                ▼
Management Output
        │
        └── DASH_Management
```

The implementation uses **11 worksheet components across five logical layers**, with configuration and master data separated from raw inputs, calculation engines, reports, and management presentation.

| Layer         | Sheet                | Primary Role                                                                        |
| ------------- | -------------------- | ----------------------------------------------------------------------------------- |
| Configuration | `SYS_Parameters`     | Central control of year, month, currency, thresholds, and default allocation method |
| Master Data   | `DIM_CostMapping`    | Cost-category hierarchy and keyword mapping rules                                   |
| Master Data   | `DIM_Owners`         | Unit, owner, square-footage, and allocation-weight data                             |
| Input         | `INP_Transactions`   | Bank, invoice, reimbursement, and maintenance-payment transactions                  |
| Input         | `INP_Budget`         | Approved monthly and annual budget                                                  |
| Calculation   | `ENG_CostCleansing`  | Standardization and automated transaction classification                            |
| Calculation   | `ENG_Allocation`     | Owner-level cost allocation                                                         |
| Validation    | `SYS_Validation`     | Duplicate, unmapped, negative, and anomaly checks                                   |
| Reporting     | `RPT_MonthlySummary` | Monthly and YTD cost analysis                                                       |
| Reporting     | `RPT_BudgetVariance` | Budget vs. actual variance and alert analysis                                       |
| Management    | `DASH_Management`    | Board-level KPI and exception view                                                  |

The intended dependency direction is:

```text
Input → Cleansing → Validation
              ├──→ Monthly Reporting
              └──→ Allocation
Budget ───────────→ Variance Reporting
Parameters ───────→ Calculation & Reporting Controls
Reporting ────────→ Management Dashboard
```

The model avoids using the management dashboard as an independent calculation layer. Dashboard metrics are downstream outputs of the reporting and allocation logic.

### Three Traps That Catch Even Experienced HOA Finance Practitioners

#### Trap 1 — Total Spending Looks Fine, but One Category Is Already Bleeding

**Decision:** The board reviews YTD HOA expenditure and decides that spending is generally under control.

**Faulty number:** Total spending alone hides category-level variance.

**Wrong conclusion:** If total expenditure is below the aggregate budget, no immediate intervention is required.

**Correct approach:** Compare actual spending against budget at the cost-category level and rank the resulting variance.

| View                | Result                                                                                    |
| ------------------- | ----------------------------------------------------------------------------------------- |
| Aggregate spend     | Appears acceptable                                                                        |
| Category variance   | One maintenance category materially exceeds plan                                          |
| Management response | Investigate the specific cost driver rather than judging the entire budget from one total |

The workbook's variance engine calculates both the absolute variance and percentage variance, then assigns an alert state based on the configured threshold. Positive variance represents spending above budget; negative variance represents remaining budget capacity.

<details>
<summary>Formula Reference — Budget Variance</summary>

```excel
variance = actual_ytd - budget_ytd

variance_pct =
IF(
    budget_ytd=0,
    IF(actual_ytd>0, 1, 0),
    variance / budget_ytd
)

burn_rate =
IF(
    budget_ytd=0,
    0,
    actual_ytd / budget_ytd
)
```

The alert logic uses the configured warning threshold:

```excel
IF(
    variance_pct > warning_threshold,
    "🔴 Severe Overrun",
    IF(
        variance_pct > 0,
        "🟡 Slight Overrun",
        "🟢 Within Budget"
    )
)
```

</details>

#### Trap 2 — A Shared Cost Is Treated as Automatically Equal

**Decision:** A common HOA expense is divided equally across all units.

**Faulty assumption:** Every unit carries the same economic allocation basis.

**Wrong conclusion:** Equal division is inherently neutral and transparent.

**Correct approach:** Maintain parallel allocation views so the applicable policy can be evaluated against the actual unit characteristics.

The engine supports square-footage allocation, equal allocation, and configurable weighting. This makes the allocation mechanism visible rather than burying it inside a manually maintained calculation.

| Approach       | Basis                        | Management Question                                       |
| -------------- | ---------------------------- | --------------------------------------------------------- |
| Square footage | Unit area / total area       | Does the governing allocation policy use property size?   |
| Equal          | 1 / number of units          | Is the expense intended to be shared equally?             |
| Weight         | Configured owner/unit factor | Are specific units subject to an adjusted weighting rule? |

<details>
<summary>Formula Reference — Allocation Logic</summary>

```excel
share_sqft = ROUND(pool * sqft_weight, 2)

share_equal = ROUND(pool * equal_weight, 2)

final_assessment =
IF(
    default_method="Equal",
    share_equal,
    share_sqft
)
```

The workbook also exposes both allocation calculations simultaneously, allowing the active method to be compared against the alternative rather than making the alternative invisible.

</details>

#### Trap 3 — A Clean-Looking Ledger Is Assumed to Be a Clean Ledger

**Decision:** The reporting schedule is accepted because the transaction totals reconcile visually.

**Faulty assumption:** If transactions are present, they are correctly classified and unique.

**Wrong conclusion:** No additional review is required.

**Correct approach:** Separate financial aggregation from data-quality validation.

The validation layer explicitly looks for:

- suspected duplicate payments;
- transactions that could not be mapped to a cost category;
- negative or reversal transactions;
- anomalous records requiring review.

This matters because a transaction can be financially present while still being analytically unreliable.

<details>
<summary>Formula Reference — Validation Logic</summary>

```excel
match_cnt =
COUNTIFS(
    payees, current_payee,
    amounts, current_amount,
    dates, ">=" & (current_date - duplicate_days),
    dates, "<=" & (current_date + duplicate_days)
)

is_duplicate = match_cnt > 1

is_unmapped = current_category = "Unmapped"

is_negative = current_amount < 0
```

The resulting diagnostic table filters the source population down to records requiring investigation rather than forcing reviewers to manually scan the entire transaction history.

</details>

### Example Scenario

Consider an illustrative HOA reviewing September 2026 expenditure with the active reporting month set to September.

The transaction layer contains recurring vendor payments, maintenance expenses, and other community operating costs. The model first standardizes transaction dates and references, then maps transaction descriptions against the maintained cost-category dictionary.

Suppose the resulting YTD reporting identifies a maintenance subcategory with an approved YTD budget of **$42,000** and actual expenditure of **$47,250**.

The resulting variance is:

```text
Actual YTD     $47,250
Budget YTD     $42,000
Variance        $5,250
Variance %      12.50%
```

With a warning threshold of **10%**, the category is classified as a severe overrun.

The useful conclusion is not simply that "$5,250 was overspent." The board can now ask the narrower operational question: **What caused this category to exceed plan, and is the excess temporary or structural?**

At the same time, suppose September's total eligible common-cost pool is **$18,000** and the association contains **60 units**.

Under an equal allocation:

```text
$18,000 / 60 = $300 per unit
```

If the governing allocation basis instead uses square footage, each unit receives an assessment according to its share of total registered area. The two approaches can therefore produce materially different owner-level obligations even though the underlying HOA cost pool remains unchanged.

The management implication is straightforward:

1. investigate the category generating the budget overrun;
2. determine whether the variance is a one-time event or a recurring cost trend;
3. verify the applicable allocation basis before communicating owner-level charges;
4. review any duplicate, unmapped, or reversal transactions before treating the reported figures as final.

### Formula Reference

The workbook relies on Excel 365 dynamic-array functions to keep calculation areas synchronized with growing transaction and owner datasets. The formulas are intentionally separated by responsibility: source synchronization, classification, allocation, validation, aggregation, and variance analysis.

<details>
<summary>ENG_CostCleansing — Transaction Synchronization</summary>

**Purpose:** Pull non-empty transaction records from `INP_Transactions`, standardize the date dimensions, and generate a system-level transaction ID.

```excel
=LET(
    raw_date, FILTER(INP_Transactions!A4:A10000, INP_Transactions!A4:A10000<>""),
    raw_ref, FILTER(INP_Transactions!B4:B10000, INP_Transactions!A4:A10000<>""),
    raw_payee, FILTER(INP_Transactions!C4:C10000, INP_Transactions!A4:A10000<>""),
    raw_desc, FILTER(INP_Transactions!D4:D10000, INP_Transactions!A4:A10000<>""),
    raw_amt, FILTER(INP_Transactions!E4:E10000, INP_Transactions!A4:A10000<>""),
    n, ROWS(raw_date),
    seq, "TRX-" & TEXT(SEQUENCE(n), "0000"),
    yr, YEAR(raw_date),
    mo, MONTH(raw_date),
    HSTACK(seq, raw_date, yr, mo, raw_ref, raw_payee, raw_desc, raw_amt)
)
```

**Key logic:**

- `FILTER` removes unused transaction rows.
- `SEQUENCE` generates a contiguous audit ID.
- `YEAR` and `MONTH` create reporting dimensions.
- `HSTACK` assembles the standardized calculation array.

The calculation begins at `A4` and spills through the populated transaction population.

</details>

<details>
<summary>ENG_CostCleansing — Automated Cost Classification</summary>

**Purpose:** Match transaction descriptions against the maintained keyword dictionary and return both the primary and secondary cost category.

```excel
=LET(
    desc_list, INDEX(A4#, , 7),
    kw_range, FILTER(DIM_CostMapping!$B$4:$B$500, DIM_CostMapping!$B$4:$B$500<>""),
    cat_range, FILTER(DIM_CostMapping!$C$4:$C$500, DIM_CostMapping!$B$4:$B$500<>""),
    subcat_range, FILTER(DIM_CostMapping!$D$4:$D$500, DIM_CostMapping!$B$4:$B$500<>""),
    BYROW(desc_list, LAMBDA(d,
        LET(
            match_pos,
            XLOOKUP(
                TRUE,
                ISNUMBER(SEARCH(kw_range, d)),
                SEQUENCE(ROWS(kw_range)),
                0
            ),
            IF(
                match_pos=0,
                HSTACK("待分类(Unmapped)", "待指定明细"),
                HSTACK(
                    INDEX(cat_range, match_pos),
                    INDEX(subcat_range, match_pos)
                )
            )
        )
    ))
)
```

The important design decision is that an unsuccessful match does **not** disappear from the calculation. It becomes an explicit `Unmapped` state and can subsequently be surfaced by the validation layer.

</details>

<details>
<summary>ENG_CostCleansing — Allocation Method & Classification Status</summary>

**Purpose:** Bind the matched transaction to its applicable allocation method while explicitly distinguishing successfully classified transactions from those requiring manual review.

```excel
=LET(
    desc_list, INDEX(A4#, , 7),
    cat_matched, INDEX(I4#, , 1),
    kw_range, FILTER(DIM_CostMapping!$B$4:$B$500, DIM_CostMapping!$B$4:$B$500<>""),
    alloc_range, FILTER(DIM_CostMapping!$E$4:$E$500, DIM_CostMapping!$B$4:$B$500<>""),
    default_alloc, SYS_Parameters!$C$9,
    BYROW(desc_list, LAMBDA(d,
        LET(
            match_pos,
            XLOOKUP(
                TRUE,
                ISNUMBER(SEARCH(kw_range, d)),
                SEQUENCE(ROWS(kw_range)),
                0
            ),
            method,
            IF(match_pos=0, default_alloc, INDEX(alloc_range, match_pos)),
            status,
            IF(
                INDEX(
                    cat_matched,
                    ROW(d)-ROW(INDEX(desc_list,1))+1
                )="待分类(Unmapped)",
                "⚠️ 待人工确认",
                "✅ 已匹配"
            ),
            HSTACK(method, status)
        )
    ))
)
```

This creates the routing signal consumed by the allocation engine and the exception state consumed by validation.

</details>

<details>
<summary>ENG_Allocation — Common-Cost Pool</summary>

**Purpose:** Extract the active reporting period from the cleaned transaction population and calculate the total amount available for allocation.

```excel
=LET(
    act_yr, SYS_Parameters!$C$5,
    act_mo, SYS_Parameters!$C$6,
    cln_yrs, INDEX(ENG_CostCleansing!A4#, , 3),
    cln_mos, INDEX(ENG_CostCleansing!A4#, , 4),
    cln_amts, INDEX(ENG_CostCleansing!A4#, , 8),
    SUM(
        FILTER(
            cln_amts,
            (cln_yrs=act_yr)*(cln_mos=act_mo),
            0
        )
    )
)
```

The reporting period is therefore controlled centrally rather than embedded in the allocation formula.

</details>

<details>
<summary>ENG_Allocation — Unit-Level Allocation</summary>

**Purpose:** Calculate square-footage and equal-share assessments in parallel, then select the active allocation method.

```excel
=LET(
    pool, $C$4,
    u_id, FILTER(DIM_Owners!A4:A500, DIM_Owners!A4:A500<>""),
    u_name, FILTER(DIM_Owners!B4:B500, DIM_Owners!A4:A500<>""),
    u_sqft, FILTER(DIM_Owners!D4:D500, DIM_Owners!A4:A500<>""),
    w_sqft, FILTER(DIM_Owners!F4:F500, DIM_Owners!A4:A500<>""),
    w_eq, FILTER(DIM_Owners!G4:G500, DIM_Owners!A4:A500<>""),
    def_method, SYS_Parameters!$C$9,

    share_sqft, ROUND(pool*w_sqft,2),
    share_eq, ROUND(pool*w_eq,2),

    final_val,
    IF(def_method="Equal",share_eq,share_sqft),

    HSTACK(
        u_id,
        u_name,
        u_sqft,
        w_sqft,
        w_eq,
        share_sqft,
        share_eq,
        def_method,
        final_val
    )
)
```

Both major allocation scenarios remain visible. This is important for governance because the final assessment is not the only relevant number; the underlying allocation basis must also remain auditable.

</details>

<details>
<summary>SYS_Validation — Exception Detection</summary>

**Purpose:** Detect duplicate-looking transactions, unmapped classifications, and negative/reversal transactions.

```excel
match_cnt =
COUNTIFS(
    payees, cur_p,
    amts, cur_a,
    dates, ">=" & (cur_d-dup_days),
    dates, "<=" & (cur_d+dup_days)
)

is_dup = match_cnt > 1
is_unmap = cur_c = "待分类(Unmapped)"
is_neg = cur_a < 0
```

The configured duplicate window comes from `SYS_Parameters!$C$8`, so the control period can be changed without rewriting the validation formula.

</details>

<details>
<summary>RPT_MonthlySummary — Twelve-Month Cost Matrix</summary>

**Purpose:** Generate a category-by-month expenditure matrix for the active fiscal year.

```excel
=LET(
    cats, DIM_CostMapping!G4#,
    act_yr, SYS_Parameters!$C$5,
    cln_yr, INDEX(ENG_CostCleansing!A4#, , 3),
    cln_mo, INDEX(ENG_CostCleansing!A4#, , 4),
    cln_cat, INDEX(ENG_CostCleansing!A4#, , 9),
    cln_amt, INDEX(ENG_CostCleansing!A4#, , 8),

    month_matrix,
    MAKEARRAY(
        ROWS(cats),
        12,
        LAMBDA(r,c,
            LET(
                cur_cat, INDEX(cats,r),
                SUM(
                    FILTER(
                        cln_amt,
                        (cln_yr=act_yr)*
                        (cln_mo=c)*
                        (cln_cat=cur_cat),
                        0
                    )
                )
            )
        )
    ),

    HSTACK(cats,month_matrix)
)
```

The matrix replaces repetitive month-by-month calculation blocks with one dynamic calculation structure.

</details>

<details>
<summary>RPT_MonthlySummary — YTD, MTD and Cost Mix</summary>

```excel
=LET(
    data_matrix,
    CHOOSECOLS(
        A4#,
        2,3,4,5,6,7,8,9,10,11,12,13
    ),
    act_mo, SYS_Parameters!$C$6,

    ytd_col,
    BYROW(data_matrix,LAMBDA(row,SUM(row))),

    mtd_col,
    INDEX(data_matrix,,act_mo),

    total_ytd,
    SUM(ytd_col),

    pct_col,
    IF(total_ytd=0,0,ytd_col/total_ytd),

    HSTACK(ytd_col,mtd_col,pct_col)
)
```

This gives management three different views of the same cost category:

- total annual consumption to date;
- current-month expenditure;
- contribution to total YTD spending.

</details>

<details>
<summary>RPT_BudgetVariance — Budget vs. Actual</summary>

The core calculations are:

```excel
variance = actual_ytd - budget_ytd

variance_pct =
IF(
    budget_ytd=0,
    IF(actual_ytd>0,1,0),
    variance/budget_ytd
)

burn_rate =
IF(
    budget_ytd=0,
    0,
    actual_ytd/budget_ytd
)
```

Alert classification:

```excel
IF(
    var_pct>warn_th,
    "🔴 严重超支",
    IF(
        var_pct>0,
        "🟡 略微超支",
        "🟢 预算结余"
    )
)
```

The complete variance calculation is sorted by absolute overrun so the largest problem categories appear first.

</details>

<details>
<summary>DASH_Management — Management Output</summary>

The dashboard consumes downstream reporting outputs rather than independently recreating the financial model.

A representative Top-5 overrun extraction is:

```excel
=LET(
    var_data,RPT_BudgetVariance!A4#,
    headers,
    HSTACK(
        "成本科目",
        "累计预算",
        "实际发生",
        "超支差额",
        "偏差率"
    ),
    top_rows,
    CHOOSEROWS(
        CHOOSECOLS(
            var_data,
            2,3,4,5,6
        ),
        SEQUENCE(5)
    ),
    VSTACK(headers,top_rows)
)
```

The management layer therefore answers the operational question **"Where should the board look first?"** rather than creating another independent source of financial numbers.

</details>

### Validation Rules

Validation is designed as a separate control layer rather than embedding all error handling inside reporting formulas.

| Field / Area          | Rule                                                                                            | Error Behavior                                                                    |
| --------------------- | ----------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| Transaction date      | Must contain a valid date value                                                                 | Invalid or unusable records should be corrected before relying on period analysis |
| Transaction reference | Should identify the source payment or bank record                                               | Missing references weaken audit traceability                                      |
| Payee                 | Should contain the supplier / payment counterparty                                              | Missing payee information reduces duplicate-payment detection quality             |
| Transaction amount    | Positive values represent expenditure; negative values represent refunds, reversals, or credits | Negative transactions are explicitly flagged for review                           |
| Cost classification   | Every transaction should resolve to a configured category                                       | Unmatched records become `待分类(Unmapped)` and require manual confirmation          |
| Mapping keyword       | Must correspond to a meaningful transaction-description pattern                                 | Poor keywords can create false matches or leave valid transactions unmapped       |
| Allocation method     | Must correspond to a supported configured method                                                | Missing method falls back to the system default where defined                     |
| Owner / Unit ID       | Should be unique within the owner master                                                        | Duplicate unit identifiers can distort allocation results                         |
| Square footage        | Required for square-footage allocation                                                          | Missing or invalid area data compromises the area-based allocation                |
| Allocation weights    | Should form the intended allocation basis                                                       | Weight inconsistencies should be reviewed before owner-level billing              |
| Duplicate detection   | Same payee + same amount within the configured date window is treated as suspicious             | Flagged as potential duplicate; not automatically treated as fraud                |
| Budget value          | Must be available for meaningful variance analysis                                              | Zero-budget categories require special interpretation                             |
| Variance threshold    | Controlled centrally through `PAR_Variance_Threshold`                                           | Changes alert sensitivity without modifying formulas                              |
| Spill ranges          | Calculation cells must remain unobstructed                                                      | Manual entries inside spill paths can trigger `#SPILL!`                           |
| Calculation mode      | Workbook should use automatic calculation                                                       | Manual mode can prevent parameter changes from immediately propagating            |
| Formula cells         | Calculation areas are protected from manual entry                                               | Manual edits can break downstream calculations                                    |

The model's validation layer is explicitly intended to identify records for investigation; a duplicate flag, for example, indicates a **potential duplicate**, not proof that a payment is erroneous.

### Cross-Model Integrity Check

The architecture was designed with explicit input-to-output traceability.

| Control                    | Source               | Consumer                                 | Status      |
| -------------------------- | -------------------- | ---------------------------------------- | ----------- |
| Active year                | `SYS_Parameters!C5`  | Cleansing, allocation, monthly reporting | Closed loop |
| Active month               | `SYS_Parameters!C6`  | Allocation, variance analysis, dashboard | Closed loop |
| Variance threshold         | `SYS_Parameters!C7`  | Budget variance alerts                   | Closed loop |
| Duplicate window           | `SYS_Parameters!C8`  | Validation engine                        | Closed loop |
| Default allocation         | `SYS_Parameters!C9`  | Cleansing and allocation                 | Closed loop |
| Cost mapping dictionary    | `DIM_CostMapping`    | Cleansing engine                         | Closed loop |
| Owner master               | `DIM_Owners`         | Allocation engine                        | Closed loop |
| Transaction input          | `INP_Transactions`   | Cleansing engine                         | Closed loop |
| Budget input               | `INP_Budget`         | Budget variance engine                   | Closed loop |
| Cleaned transaction output | `ENG_CostCleansing`  | Allocation, validation, reporting        | Closed loop |
| Allocation output          | `ENG_Allocation`     | Dashboard / owner assessment             | Closed loop |
| Validation output          | `SYS_Validation`     | Health indicator / audit detail          | Closed loop |
| Monthly reporting output   | `RPT_MonthlySummary` | Management analysis                      | Closed loop |
| Variance output            | `RPT_BudgetVariance` | Dashboard / Top-5 overrun analysis       | Closed loop |

### Operational SOP

The intended monthly operating cycle is deliberately short:

```text
Update Parameters
       ↓
Paste Transactions
       ↓
Run Validation
       ↓
Maintain Mapping Rules
       ↓
Review Dashboard & Allocation Output
```

1. **Update the reporting period.** Change the active month in `SYS_Parameters`.
2. **Append the latest transactions.** Add the latest bank or payment records to `INP_Transactions`. Expenditure remains positive; refunds or reversals remain negative.
3. **Review validation.** Check the system health indicator and investigate the exception table before treating reporting output as final.
4. **Maintain classification rules.** If recurring transactions appear as `Unmapped`, add the appropriate keyword and category mapping to `DIM_CostMapping`.
5. **Issue management output.** Review `DASH_Management` and `RPT_BudgetVariance`, and use `ENG_Allocation` for owner-level assessment or statement preparation where required.

### Troubleshooting

- **`#SPILL!` appears in a calculation area:** Clear any manually entered values, spaces, or text obstructing the dynamic-array spill range.
- **Changing the reporting month does not update the dashboard:** Verify Excel's calculation mode is set to **Automatic**, or force recalculation with `F9`.
- **A transaction remains unmapped:** Review the transaction description against `DIM_CostMapping` and add a specific keyword rule rather than manually overriding calculated cells.
- **A transaction is flagged as a duplicate:** Treat the flag as an investigation prompt—confirm the reference number, date, payee, amount, and source invoice before concluding a double payment occurred.
- **Owner assessments appear inconsistent:** Verify `DIM_Owners` unit IDs, square footage, weights, and the active allocation method in `SYS_Parameters`.

### Technical Boundary

This workbook is a **decision-support and operational control layer**, not a statutory accounting system. It does not eliminate the need for appropriate accounting review, source-document retention, adherence to HOA governing documents (CC&Rs/bylaws), or professional judgment regarding legally applicable assessment methods.

</details>

---

## Questions, Feedback & Ongoing Product Updates

This repository supports **HOA Budget & Accounting Spreadsheet**. The workbook is maintained and improved through practical use and community feedback. Use the links below to keep reproducible defects separate from general usage questions and product ideas.

- **Questions & workflow fit:** [Ask a question in Theseus Workshop Q&A](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/questions)
- **Ideas & improvements:** [Suggest an improvement or discuss a use case](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/ideas)
- **Report a bug or issue:** [Open a HOA Budget & Accounting Spreadsheet bug report](https://github.com/HyVoid/hoa-budget-accounting-spreadsheet/issues/new?template=bug-report.yml) *(include the affected workflow, Excel version, and steps to reproduce)*
- **Product updates & changelog:** [Follow Product Updates](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/product-updates)

*Privacy reminder: Share anonymized or synthetic sample data only. Do not publish property-owner names, unit-owner contact details, vendor contracts, unredacted bank statements, accounting exports, invoices, payment records, credentials, or confidential HOA documents in public GitHub Issues or Discussions. For the browser-based trial experience, do not upload production HOA data unless you have independently reviewed its current data-handling behavior and confirmed it is appropriate for your use; this README does not claim that browser data is processed only on your device or is never transmitted or retained.*

---

## About Theseus Workshop

**Practical industry frameworks, simplified into everyday Excel tools.**

Theseus Workshop turns established business and operational logic into practical, lightweight decision tools. Our focus is to make useful analysis accessible through familiar spreadsheets, with clear workflows and without unnecessary software complexity.

- **Get this tool:** [Theseus Workshop Product Page](https://theseusworkshop.com/l/stwjpi?utm_source=github&utm_medium=GitHub%20README)
- **Browse all toolkits:** [Theseus Workshop](https://theseusworkshop.com?utm_source=github&utm_medium=GitHub%20README)

### Companion Tools

- **[rental-property-management-excel-template](https://github.com/HyVoid/rental-property-management-excel-template)** — Track live occupancy status, undetected vacancy revenue loss, and unit turnover actions across residential rental portfolios.
- **[homeowner-management-excel-template](https://github.com/HyVoid/homeowner-management-excel-template)** — Calculate the true total cost of homeownership by integrating mortgage, utilities, maintenance, and capital improvements.
- **[commercial-hvac-plumbing-bid-estimator](https://github.com/HyVoid/commercial-hvac-plumbing-bid-estimator)** — Estimate and audit commercial mechanical and plumbing bids when evaluating major property or building repair proposals.
- **[Schedule-Driven-Construction-Cash-Curve-Workbook](https://github.com/HyVoid/Schedule-Driven-Construction-Cash-Curve-Workbook)** — Convert repair or renovation schedules into time-phased cash flow S-curves and planned progress trackers for reserve-funded capital projects.

---

## License

The documentation, browser trial source files, and repository assets in this GitHub repository are released under the **Apache License 2.0**. See the repository [`LICENSE`](LICENSE) file for the complete license text.

The downloadable commercial Excel workbook (`.xlsx`) distributed through Theseus Workshop is governed by the license and purchase terms stated on its [product page](https://theseusworkshop.com/l/stwjpi?utm_source=github&utm_medium=GitHub%20README).

---

## Stay Connected with Theseus Workshop

This workbook is part of a wider collection of practical tools for recurring business decisions. **Theseus Workshop** turns established business and industry logic into straightforward Excel tools that everyday operators can use—without unnecessary software complexity.

If you would like to hear about new tools, practical workflow ideas, and updates from our work, you are welcome to follow along *(completely optional)*:

1. **Browse all toolkits:** [Theseus Workshop](https://theseusworkshop.com)
2. **Read the Journal:** [learn the magic here](https://blog.theseusworkshop.com/)
3. **subscribe to our latest updates:** [let's see what's cool next](https://theseusworkshop.com/subscribe)

Thank you again for being part of **Theseus Workshop**. We hope this workbook makes your HOA financial planning clearer, smoother, and more rewarding.
