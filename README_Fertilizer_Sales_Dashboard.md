# Fertilizer Sales and Availability Dashboard

## Project Overview
This project presents an interactive dashboard for monitoring fertilizer sales, stock availability, and product demand. It is designed to help users understand sales performance, compare fertilizer categories, and identify stock shortages or excess inventory.

## Objectives
- Track total fertilizer sales and overall stock availability.
- Compare sales across fertilizer types and product categories.
- Monitor available, low-stock, and out-of-stock products.
- Analyze sales trends over time.
- Identify high-demand fertilizers and products that may need replenishment.
- Support better inventory and sales planning through data visualization.

## Key Dashboard KPIs
- **Total Sales:** Overall value or quantity of fertilizer sold.
- **Total Quantity Sold:** Total units or weight sold.
- **Available Stock:** Current inventory available for sale.
- **Low-Stock Products:** Products whose inventory is below the defined threshold.
- **Out-of-Stock Products:** Products with no remaining inventory.
- **Top-Selling Fertilizer:** Fertilizer with the highest sales.

## Suggested Dashboard Visuals
1. KPI cards for total sales, quantity sold, available stock, and out-of-stock products.
2. Line chart showing sales trends by month.
3. Bar chart comparing sales by fertilizer type.
4. Donut chart showing the share of sales by fertilizer category.
5. Table showing product name, fertilizer type, quantity sold, and available stock.
6. Stock status chart comparing available, low-stock, and out-of-stock products.
7. Slicers for date, fertilizer type, product, and region (where those fields exist).

## Tools and Technologies
- **Power BI** – dashboard design and interactive reporting.
- **Microsoft Excel / CSV** – data storage and preparation.
- **Power Query** – data cleaning and transformation.
- **DAX** – calculated measures and KPI calculations.

## Suggested Dataset Fields
Adapt these fields to match the columns in your actual dataset:

| Field | Description |
|---|---|
| Date | Date of sale or inventory update |
| Product Name | Fertilizer product name |
| Fertilizer Type | Category or type of fertilizer |
| Quantity Sold | Quantity sold in the transaction |
| Sales Amount | Revenue from the sale |
| Available Stock | Current stock quantity |
| Region | Sales or inventory location |
| Stock Status | Available, Low Stock, or Out of Stock |

## Example DAX Measures
Update table and column names to match your data model before using these measures.

```DAX
Total Sales = SUM('Fertilizer'[Sales Amount])

Total Quantity Sold = SUM('Fertilizer'[Quantity Sold])

Available Stock = SUM('Fertilizer'[Available Stock])

Product Count = DISTINCTCOUNT('Fertilizer'[Product Name])
```

A low-stock or out-of-stock measure depends on the stock threshold and data structure used in the project. Define that business rule before creating the measure.

## How to Use
1. Download or clone this repository.
2. Open the Power BI report file (`.pbix`) in Power BI Desktop.
3. If required, update the data source path.
4. Refresh the data.
5. Use the slicers and visuals to explore fertilizer sales and stock availability.

## Repository Contents
Add your project files to this repository, for example:

- `Fertilizer_Sales_Dashboard.pbix` – Power BI dashboard file.
- `dataset.csv` – source dataset, if you are permitted to share it.
- `screenshots/` – dashboard screenshots.
- `README.md` – project documentation.

## Notes
- The dashboard should use the actual dataset fields and business rules.
- Replace example names and measures with the names used in your Power BI model.
- Do not upload confidential, personal, or restricted business data to a public repository.

## Author
Add your name here.
