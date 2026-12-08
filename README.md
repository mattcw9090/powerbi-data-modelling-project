# Power BI Data Modelling Project

I worked through a YouTube data modelling project that provided a workbook of messy operational tables (orders, customers, products, shipments, invoices, payments, campaigns, inventory and sales targets). I cleaned them in Power Query and reshaped them into a galaxy schema (multiple fact tables sharing conformed dimensions) in Power BI.

The focus is the modelling: deciding what belongs in a dimension versus a fact table, and fixing a clear grain for each fact table.

**Skills shown:** Power Query (M), dimensional modelling, star/galaxy schema design, DAX, row-level security.

## Model

```mermaid
erDiagram
    dim_customer ||--o{ fact_sales : ""
    dim_customer ||--o{ fact_order_process : ""
    dim_product ||--o{ fact_sales : ""
    dim_product ||--o{ fact_inventory : ""
    dim_product ||--o{ fact_promo_coverage : ""
    dim_order_flags ||--o{ fact_sales : ""
    dim_geo ||--o{ fact_sales : "bill-to (active), ship-to (inactive)"
    dim_campaign ||--o{ fact_campaign_spend : ""
    dim_campaign ||--o{ fact_promo_coverage : ""
    dim_date ||--o{ fact_sales : ""
    dim_date ||--o{ fact_inventory : ""
    dim_date ||--o{ fact_sales_targets : ""
    dim_date ||--o{ fact_campaign_spend : "inactive"
    dim_date ||--o{ fact_order_process : "inactive"
    security ||--o{ dim_customer : "RLS"
```

Relationships are many-to-one from fact to dimension with single-direction filtering unless marked otherwise.

## Fact tables

| Table | Grain |
|---|---|
| `fact_sales` | One row per order line |
| `fact_order_process` | One row per order, expanded for multiple shipments/payments |
| `fact_inventory` | One row per product per month |
| `fact_campaign_spend` | One row per campaign per day |
| `fact_promo_coverage` | One row per campaign and promoted product (keys only) |
| `fact_sales_targets` | One row per month |

## Dimensions

`dim_customer`, `dim_product`, `dim_geo`, `dim_campaign`, `dim_order_flags` and `dim_date`.

- `dim_customer` and `dim_product` are denormalised: the several source tables behind each were flattened into one.
- `dim_geo` is a role-playing dimension (bill-to city active, ship-to city inactive, used via `USERELATIONSHIP`).
- `dim_order_flags` is a small junk dimension for channel, status and priority.
- Surrogate keys are index columns added in Power Query.

## Power Query

Queries are grouped as `01_Stage`, `02_Dimensions`, `03_Facts` and `04_Support`. Techniques used:

- Staging queries with typed columns and promoted headers
- Appending yearly order sheets
- Merging lookups to flatten dimensions
- Filtering out test rows, duplicates and invalid records
- Splitting text into columns and into rows
- Unpivoting wide monthly inventory columns
- Removing duplicates and adding indexes for surrogate keys
- Merging dimension keys into facts

## DAX and security

- **Measures** (`_measures` table): `total_sales`, `total_orders`, `total_active_customers`, `base_total_customers`, `avg_order_to_pay`
- **Calculated column:** `order_to_pay`, the days between order date and pay date
- **Row-level security:** a `Regional Access` role filters `dim_customer` by region, using a `security` table that maps user emails to regions

## Setup

1. Install Power BI Desktop (a recent version).
2. Open `Data Modelling Project.pbip`.
3. The raw workbook (`raw_tables.xlsx`) is included in this repo. The queries use an absolute file path from my machine, so refresh will fail until you point them at your local copy.
4. In Power BI Desktop, go to **Home → Transform data → Data source settings**.
5. Under **Data sources in current file**, select the Excel source for `raw_tables.xlsx` and choose **Change Source**.
6. Browse to `raw_tables.xlsx` in your cloned repo, select it, and confirm.
7. Refresh the data.

## Where to look

Everything is stored as plain text (PBIP/TMDL), so it can be read without opening Power BI:

- Relationships: `Data Modelling Project.SemanticModel/definition/relationships.tmdl`
- Staging queries: `Data Modelling Project.SemanticModel/definition/expressions.tmdl`
- Tables (with their Power Query code in the `partition` block): `Data Modelling Project.SemanticModel/definition/tables/`
- Measures: `Data Modelling Project.SemanticModel/definition/tables/_measures.tmdl`
- Security role: `Data Modelling Project.SemanticModel/definition/roles/Regional Access.tmdl`
