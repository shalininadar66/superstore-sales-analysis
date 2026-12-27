# Superstore Sales Analysis
 
A 4-week data analysis internship project: cleaning a retail sales dataset, analysing it with formulas and pivot tables, visualising it on a dashboard and turning the results into business recommendations.
 
**Author:** Nadar Shalini Harikrishnan, B.Sc. Data Science, SIES College, Mumbai
 
**Links:** [Google Sheet](https://github.com/shalininadar66/superstore-sales-analysis/blob/main/Superstore_Cleaned.csv) | [Dashboard](https://github.com/shalininadar66/superstore-sales-analysis/blob/main/Dashboard/Superstore_Dashboard.png)
 
## Project overview
 
| Week | Task | Output |
|---|---|---|
| 1 | Find and clean the data | Cleaned dataset and 5 questions |
| 2 | Analyse with formulas | Formulas and 2 pivot tables |
| 3 | Visualise the data | 5 charts and a dashboard |
| 4 | Write the insights report | Findings, recommendations and limitations |
 
## Dataset
 
The Superstore sales dataset (cleaned version: `Superstore_Cleaned.csv`).
 
- 9,994 order lines and 21 columns
- 5,009 orders from 793 customers in the United States
- Order dates from 2014 to 2017
- Main fields: Order Date, Ship Mode, Segment, Region, Category, Sub-Category, Sales, Quantity, Discount, Profit
 
## Questions asked
 
1. Which region has the highest sales?
2. Which category makes the most profit?
3. Which sub-categories are making a loss?
4. Which customer segment brings in the most sales?
5. How do discounts affect profit?
 
## Tools and methods
 
- **Google Sheets / Excel** for the analysis
- **Formulas:** SUM, AVERAGE, MAX, MIN, COUNTIF, SUMIF, SUMIFS, INDEX, MATCH, VLOOKUP, IF
- **Pivot tables:** sales and profit by region, and by category
- **Charts:** bar charts and a line chart
 
## Key numbers
 
| Measure | Value |
|---|---|
| Total sales | $2,297,201 |
| Total profit | $286,325 |
| Profit margin | 12.5% |
| Loss-making order lines | 1,871 |
 
## Dashboard charts
 
1. Sales by Region
2. Sales by Customer Segment
3. Profit by Sub-Category
4. Profit by Discount Level
5. Monthly Sales Trend
 
## Key findings
 
1. **West is the strongest region** with $725,458 in sales. South is the lowest with $391,722.
2. **Consumers are the largest segment**, with 50.6% of sales.
3. **Three sub-categories lose money:** Tables (-$17,726), Bookcases (-$3,473) and Supplies (-$1,189).
4. **High discounts go with losses:** 96.8% of order lines discounted above 20% lost money.
5. **Sales are concentrated late in the year:** September, November and December make up 42.9%.
6. **Furniture earns little:** $742,000 in sales but only $18,451 in profit (about 2.5% margin).
 
## Recommendations
 
1. Limit discounts to 20%, after testing the effect on sales and profit.
2. Review costs, discounts and pricing for Tables and Bookcases.
3. Plan stock and staff ahead of the late-year sales peak.
 
## Limitations
 
- The data covers 2014 to 2017 and only the United States.
- Product cost, shipping cost, stock and marketing data are not available.
- The link between discounts and losses is a pattern, not proof of cause.
- No statistical tests or forecasting were done.
 
## Repository files
 
| File | Description |
|---|---|
| `Superstore_Cleaned.csv` | Cleaned dataset |
| `Superstore_Week2.xlsx` | Data, formulas and pivot tables |
| `Superstore_Week3.xlsx` | Week 2 work plus chart data and dashboard |
| `Week2_Report_Shalini.docx` | Formulas and pivot tables report |
| `Week3_Report_Shalini.docx` | Visualisation report |
| `Week4_Report_Shalini.docx` | Insights report |
 
## How to use
 
1. Download `Superstore_Week3.xlsx`.
2. Open it in Excel, or upload it to Google Drive and open it with Google Sheets.
3. Start with the **Dashboard** tab, then see **Formulas**, **Pivot_Region** and **Pivot_Category**.
 
