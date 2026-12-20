# TCS Integrated Three-Statement Financial Model

An Excel model that links TCS's income statement, balance sheet and cash flow, with FY22 to FY26 actuals and a three-year forecast (FY27E to FY29E) under Base, Bull and Bear scenarios.

File: `TCS_Three_Statement_Model.xlsx` (about 660 formulas; amounts in Rs crore, consolidated Ind AS)

For TCS financial statement analysis (ratios, trends, charts in Python), see the separate repo [Financial-Statement-Analysis-TCS-](https://github.com/Rishi1106-Data/Financial-Statement-Analysis-TCS-).

## Sheets

| Sheet | What it does |
|---|---|
| Assumptions | Scenario switch (1 Base, 2 Bull, 3 Bear) and every forecast driver in its own labelled cell |
| Model | Income statement, balance sheet, cash flow and equity roll-forward, all linked |
| Ratios | Margins, ROE, receivable and payable days, net cash after leases, interest cover, free cash flow, payout |
| Checks | Balance check, statement tie-outs to the reported figures, cash tie-out, non-negative forecast cash |
| Hist_Data | The as-filed figures, typed in once, with a source note on each line |

## Data source

FY22 to FY26 figures come from TCS's consolidated Ind AS statements on tcs.com (Investor Relations, Financial Statements, Q4 of each year). Each year was cross-checked against the next year's comparative column, and the Checks sheet re-tests that every statement adds up. All checks pass in all three scenarios.

## How the forecast works

- Revenue grows at the scenario rate. Employee cost, other expenses, D&A, capex and similar lines are a percentage of revenue.
- Receivables use receivable days; payables use payable days.
- Cash is the result of the cash flow statement, not a plug. The balance sheet balances because every line is linked, and the Checks sheet proves it.
- Other equity rolls forward as opening + profit - dividends - buyback.

## Limits you should know

- The forecast drivers are illustrative assumptions set near FY26 ratios. They are not guidance or a prediction.
- TCS reports no borrowings, so this is not a debt schedule. Lease liabilities are the only debt-like item.
- FY26 non-current lease liabilities print as 453 in the source read, but the filing's own subtotal and note 9 imply 9,453. The model uses 9,453 (see the cell comment on Hist_Data). Please check this one against the PDF.
- FY24 (958) and FY26 (4,526) include exceptional items. They are shown separately and set to zero in the forecast.
- Profit attributable to non-controlling interests stays in equity, and treasury investments are held flat in the forecast.
