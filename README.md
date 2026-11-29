# Multi-Source E-commerce Warehouse in Amazon Redshift

An online store keeps orders in PostgreSQL, clickstream events in Cassandra and its customer and product graph in Neo4j. Can those three systems be combined into one Redshift warehouse that analysts can trust for revenue, campaign and product reporting?

## Key findings

- Each source held 2,500 records. All three loaded into their operational systems with counts matching the CSV files (Neo4j built 2,340 Customer and 2,284 Product nodes), then were extracted, staged and loaded into three fact tables of 2,500 rows each. Twelve dimensions sit around them, including `dw_dim_customer` (7,057 rows), `dw_dim_product` (3,360) and `dw_dim_date` (552).
- 19 of 19 data quality checks passed. Staging and fact revenue match to the cent, there are no duplicate order, event or edge IDs, no duplicate current customer or product versions, no NULL or unresolved keys, and every order and event date exists in the date dimension.
- Conforming the sources changed real values: 66 orders had country "UK" changed to the ISO code "GB", 326 non-US orders had a state value cleared, and 409 orders and 352 graph edges with no campaign were labeled "No Campaign".
- The Holiday campaign led with 597 orders and $248,679.89 in revenue. Monthly revenue in 2024 ran from $39,497.24 (November) to $68,896.09 (January), and the monthly return rate from 10.70% (October) to 22.50% (May). In the clickstream, product views were 27.80% of events and purchases 6.20%.
- The daily revenue materialized view answered in a median of 45.2 ms against 55.5 ms for the same aggregation on the fact table. Every join to the date and lookup dimensions ran as `DS_DIST_ALL_NONE` (no data movement), which is the stronger evidence that the distribution design works.
- Limits: the data is a 2,500-row synthetic sample, so the timing gap says little about behavior at scale. Each session in the sample holds one event, so a step-by-step funnel is not meaningful. The customer dimension is distributed on `customer_id`, not `customer_sk`, so joins from the facts redistribute it; the report names this as a known trade-off. Neither materialized view refreshes automatically, and `dw_mv_product_performance` needs a full recompute on refresh because it uses COUNT DISTINCT.

## What I did

- Explored the three CSV files and mapped each field to staging, dimension and fact columns.
- Designed a star schema: 12 dimensions (customer and product with SCD2 `effective_from`, `effective_to` and `is_current` columns), 3 fact tables and staging tables, with `DISTKEY(customer_sk)` on the order and event facts, `DISTSTYLE ALL` on the date and lookup dimensions, and date sort keys on every fact.
- Loaded the CSVs into PostgreSQL, Cassandra and Neo4j, then extracted from each and applied cleaning rules (trimmed and upper-cased IDs with type prefixes, ISO country codes, US-only state codes, a default campaign).
- Loaded Redshift Serverless through the Redshift Data API with truncate-and-reload steps, so a failed run can be repeated without duplicates. Every step logs its row count to `public.etl_run_log`.
- Built two materialized views, confirmed distribution styles against the system catalog, timed queries three times each, ran 19 data quality checks and generated the report, data dictionary, ERD, star schema image and KPI dashboard from the notebook.

## Tools

Amazon Redshift Serverless (Redshift Data API), PostgreSQL (psycopg2), Apache Cassandra, Neo4j, boto3, pandas, NumPy, Mermaid, Jupyter.

## Environment

The project ran in Udacity's temporary AWS lab account (Redshift Serverless workgroup `udacity-dwh-wg`, database `ecom`) with the source databases in the lab workspace. AWS credentials are not included; the notebook reads them from environment variables and holds only placeholders.

## Files

| File | What it is |
|---|---|
| `starter.ipynb` | Notebook with outputs: exploration, schema, source loads, ETL, optimization, checks and example queries |
| `warehouse_report.md` | Build report: row counts, design rationale, performance metrics, data quality results, example queries |
| `data_dictionary.md` | Every staging, dimension and fact column with type, key and description |
| `warehouse_erd.md`, `warehouse_star_schema.png` | Mermaid ERD and rendered star schema diagram |
| `warehouse_kpi_dashboard.png` | KPI dashboard produced by the notebook |
| `project-ddl-long.md`, `project-mermaid-diagram.md` | Warehouse DDL and Mermaid diagram source |
| `data/` | The three source CSV files (orders, events, graph edges) |
| `NOTICE.md` | Terms of use |

## About

Project from the Udacity Data Engineering with AWS Nanodegree (Udacity title: Build a Multi-Source E-commerce Analytics Warehouse in Redshift), passed on review. [Certificate](https://www.udacity.com/certificate/e/da1d6ba4-eb32-11f1-bd44-5325a5b03e43). Author: Ayobami Olanrewaju, a finance professional (B.S. Finance, WGU) applying data and AI.
