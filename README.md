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

##  Business Questions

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


## Business Answers and Solutions

Results below use the full synthetic 2024 dataset unless a latest-date snapshot is specified. See the [analysis methodology](Documentation/Analysis-Methodology.md) for calculations and recommendations.

1. **Revenue** — Sales total $33.43M. Track monthly revenue to identify changes in performance.
2. **Top products** — SKU_38 leads with $1.06M in sales, followed by SKU_40 at $0.92M. Use ABC classification to prioritize monitoring.
3. **Gross margin** — Gross profit is $11.09M and margin is 33.17%. Monitor margin alongside sales growth.
4. **Replenishment** — On December 30, 11 distinct SKUs across 14 SKU–warehouse records were below their reorder points. Review the largest shortfalls first.
5. **Warehouse stock** — WH_2 holds 24,504 units in the latest snapshot, the most of the five warehouses. Review allocation before transferring stock.
6. **Inventory turnover** — The full-period estimate is 15.52x, using cost of goods sold divided by average daily inventory value. Compare turnover with stockout risk.
7. **Forecast accuracy** — Weighted absolute forecast error is 11.87%, corresponding to 88.13% accuracy under the 1 − WAPE convention.
8. **Monthly forecast errors** — September has the highest weighted error at 22.80%, followed by October at 22.38%. Investigate the largest deviations.
9. **Supplier lead time** — SUP_5 has the shortest average lead time at 6.96 days. Assess capacity and reliability before changing sourcing.
10. **Supplier variability** — SUP_7 has the highest population standard deviation of lead time at 4.47 days. Review its variability when setting buffers.
11. **Regional sales** — North leads with $8.41M, followed by East at $8.40M. Regional sales are close, so investigate demand and stock before reallocating.
12. **Reorder scenarios** — For example, SKU_41 at WH_1 has 363 units against a reorder point of 370. Adding 10 units gives 373, or 3 above the point. The What-If parameter simulates the change.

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
