# Credit Risk & Loan Default Analysis

An interactive Power BI dashboard analyzing loan disbursal volume, repayment risk, collateral coverage, and default trends across loan categories (`Car`, `Consumer-Durable`, `Personal`, and `Two-Wheeler`) using the Frontier theme.

## Key Highlights & Insights
- **Portfolio Concentration:** Total loan disbursal stands at **19bn** across **50K** loans, led by **Car** (**13.8bn**), **Personal** (**3.1bn**), and **Two-Wheeler** (**2.0bn**).
- **Repayment & Default Risk:** Tracks a **93%** overall default rate (as defined in the dataset) and **490K** missed repayments alongside cheque bounces across segments.
- **Collateral Coverage Gap:** Loan amounts are notably higher than collateral values across segments (e.g., **13.8bn** loan vs. **2.1bn** collateral in Car loans), indicating a limited recovery buffer.

## Dashboard Preview
![Credit Risk & Loan Default Analysis Dashboard](dashboard_preview.png)

## Repository Files
- `BFSI.pbix` — Interactive Power BI Desktop report file
- `dashboard_preview.png` — Dashboard overview screenshot

## Tools & Scope
- **Tool:** Microsoft Power BI
- **Current Scope (v1.0):** Built using `main_loan.csv` as the core table to establish clean KPIs, trends, and executive takeaways.
- **Future Enhancements:** Integrate supporting dataset tables via SQL / Power BI data modeling to expand multi-table borrower and repayment analysis.
