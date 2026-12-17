# Sales & Revenue KPI Dashboard

An interactive Excel dashboard for monitoring sales performance, revenue, profitability, customer activity, and product-category trends. The workbook combines raw transaction records, cleaned analytical data, supporting customer and product tables, PivotTable summaries, and dashboard visualizations.

## Project Overview

The dashboard is designed to help users quickly understand business performance across the 2026 reporting period. It consolidates transaction-level data into key performance indicators (KPIs) and visual summaries that support sales and revenue analysis.

### Key Performance Indicators

The workbook currently reports the following headline metrics:

| KPI | Reported value |
|---|---:|
| Total Revenue | 1,444,697.03 |
| Total Quantity Sold | 5,301 |
| Total Orders | 499 |
| Average Sales Amount | 2,895.18 |
| Total Customers | 101 |
| Total Cost | 967,125.27 |
| Total Profit | 477,571.76 |
| Profit Margin | Approximately 33.06% |

*Values are taken from the workbook's existing PivotTable summaries. The workbook does not specify a currency symbol, so none is assumed.*

## Dashboard Features

- **KPI overview:** Revenue, quantity sold, order count, average sales amount, and customer count.
- **Monthly sales trends:** Revenue performance across January–December.
- **Regional performance:** Sales and profit comparisons across East, North, South, and West.
- **Customer analysis:** Top five customers by revenue.
- **Product/category analysis:** Sales by item category, quantity sold by item, and sales-versus-cost comparisons.
- **Order activity:** Monthly order counts.
- **Excel visualizations:** Charts connected to the workbook's summary data.

## Workbook Structure

| Worksheet | Purpose |
|---|---|
| `Dashboard` | Main visual dashboard containing the charts and KPI presentation. |
| `Pivot Table` | Aggregated KPI values and analysis tables used by the dashboard. |
| `Clean Data` | Prepared transaction-level dataset with calculated cost, sales, and profit fields. |
| `Raw Data` | Source transaction records. |
| `Customer Details` | Customer reference data, including customer ID, name, region, and product ID. |
| `Product Details` | Product reference data, including product ID, name, item category, and unit price. |

## Data Summary

The workbook contains:

- **499** transaction/order records in the analytical summary.
- **101** distinct customers.
- **50** product reference records.
- **7** item categories: Backpack, Chair, Charger, Desk Lamp, Notebook, Pen Set, and USB Drive.
- **4** sales regions: East, North, South, and West.
- A reporting period represented by monthly summaries from January through December 2026.

## Data Fields

The `Clean Data` worksheet includes these principal fields:

| Field | Description |
|---|---|
| Order ID | Unique transaction/order identifier. |
| Order Date | Date on which the order was recorded. |
| Year | Reporting year. |
| Customer ID / Customer Name | Customer identifier and name. |
| Product ID / Product Name | Product identifier and name. |
| Item Category | Category assigned to the item. |
| Region | Sales region. |
| Quantity Sold | Number of units sold. |
| Cost Price | Unit cost derived from total cost and quantity. |
| Unit Price | Selling price per unit. |
| Total Cost | Total cost associated with the order line. |
| Sales | Sales value for the order line. |
| Profit | Sales less total cost. |

The workbook uses calculated fields in the cleaned dataset. In the current layout, sales is calculated from unit price multiplied by quantity, and profit is calculated as sales minus total cost.

## How to Use

1. Open `Sales_Revenue_KPI_Dashboard.xlsx` in Microsoft Excel.
2. Start with the `Dashboard` worksheet for a high-level view of performance.
3. Review the `Pivot Table` worksheet to inspect the summarized values behind the charts.
4. Use `Clean Data` to examine the prepared transaction-level records.
5. Refer to `Raw Data`, `Customer Details`, and `Product Details` when tracing source records or reference information.
6. If the source data is updated, verify the formulas and refresh the PivotTables and connected charts in Excel before relying on the updated dashboard.

## Tools & Techniques

- **Microsoft Excel**
- **PivotTables and PivotCharts**
- **Excel formulas** for sales, cost, and profit calculations
- **KPI reporting and data visualization**
- **Sales, customer, regional, and product performance analysis**

## Notes & Assumptions

- KPI figures in this README reflect the values already stored in the workbook's summary sheet; they are not a live connection to an external data source.
- The workbook's data represents the 2026 reporting period.
- No currency is explicitly identified in the workbook.
- The `Clean Data` worksheet contains 502 worksheet rows including its header, while the PivotTable summary reports 499 orders. Use the workbook's PivotTable definitions and source range when validating record counts.
- Excel may be required for full compatibility with the workbook's PivotTables, slicers, and interactive chart behavior.

## Project Goal
<img width="1150" height="720" alt="Screenshot 2026-12-17 100156" src="https://github.com/user-attachments/assets/fbb189b6-c301-4eb5-b9d8-02f309270a0c" />
<img width="1787" height="600" alt="Screenshot 2026-12-17 132519" src="https://github.com/user-attachments/assets/b918e906-c233-4f90-be99-8bcb7dfd51fb" />
<img width="1207" height="597" alt="Screenshot 2026-12-17 132541" src="https://github.com/user-attachments/assets/304f28a6-5ce2-4af9-be8c-57c46d84b6d2" />


To turn transaction-level sales data into an accessible performance overview, making it easier to track revenue, profitability, customer contribution, regional results, product-category performance, and monthly sales activity.
