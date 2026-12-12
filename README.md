# Sales Performance Dashboard | Power BI, DAX, Excel

A sales analysis project tracking revenue, profit, margin and year-over-year growth by region and product.

> The dataset is **synthetic** (generated for practice). It is not real company data.

## Dataset
`data/Sales_Data.xlsx`: 5,000 orders (2024-2025), 10 products, 8 states. Amounts in INR.

## Data model
Star schema: `Sales` (fact) linked to `Products`, `Regions` and a DAX `Date` table.

## KPIs
Total Revenue, Total Profit, Profit Margin %, Total Orders, Average Order Value, Revenue YoY %.
DAX code: [`dax/measures.dax`](dax/measures.dax)

## Key findings (computed from the dataset)
- Revenue INR 13.59 crore, profit INR 2.26 crore, margin 16.7%.
- Revenue grew 10.8% from 2024 to 2025.
- West is the largest region (about 35% of revenue); East is the smallest (about 15%).
- Laptops bring about 43% of revenue but only a 13.5% margin.
- Margin falls from 20.4% with no discount to 6.4% at a 15% discount.

## How to build / open
1. In Power BI Desktop, import the three data sheets from `data/Sales_Data.xlsx`.
2. Create the `Date` table and relate it to `Sales[OrderDate]`; relate `Products` and `Regions` on their IDs.
3. Add the measures from `dax/measures.dax`.
4. Add slicers (Year, Region, Category), KPI cards, a monthly trend line, and region and product charts.
![Dashboard](screenshot.png)