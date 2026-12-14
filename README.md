# Banking & Loans Power BI Dashboard

An interactive Power BI analytics report analyzing a banking and loan portfolio across borrower profiles, loan grades, employment length, loan purposes, and geographic regions/states.

## Repository Contents

- `banking_and_loans_powerbi.pbix` — Power BI Desktop report file containing the data model, DAX measures, and 6 interactive report pages.

## Report Pages

1. **Loan Portfolio Overview**
   - Executive KPI cards: **Total Loans**, **Total Loan Amount**, **Outstanding Principal**, and **Average Interest Rate** (weighted average).
   - **Loan Status Distribution** donut chart and **Loan Distribution by Grade** column chart.

2. **Loan Distribution Analysis**
   - Breakdown of loan counts by **Purpose**, **State**, **Grade**, **Employment Length**, and **Home Ownership**.
   - Interactive **Filter by Grade** slicer.

3. **Employment Length Analysis**
   - Compares **Average Loan Amount**, **Average Interest Rate**, **Loans Count**, **Borrower Count**, and **Loan Status Distribution** across employment lengths.
   - Includes a **Risk Threshold** parameter slicer.

4. **State-wise Loan Portfolio Analysis**
   - Geographical distribution, loan performance, and credit risk analysis across states and regions.
   - KPI summary cards (**Total Loan Amount**, **Loan Count**, **Default Rate**, **Outstanding Principal**), **Total Loan Amount by State**, **Default Rate By State**, **Total Loan Amount By Region**, **Select Region** slicer, and page navigation buttons.

5. **Loan Grade Analysis**
   - Hierarchical drill-down by **Grade** and **Sub-grade** (`Grade Hierarchy`) showing **Loan Amount by Grade**, **Loan Count by Grade**, a **Select Loan Grade** slicer, and a **Loan Summary by Grade & Sub-grade** matrix.

6. **State-wise Loan Details**
   - Detailed tabular view (**STATE-WISE LOAN DETAILS**) paired with portfolio KPIs, **Risk Threshold** filtering, and navigation controls.

## Data Model & Key Measures

### Tables
- **Fact Table:** `Loans` (`id`, `loan_amnt`, `int_rate`, `loan_status`, `term`, `purpose`, `emp_length`, `Grade`, `sub_grade`)
- **Dimension Tables:**
  - `DimBorrower` (`BorrowerProfileKey`, `Employment Length`, `Home Ownership`)
  - `DimPurpose` (`purpose`)
  - `DimState` (`addr_state`, `Region`)
  - `DimDate`
  - `Loan Grades` (`Grade`, `sub_grade`, `Grade Hierarchy`)
- **Parameter Table:** `Risk Threshold`

### Key Measures
- **Loan Count**
- **Total Loan Amount**
- **Outstanding Principal**
- **Weighted Average Interest Rate**
- **Default Rate**
- **Default Rate % difference from 2018**

## How to Open

1. Download or clone this repository:
   ```bash
   git clone https://github.com/velurikrishnasaikarthik/Banking_and_loans.git
   ```
2. Open `banking_and_loans_powerbi.pbix` in [Microsoft Power BI Desktop](https://powerbi.microsoft.com/desktop/).
3. Use the slicers (Grade, Region, Risk Threshold) and navigation buttons to explore the portfolio interactively.
