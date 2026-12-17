# Zepto Inventory Analysis: Power BI Dashboard

An interactive Power BI dashboard that analyses quick-commerce inventory data to find out-of-stock products, discount patterns and stock value across categories.

> Independent portfolio project. Not affiliated with or endorsed by Zepto. Data is [describe source: e.g. a public Kaggle dataset].

## Preview
![Dashboard overview](screenshots/dashboard_overview.png)

## Business questions answered
- Which categories and products are out of stock most often?
- Do heavier discounts reduce stock-outs? (discount % vs out-of-stock % scatter chart)
- Where is most of the stock value tied up?

## Key features
- KPI cards: total products, out-of-stock count, out-of-stock %, average discount, stock value
- Stock / Value toggle built with bookmarks and buttons
- Scatter chart comparing discount % and out-of-stock %
- Sortable matrix by category
- Custom dark theme layout, navigation and info panel

## Key insights
<!-- Replace with your real findings, for example: -->
- [Insight 1: e.g. Category X has the highest out-of-stock rate at N%]
- [Insight 2: e.g. Discount level did / did not relate to stock-outs]
- [Insight 3: recommendation]

## Tools used
Power BI Desktop, DAX, Power Query

## DAX measures
```DAX
Out of Stock Products = CALCULATE(COUNTROWS(Products), Products[OutOfStock] = TRUE())

Out of Stock % = DIVIDE([Out of Stock Products], COUNTROWS(Products))
```
<!-- Replace with your real measures and column names -->

## Repository contents
| File / folder | Description |
|---|---|
| `Zepto_Inventory_Dashboard.pbix` | Power BI report file |
| `data/` | Dataset used (or a link to the source) |
| `screenshots/` | Dashboard images |
| `README.md` | This file |

## How to open
1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows).
2. Download the `.pbix` file and open it.
3. If asked, point the data source to the file in `data/`.

## Author
[Your name] · [LinkedIn link]
