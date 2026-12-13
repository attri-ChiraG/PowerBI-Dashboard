# PowerBI-Dashboard

# Superstore Sales Overview (Power BI)

An interactive one-page Power BI dashboard that answers a simple business question: **which regions and product categories make the most money, and where do we lose money?**

<img width="1657" height="930" alt="Screenshot 2026-12-13 204923" src="https://github.com/user-attachments/assets/a328297b-c64c-4697-912c-fd17ea8bac0f" />

## Key findings

- Total sales of about **$14.9M** and total profit of about **$1.52M**, a **10.2%** profit margin
- **4 of 17 sub-categories are loss-making:** Tables (about -$99K on $1.9M in sales), Bookcases, Scissors/Rulers/Trimmers, and Rubber Bands
- About **51% of order lines** have negative profit, so line-level losses are more common than the overall margin suggests

## Dataset

- **Source:** Superstore Sales dataset (the widely used Tableau sample), mirrored at [curran/data](https://github.com/curran/data)
- **Size:** 8,399 order lines, 5,496 unique orders, 2009 to 2012
- **Key columns used:** Order ID, Sales, Profit, Region, Category, Sub-Category, Segment
- **License:** Check the source repository's license before reusing the data publicly.

## What's in the dashboard

| Visual | Question it answers |
|---|---|
| KPI cards (Sales, Profit, Margin %) | How is the business doing overall? |
| Bar chart: Sales by Region | Which region sells the most? |
| Bar chart: Profit by Category | Which category is least profitable? |
| Table: Sub-Category, Sales, Profit | Which specific sub-categories lose money? |
| Slicer: Segment / Region | Filter the whole page |

## How to open it

1. Download `superstoreSales.csv` from the link above and save it in the `data/` folder.
2. Open `SuperstoreOverview.pbix` in Power BI Desktop (free, Windows only).
3. If prompted, update the data source path to point to your copy of the CSV (Home > Transform data > Data source settings).

## How I built it

1. Loaded the CSV with **Get data > Text/CSV**.
2. Created four DAX measures: `Total Sales`, `Total Profit`, `Profit Margin %`, and `Orders`.
3. Built one page with KPI cards, two bar charts, a table, and a slicer.
4. Checked the totals against the raw data to confirm the measures were correct.

## Skills demonstrated

- Importing and checking tabular data in Power BI
- Writing DAX measures with `SUM` and `DIVIDE`
- Choosing chart types to match a business question
- Turning results into a clear, data-backed finding

## Possible next steps

- Add a line chart to show sales and profit trends over time
- Add a scatter chart to compare sales and profit by sub-category
- Test whether heavy discounts are linked to losses

## Contact

[Chirag] · [chirag-attri] · [attrichirag119@gmail.com]
