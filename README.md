# Analyze Sales and Margins

SWYNEX Data Analyst Internship, Task 2. The data is synthetic (simulated retail case).

## Tools
Microsoft Excel (Table, PivotTable, formulas)

## Input
retail-sales-clean.csv: 483 clean rows from Task 1 (duplicates, invalid dates and missing prices already removed).

## Steps
1. Loaded the clean data into the data sheet.
2. Added helper columns: month, net_sales, cost, gross_profit. Returned orders (returned = 1) are excluded: they count as 0.
3. Built a PivotTable by month and category (net_sales, gross_profit, transaction count, returns).
4. Calculated margin_pct = gross_profit / net_sales and return_rate = returns / transactions.
5. Copied the results as values into the Template sheet and added a total row.
6. Wrote three numerical findings in the findings sheet.

## Results
Net sales: 699,180. Gross profit: 244,662.88. Gross margin: 34.99%. Return rate: 8.07% (39 of 483 transactions).

## Assumptions
- Net sales and cost exclude returned orders.
- Return rate is based on transaction counts, not value.
- The region column in the Template sheet is "All" (results are not split by region).

## Limitations
- Only five months (2026-01 to 2026-05) of synthetic data.
- Rows removed in Task 1 (17 quarantined) are not included.

## Files
- analysis.xlsx: Template, pivot, data and findings sheets
- retail-sales-clean.csv: input (from Task 1)
- retail-sales-raw.csv: original practice file
- validation-results.csv: 3 test cases
- T01-T03 .png: test evidence