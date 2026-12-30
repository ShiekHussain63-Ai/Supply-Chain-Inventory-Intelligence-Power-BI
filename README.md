# Supply Chain & Inventory Intelligence

A six-page Power BI report exploring inventory health, demand forecasting, supplier performance and replenishment using a synthetic supply chain dataset.

## Report previews

![Executive Overview dashboard](Screenshots/Screenshot%202026-12-30%20161605.png)
<details>
<summary>View the remaining five report pages</summary>

![Report screenshot 2](Screenshots/Screenshot%202026-12-30%20161635.png)
![Report screenshot 3](Screenshots/Screenshot%202026-12-30%20161804.png)
![Report screenshot 4](Screenshots/Screenshot%202026-12-30%20162322.png)
![Report screenshot 5](Screenshots/Screenshot%202026-12-30%20162347.png)
![Report screenshot 6](Screenshots/Screenshot%202026-12-30%20162515.png)

</details>

## 12 Business Questions

1. How much revenue is the business generating?
2. Which products contribute most to revenue?
3. What is the business's gross profit margin?
4. Which products need replenishment?
5. Which warehouses hold the most inventory?
6. How efficiently is inventory turning over?
7. How accurate are demand forecasts?
8. Which months have the highest forecast errors?
9. Which suppliers have the shortest lead times?
10. Which suppliers have the most inconsistent lead times?
11. Which regions generate the highest sales?
12. How would different reorder quantities affect stock levels?

## Report pages

| Page | Purpose |
| --- | --- |
| Executive Overview | Sales, units sold, margin and inventory risk |
| Inventory Intelligence | Current stock, low-stock SKUs and replenishment review |
| Demand & Forecast Analytics | Actual demand, forecast demand and forecast error |
| Supplier Performance | Supplier counts, lead times and procurement cost |
| Warehouse & Regional Analysis | Stock by warehouse and sales by region |
| Advanced Decision Intelligence | SKU ranking, ABC classification and reorder scenarios |

## Project files

- [Power BI report](Power%20Bi/Supply_Chain_Inventory_Intelligence.pbix)
- [Synthetic dataset](Dataset/supply_chain_dataset1.csv)
- [Analysis methodology](Documentation/Analysis-Methodology.md)
- [Demo video](Demo/Supply_Chain_Demo_Compressed.mp4)

## Getting started

Open the PBIX in Power BI Desktop. To refresh the report, use Transform data to update the CSV source path to the downloaded dataset. Explore the date, warehouse and SKU slicers.

## Methods

Power Query prepares the data. A star schema connects the fact table to product, warehouse, supplier, region and date dimensions. DAX measures support sales and inventory KPIs, forecast error, ABC classification and what-if replenishment scenarios.

## Data note

The dataset is synthetic. Recommendations illustrate analytical methods and should be validated against real operational constraints.
