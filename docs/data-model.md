# Data model — Power BI Delivery Discrepancy Dashboard

Star schema: fact table (grain: one row per date/location/category or delivery line) with dim_date, dim_location, dim_category/supplier.

Columns: date, supplier, location, sku, ordered_qty, received_qty, discrepancy_qty, unit_price_gbp, value_at_risk_gbp, root_cause, status

Relationships: dimensions 1-to-many fact, single direction. Mark dim_date as date table. Hide keys, format currency £ and percentages, add descriptions to measures.
