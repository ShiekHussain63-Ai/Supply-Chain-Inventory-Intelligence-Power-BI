# Analysis methodology

## Data model

The fact_supply_chain table contains dated records by SKU, warehouse, supplier and region. Dimension tables provide distinct product, warehouse, supplier and region values. DimDate provides calendar attributes. Relationships filter the fact table from the dimension side.

## Metrics

- Sales value is units sold multiplied by unit price, aggregated over the selected records.
- Gross profit is sales less the corresponding cost of units sold.
- Gross margin is gross profit divided by sales.
- Forecast error compares forecast demand with actual units sold. A weighted absolute error can be calculated as total absolute error divided by total actual units. Forecast accuracy is commonly displayed as one minus this ratio.
- Reorder review compares current inventory with the applicable reorder point. Inventory is a snapshot, so use the relevant latest date rather than summing daily balances over time.
- ABC classification ranks SKUs by sales and uses cumulative sales share to group them. Classification depends on the selected filter context.

## Scenario analysis

The reorder quantity parameter lets the user test a proposed addition to current stock for a selected SKU and warehouse. The resulting stock is a scenario estimate. It does not place an order.

## Recommendations

1. Review low-stock SKU and warehouse combinations against the latest reorder points.
2. Compare forecast error by month and investigate the largest deviations.
3. Review supplier lead-time variability before setting replenishment buffers.
4. Compare warehouse stock and regional sales before considering transfers.
5. Prioritize high-contribution SKUs using the ABC view.

These are proposed actions for a synthetic dataset. Validate availability, lead times and costs before operational decisions.
