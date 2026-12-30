# Analysis methodology and business recommendations

## Scope

The source is a synthetic supply chain dataset covering January 1 through December 30, 2024. The results below use all records for the period unless a December 30 inventory snapshot is specified. Report slicers can change the results.

## Data model

Power Query prepares the source data. The fact_supply_chain table contains dated records by SKU, warehouse, supplier and region. Product, warehouse, supplier, region and date dimensions filter the fact table through one-to-many relationships.

## Business questions and solutions

### 1. How much revenue is the business generating?

Calculate units sold × unit price for each record and sum the results. Revenue is $33,426,337.22. Track monthly revenue to identify changes in demand.

### 2. Which products contribute most to revenue?

Rank SKUs by sales and calculate cumulative sales share for ABC classification. SKU_38 leads at $1,057,641.51, followed by SKU_40 at $923,848.62. Monitor high-contribution products closely.

### 3. What is the gross profit margin?

Gross profit is the sum of units sold × (unit price − unit cost). It is $11,088,201.23. Divide by revenue to obtain 33.17%. Review margin alongside sales to identify profitable growth.

### 4. Which products need replenishment?

For the December 30 snapshot, compare inventory level with the reorder point for each SKU–warehouse record. Inventory below the point flags a shortfall. There are 14 flagged records covering 11 distinct SKUs. Review the largest shortfalls and confirm incoming orders before purchasing.

### 5. Which warehouses hold the most inventory?

Sum inventory units by warehouse on December 30. WH_2 leads with 24,504 units, followed by WH_5 with 23,011. Compare local demand and available stock before considering transfers. Daily balances should not be summed over time.

### 6. How efficiently is inventory turning over?

Calculate cost of goods sold as units sold × unit cost. Divide period COGS of $22.34M by the average daily inventory value of $1.44M to obtain approximately 15.52x. Daily inventory value is the sum of inventory units × unit cost for each date. Review turnover alongside stockouts and service levels.

### 7. How accurate are demand forecasts?

Calculate weighted absolute percentage error as the sum of absolute differences between forecast demand and units sold divided by total units sold. The result is 11.87%. Using 1 − WAPE gives 88.13% forecast accuracy for this period. Units sold are a proxy for demand and can understate demand during stockouts.

### 8. Which months have the highest forecast errors?

Calculate WAPE separately for each month. September is highest at 22.80%, followed by October at 22.38%. Investigate forecast assumptions and unusual demand in those months.

### 9. Which suppliers have the shortest lead times?

Average supplier lead-time days across the records for each supplier. SUP_5 has the shortest average at 6.96 days. Consider capacity, cost and consistency before selecting a supplier.

### 10. Which suppliers have the most inconsistent lead times?

Calculate the population standard deviation of lead-time days within each supplier. SUP_7 has the highest at 4.47 days. Review the distribution and use appropriate safety stock when planning replenishment.

### 11. Which regions generate the highest sales?

Sum sales value by region. North leads at $8.41M, followed by East at $8.40M, South at $8.32M and West at $8.30M. Differences are small, so validate demand and service levels before reallocating stock.

### 12. How do reorder quantities affect stock levels?

Select a SKU and warehouse and add the proposed reorder quantity to current stock. For SKU_41 at WH_1 on December 30, 363 + 10 = 373 units, which is 3 above the reorder point of 370. This scenario estimates stock immediately after receipt and does not place an order or account for intervening demand.

## Business recommendations

1. Prioritize replenishment by stock shortfall and product importance.
2. Investigate September and October forecast errors.
3. Compare warehouse stock with local demand before transferring inventory.
4. Review suppliers with variable lead times when setting buffers.
5. Monitor A-category SKUs closely using the ABC view.
6. Evaluate inventory turnover together with stockout risk.
7. Review regional demand before changing allocation.
8. Test reorder quantities in the What-If scenario before purchasing.

These recommendations illustrate decisions supported by synthetic data. Validate costs, capacity, open orders and service requirements before operational use.
