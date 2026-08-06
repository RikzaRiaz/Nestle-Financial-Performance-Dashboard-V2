# 📊 Nestle Pakistan - Financial Deep Dive Dashboard V2 (FY2020–2024)

**Phase 2** of the Nestle Pakistan financial analysis project. This builds on [Phase 1 (V1)](https://github.com/RikzaRiaz/Nestle-Pakistan-Financial-Dashboard-V1) by incorporating detailed Balance Sheet, Income Statement, and Cash Flow Statement data extracted directly from annual reports; enabling deeper working capital, cash flow, and cost structure analysis.

## 🎯 Project Overview

While V1 used the annual report's six-year financial summary, V2 goes further; full Balance Sheet, Statement of Profit or Loss, and Cash Flow Statement line items were manually extracted from Nestle Pakistan's annual reports (FY2020–2024) and structured into a clean, tidy dataset before being modeled in Power BI.

**Data source:** Nestle Pakistan Annual Reports (2020–2024) - Balance Sheet, Income Statement, Cash Flow Statement
**Tool used:** Power BI Desktop (Power Query, DAX, Data Modeling)

## 📁 Dashboard Pages

### 1. Working Capital Analysis
Debtor Days, Creditor Days, Trade Debts vs Payables - reveals Nestle's strong working capital position, collecting cash in ~4 days while taking ~150 days to pay suppliers.

![Working Capital](Working_Capital.png)

### 2. Cash Flow Analysis
Operating, Investing, and Financing cash flow trends - confirms strong and improving operational cash generation with no going-concern issues.

![Cash Flow](Cash_Flow.png)

### 3. Expense Breakdown Analysis
Distribution cost, admin expense, and finance cost trends as a % of sales - highlights rising expense intensity even as finance costs decline due to deleveraging.

![Expense Breakdown](Expense_Breakdown.png)

### 4. Balance Sheet Structure
Current vs non-current assets and liabilities composition - shows a liabilities-funded balance sheet balanced by strong cash generation.

![Balance Sheet](Balance_Sheet.png)

### 5. Profit vs Cash Flow Reconciliation
Comparing Net Profit to Net Operating Cash Flow - shows improving earnings quality, with cash generation overtaking accounting profit in FY2023–2024.

![Profit vs CF](Profit_vs_CF.png)

## 🔑 Key Insights

- Nestle collects cash from customers in ~4 days but takes ~150 days to pay suppliers; a significant working capital advantage funded by supplier credit
- Net Operating Cash Flow grew from PKR 12.8M (FY2021) to PKR 31.6M (FY2024), overtaking Net Profit in FY2023–2024; a sign of strong earnings quality
- Distribution cost as a % of sales rose from 12% to 17%, while finance cost declined slightly despite rising financing outflows; consistent with the company's deleveraging strategy
- Total Equity remains small relative to Total Assets, with the balance sheet primarily funded by current liabilities

## 🛠️ Tools & Techniques Used

- **Power BI Desktop** - data modeling, DAX measures, interactive visuals
- **Power Query** - data cleaning and transformation
- **DAX** - custom measures including Debtor/Creditor Days, expense ratios, and multi-table calculations
- **Data Modeling** - relationships across Balance Sheet, Income Statement, and Cash Flow tables via a shared Year dimension table

## 📂 Repository Contents

| File | Description |
|------|-------------|
| `Nestle Pakistan Dashboard V2.pbix` | Full interactive Power BI file |
| `Nestle_Pakistan_Dashboard_V2.pdf` | Static PDF export of all dashboard pages |
| `Working_Capital.png`, `Cash_Flow.png`, `Expense_Breakdown.png`, `Balance_Sheet.png`, `Profit_vs_CashFlow.png` | Page-by-page screenshots |
| `data/Nestle 5yr FS.xlsx` | Source data (Balance Sheet, Income Statement, Cash Flow sheets) extracted and structured from annual reports |

## 👤 About Me

Built by [Rikza Riaz](https://www.linkedin.com/in/rikza-riaz-3236a3374/) as a self-directed project to practice financial statement analysis and Power BI dashboard development.
