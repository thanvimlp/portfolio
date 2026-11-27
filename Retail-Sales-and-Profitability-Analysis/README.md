# Retail Sales and Profitability Analysis

An interactive Power BI report that examines where a retailer earns profit, which sections meet their sales targets, and how promotions and refunds affect profitability.

## Business question

Where should the retailer focus its pricing, promotion, and merchandise decisions to grow profitable sales? The report compares performance across store sections, products, promotions, and customer types.

## Data and approach

The analysis uses **75,901 retail transaction-line records** covering FY2025–26 and FY2026–27 year-to-date. The transaction data includes bill IDs, dates, SKUs, products, brands, sections, customer types, promotions, discounts, sales, costs, returns, and refunds. The report also compares net sales with section targets.

The project reviewed the data for missing values, duplicates, and inconsistent types, then used **Power BI Desktop and DAX** to report net sales, profit, gross margin, bill count, and target achievement. Financial-year and month slicers support period comparisons across the report.

## FY2026–27 year-to-date results

The executive dashboard shows April through October.

| Metric | Result |
| --- | ---: |
| Net sales | ₹48.97M |
| Profit | ₹21.34M |
| Gross margin | 43.58% |
| Sales target achievement | 98.72% |

- **Sales and profit trailed the prior year.** Net sales were down 1.3% and profit was down 1.5% in the dashboard comparison.
- **Queue Zone led on profit.** It generated ₹4.80M, about 22% of total profit. LS and Beauty had the lowest profit and gross margin among the sections shown, and achieved 90.67% of its sales target.
- **Season Clearance had the lowest promotion margin.** It averaged a 43.8% discount and produced a 1.76% gross margin. The three standard promotions had gross margins of 37.38%–37.75%, compared with 45.35% for transactions without a promotion.
- **Apparel Ladies had the highest refund percentage.** The dashboard shows 7.33% for that section versus 3.69% overall. Walk-in customers also had a higher gross margin than members in the displayed period, at 44.70% versus 41.60%.

The project recommends setting a minimum margin for clearance offers, investigating high-return SKUs and sizing or quality feedback, and reviewing the pricing and product mix of lower-margin sections.

## Dashboard pages

### 1. Executive Summary

Tracks net sales, profit, gross margin, and target achievement. The charts compare monthly sales and profit and show net sales against target by section.

![Executive Summary showing KPI cards, monthly net sales and profit, and sales against target by section](screenshots/01-executive-summary.png)

### 2. Section Performance

Compares gross margin and target achievement by section and product group, with a ranking of sections by profit.

![Section Performance showing a section and product group matrix and a profit ranking](screenshots/02-section-performance.png)

### 3. Sales Drivers

Compares promotion discounts, sales, profit, and margins. A product table shows quantity, sales, profit, and gross margin alongside the brand.

![Sales Drivers showing promotion results and product performance](screenshots/03-sales-drivers.png)

### 4. Findings and Actions

Compares walk-in and member transactions by bill count, average bill value, sales, and gross margin. It also highlights refund percentages by section.

![Findings and Actions showing customer-type metrics and section refunds](screenshots/04-findings-and-actions.png)

## Project files

- [Power BI report](Sales.pbix) — Download and open in Power BI Desktop on Windows. Use the fiscal-year and month filters to explore the report.
- [Project presentation](Retail-Sales-and-Profitability-Analysis.pdf) — Seven-page summary of the business question, method, findings, and recommendations.
- [Dashboard screenshots](screenshots/) — Static previews of all four report pages.

The Power BI file includes an embedded data model. Refreshing the model may require access to its original data source.
