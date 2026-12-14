# Power BI Delivery Discrepancy Dashboard

**By Saloni Bhul** — Profit Protection Data Specialist | MSc Data Science
LinkedIn: https://www.linkedin.com/in/saloni-bhul-b7842b187

> **Synthetic data disclaimer:** All data in this repo is generated sample data for portfolio demonstration. No employer, customer or confidential data is used. Dashboard image is a labelled mockup, not a Power BI screenshot.

## Business problem
Goods-received vs ASN/invoice mismatches cause stock inaccuracy and supplier disputes. Dashboard tracks discrepancy rate, value at risk and root cause by supplier/location.

## Data model (star schema)
Fact table from `data/sample_data.csv` joined to dim_date, dim_location and dim_category/supplier. See `docs/data-model.md`.

## Report pages
Overview; Supplier scorecard; ASN errors; Invoice reconciliation; Root-cause & ageing

## Visuals
KPI cards, supplier bar, discrepancy trend, waterfall value at risk, table with conditional formatting, slicers

## Key DAX measures
See `dax/measures.dax`.

## Power Query steps
Import CSV, promote headers, set types, trim text, remove blanks/duplicates, split fact/dimensions, add date table. See `power-query/queries.m`.

## Insights (from synthetic data)
Small group of suppliers drives most ASN errors; quantity mismatches exceed price mismatches; unresolved discrepancies age beyond target; repeat SKUs need master-data fix.

## How to rebuild in Power BI Desktop
1. Get Data > Text/CSV > `data/sample_data.csv`
2. Transform data using steps in `power-query/queries.m`
3. Create date table, relationships (single-direction, dimension to fact)
4. Add measures from `dax/measures.dax`
5. Build pages/visuals listed above, add slicers and drill-through
6. Format: KPI cards top, consistent colours, data labels, titles with units (£, %)

## Skills demonstrated
Power BI, DAX, Power Query, Business Central concepts, supply-chain analytics, reconciliation, Excel
