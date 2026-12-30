# Supply Chain & Inventory Intelligence

A six-page Power BI report for exploring stock health, demand forecasting, supplier performance and replenishment decisions using a synthetic supply chain dataset.

## Report preview

Explore the [six report screenshots](Screenshots/) or watch the [recorded walkthrough](Demo/Supply_chain_Inventory_Recording.mp4).

## Business questions

- Which SKUs are below their reorder points?
- Where is stock concentrated across warehouses?
- How closely does forecast demand match units sold?
- Which suppliers have shorter lead times?
- Which SKUs contribute most to sales?
- How does a proposed reorder quantity change stock?

## Report pages

| Page | Purpose |
| --- | --- |
| Executive Overview | Sales, units sold, margin and inventory risk |
| Inventory Intelligence | Current stock, low-stock SKUs and replenishment review |
| Demand & Forecast Analytics | Actual demand, forecast demand and forecast error |
| Supplier Performance | Supplier counts, lead times and procurement cost |
| Warehouse & Regional Analysis | Stock by warehouse and sales by region |
| Advanced Decision Intelligence | SKU ranking, ABC classification and reorder scenarios |

## Files

- [Power Bi](Power%20Bi/) — editable PBIX report.
- [Dataset](Dataset/) — synthetic CSV source.
- [Screenshots](Screenshots/) — report page previews.
- [Demo](Demo/) — recorded report walkthrough.
- [Documentation](Documentation/) — methodology, metric definitions and recommendations.

## Open the report

1. Download the PBIX and CSV.
2. Open the PBIX in Power BI Desktop.
3. If refresh asks for a source path, use **Transform data** and update the CSV source to its downloaded location.
4. Use the date, warehouse and SKU slicers to explore the pages.

## Methods

Power Query prepares the source data. A star schema connects the fact table to product, warehouse, supplier, region and date dimensions. DAX measures support KPI calculations, forecast evaluation and interactive replenishment scenarios.

## Data note

The dataset is synthetic and the results illustrate analytical methods. Recommendations should be validated against real operational constraints before use.
