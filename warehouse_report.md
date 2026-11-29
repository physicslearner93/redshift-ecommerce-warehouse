# Data Warehouse Build Report

Generated: 2026-11-28T19:09:56.002240Z  |  ETL run id: 20261128190602

## Schema Overview

Star schema in Amazon Redshift Serverless (database `ecom`), built from three operational sources:
PostgreSQL (orders), Cassandra (clickstream events) and Neo4j (customer and product graph).
Diagram image: `warehouse_star_schema.png`. Data dictionary: `data_dictionary.md`. KPI dashboard: `warehouse_kpi_dashboard.png`.

```mermaid
erDiagram
    dw_dim_date {
      INTEGER date_key PK
      DATE date_actual
      SMALLINT year
      SMALLINT quarter
      SMALLINT month
      SMALLINT day
      SMALLINT week_of_year
      SMALLINT day_of_week
      BOOLEAN is_weekend
    }
    dw_dim_customer {
      BIGINT customer_sk PK
      VARCHAR customer_id
      VARCHAR country
      VARCHAR state
      VARCHAR customer_segment
      BOOLEAN is_logged_in
      TIMESTAMP effective_from
      TIMESTAMP effective_to
      BOOLEAN is_current
    }
    dw_dim_product {
      BIGINT product_sk PK
      VARCHAR product_id
      VARCHAR category
      VARCHAR price_bucket
      DECIMAL current_unit_price_usd
      TIMESTAMP effective_from
      TIMESTAMP effective_to
      BOOLEAN is_current
    }
    dw_dim_campaign {
      BIGINT campaign_sk PK
      VARCHAR campaign
    }
    dw_dim_channel {
      BIGINT channel_sk PK
      VARCHAR channel
    }
    dw_dim_device {
      BIGINT device_sk PK
      VARCHAR device_type
    }
    dw_dim_browser {
      BIGINT browser_sk PK
      VARCHAR browser
    }
    dw_dim_os {
      BIGINT os_sk PK
      VARCHAR os
    }
    dw_dim_referrer {
      BIGINT referrer_sk PK
      VARCHAR referrer
    }
    dw_dim_shipping_method {
      BIGINT shipping_method_sk PK
      VARCHAR shipping_method
    }
    dw_dim_payment_method {
      BIGINT payment_method_sk PK
      VARCHAR payment_method
    }
    dw_dim_ab_variant {
      BIGINT ab_variant_sk PK
      VARCHAR ab_variant
    }
    dw_fact_orders {
      BIGINT order_sk PK
      VARCHAR order_id
      BIGINT customer_sk FK
      INTEGER order_date_key FK
      INTEGER ship_date_key FK
      BIGINT channel_sk FK
      BIGINT device_sk FK
      BIGINT browser_sk FK
      BIGINT campaign_sk FK
      BIGINT payment_method_sk FK
      BIGINT shipping_method_sk FK
      VARCHAR primary_category
      INTEGER num_distinct_items
      DECIMAL subtotal_usd
      DECIMAL discount_rate
      DECIMAL discount_amount_usd
      DECIMAL shipping_cost_usd
      DECIMAL tax_rate
      DECIMAL tax_amount_usd
      DECIMAL order_total_usd
      DECIMAL order_weight_kg
      INTEGER delivery_days
      BOOLEAN on_time_delivery
      BOOLEAN authorization_approved
      BOOLEAN returned
    }
    dw_fact_events {
      BIGINT event_sk PK
      VARCHAR event_id
      BIGINT customer_sk FK
      BIGINT product_sk FK
      INTEGER event_date_key FK
      VARCHAR session_id
      VARCHAR event_type
      BIGINT channel_sk FK
      BIGINT device_sk FK
      BIGINT browser_sk FK
      BIGINT os_sk FK
      BIGINT referrer_sk FK
      BIGINT ab_variant_sk FK
      INTEGER page_depth
      INTEGER latency_ms
      INTEGER dwell_seconds
      DECIMAL cart_value_usd
      DECIMAL discount_rate
      DECIMAL fraud_score
      VARCHAR payment_outcome
      INTEGER sequence_num
      VARCHAR category
      VARCHAR promo_code
    }
    dw_fact_graph_edges {
      BIGINT edge_sk PK
      VARCHAR edge_id
      INTEGER event_date_key FK
      VARCHAR relationship
      BIGINT from_customer_sk FK
      BIGINT to_customer_sk FK
      BIGINT from_product_sk FK
      BIGINT to_product_sk FK
      VARCHAR order_id
      VARCHAR category
      BIGINT campaign_sk FK
      VARCHAR customer_segment
      VARCHAR region
      VARCHAR state
      DECIMAL edge_strength
      VARCHAR price_bucket
      INTEGER prior_interactions
      INTEGER dwell_seconds
      DECIMAL unit_price_usd
      INTEGER quantity
      BOOLEAN returned_flag
      BOOLEAN auth_approved
    }
    dw_dim_customer ||--o{ dw_fact_orders : "customer_sk"
    dw_dim_date ||--o{ dw_fact_orders : "order_date_key"
    dw_dim_date ||--o{ dw_fact_orders : "ship_date_key"
    dw_dim_channel ||--o{ dw_fact_orders : "channel_sk"
    dw_dim_device ||--o{ dw_fact_orders : "device_sk"
    dw_dim_browser ||--o{ dw_fact_orders : "browser_sk"
    dw_dim_campaign ||--o{ dw_fact_orders : "campaign_sk"
    dw_dim_payment_method ||--o{ dw_fact_orders : "payment_method_sk"
    dw_dim_shipping_method ||--o{ dw_fact_orders : "shipping_method_sk"
    dw_dim_customer ||--o{ dw_fact_events : "customer_sk"
    dw_dim_product ||--o{ dw_fact_events : "product_sk"
    dw_dim_date ||--o{ dw_fact_events : "event_date_key"
    dw_dim_channel ||--o{ dw_fact_events : "channel_sk"
    dw_dim_device ||--o{ dw_fact_events : "device_sk"
    dw_dim_browser ||--o{ dw_fact_events : "browser_sk"
    dw_dim_os ||--o{ dw_fact_events : "os_sk"
    dw_dim_referrer ||--o{ dw_fact_events : "referrer_sk"
    dw_dim_ab_variant ||--o{ dw_fact_events : "ab_variant_sk"
    dw_dim_date ||--o{ dw_fact_graph_edges : "event_date_key"
    dw_dim_customer ||--o{ dw_fact_graph_edges : "from_customer_sk"
    dw_dim_customer ||--o{ dw_fact_graph_edges : "to_customer_sk"
    dw_dim_product ||--o{ dw_fact_graph_edges : "from_product_sk"
    dw_dim_product ||--o{ dw_fact_graph_edges : "to_product_sk"
    dw_dim_campaign ||--o{ dw_fact_graph_edges : "campaign_sk"
```

### Staging Tables
| table | rows |
|---|---|
| stg_orders_raw | 2500 |
| stg_events_raw | 2500 |
| stg_edges_raw | 2500 |

### Fact Tables
| table | rows |
|---|---|
| dw_fact_orders | 2500 |
| dw_fact_events | 2500 |
| dw_fact_graph_edges | 2500 |

### Dimension Tables
| table | rows |
|---|---|
| dw_dim_date | 552 |
| dw_dim_customer | 7057 |
| dw_dim_product | 3360 |
| dw_dim_channel | 5 |
| dw_dim_device | 3 |
| dw_dim_browser | 5 |
| dw_dim_shipping_method | 3 |
| dw_dim_payment_method | 5 |
| dw_dim_campaign | 7 |
| dw_dim_os | 5 |
| dw_dim_referrer | 6 |
| dw_dim_ab_variant | 2 |

### Materialized Views
| table | rows |
|---|---|
| dw_mv_daily_revenue | 542 |
| dw_mv_product_performance | 60 |

## Design Rationale

1. **Why star schema?** Analysts ask revenue, customer and product questions that slice a few large facts by shared
   dimensions (date, customer, product, channel). A star keeps those queries to one join level, reuses conformed
   dimensions across all three sources, and lets Redshift broadcast the small dimensions.
2. **Distribution keys.** `dw_fact_orders` and `dw_fact_events` use `DISTKEY(customer_sk)` so per-customer aggregations
   and order-to-event joins stay on one slice; `dw_fact_graph_edges` uses `DISTKEY(to_product_sk)` for product affinity
   analysis; the date and nine lookup dimensions use `DISTSTYLE ALL`, so joins to them never move data (confirmed by
   `DS_DIST_ALL_NONE` in the query plan). Known trade-off: the customer dimension is distributed on `customer_id`, so a
   fact-to-customer join redistributes that dimension; switching it to `customer_sk` would collocate the join.
3. **Sort keys.** Every fact is sorted on its date key, so date range filters skip blocks through zone maps.
   Customer and product dimensions are sorted on their business key to speed up surrogate key lookups during loads.
4. **Materialized views.** `dw_mv_daily_revenue` pre-aggregates orders by day (revenue, orders, AOV, returns) for the most
   common dashboard query. `dw_mv_product_performance` pre-aggregates graph edges by category and relationship.
5. **Conformed IDs and SCD2.** Business IDs are trimmed and upper cased with a type prefix, then mapped once to integer
   surrogate keys. Customer and product dimensions carry `effective_from`, `effective_to` and `is_current` columns.
6. **Operational safety.** Each step logs its row count to `public.etl_run_log`; every load truncates and reloads, so
   the pipeline can be re-run after a failure without creating duplicates.

## Performance Metrics

| query | run1_ms | run2_ms | run3_ms | median_ms |
|---|---|---|---|---|
| base table aggregation | 55.50 | 56.10 | 54.30 | 55.50 |
| materialized view | 44.90 | 45.90 | 45.20 | 45.20 |

At 2,500 orders both queries finish in tens of milliseconds, so the timing gap is small. The materialized view still
removes the GROUP BY scan over the fact table, which is what matters as order volume grows. The stronger evidence is the
query plan: every join to a date or lookup dimension runs as `DS_DIST_ALL_NONE` (no data movement).

Optimization evidence (from the Redshift system catalog, `PG_CLASS` and `PG_TABLE_DEF`):

| table | diststyle | sortkey1 | encoded | tbl_rows |
|---|---|---|---|---|
| dw_dim_ab_variant | ALL | - | 2 | 2 |
| dw_dim_browser | ALL | - | 2 | 5 |
| dw_dim_campaign | ALL | - | 2 | 7 |
| dw_dim_channel | ALL | - | 2 | 5 |
| dw_dim_customer | KEY | customer_id | 9 | 7057 |
| dw_dim_date | ALL | date_key | 7 | 552 |
| dw_dim_device | ALL | - | 2 | 3 |
| dw_dim_os | ALL | - | 2 | 5 |
| dw_dim_payment_method | ALL | - | 2 | 5 |
| dw_dim_product | KEY | product_id | 8 | 3360 |
| dw_dim_referrer | ALL | - | 2 | 6 |
| dw_dim_shipping_method | ALL | - | 2 | 3 |
| dw_fact_events | KEY | event_date_key | 23 | 2500 |
| dw_fact_graph_edges | KEY | event_date_key | 22 | 2500 |
| dw_fact_orders | KEY | order_date_key | 25 | 2500 |
| stg_edges_raw | AUTO(ALL) | - | 20 | 2500 |
| stg_events_raw | AUTO(ALL) | - | 23 | 2500 |
| stg_orders_raw | AUTO(ALL) | - | 23 | 2500 |

## Data Quality Results

| check | result | expected | status |
|---|---|---|---|
| Orders: staging rows = fact rows | 0 | 0 | PASS |
| Events: staging rows = fact rows | 0 | 0 | PASS |
| Edges: staging rows = fact rows | 0 | 0 | PASS |
| Duplicate order_id in fact_orders | 0 | 0 | PASS |
| Duplicate event_id in fact_events | 0 | 0 | PASS |
| Duplicate edge_id in fact_graph_edges | 0 | 0 | PASS |
| Duplicate current customer versions | 0 | 0 | PASS |
| Duplicate current product versions | 0 | 0 | PASS |
| NULL customer_sk in fact_orders | 0 | 0 | PASS |
| NULL customer_sk in fact_events | 0 | 0 | PASS |
| Unresolved product_sk on product events | 0 | 0 | PASS |
| Unresolved graph endpoints (all 4 sides) | 0 | 0 | PASS |
| Non-US customers with a state code | 0 | 0 | PASS |
| NULL dimension keys in fact_orders | 0 | 0 | PASS |
| Order dates missing from dw_dim_date | 0 | 0 | PASS |
| Event dates missing from dw_dim_date | 0 | 0 | PASS |
| Revenue difference staging vs fact (cents) | 0 | 0 | PASS |
| Negative order totals | 0 | 0 | PASS |
| Fraud score outside 0..1 | 0 | 0 | PASS |

## Example Queries and Results

### Monthly revenue trend

```sql
SELECT d.year, d.month, SUM(mv.orders) AS orders, ROUND(SUM(mv.revenue_usd), 2) AS revenue_usd,
       ROUND(SUM(mv.revenue_usd) / SUM(mv.orders), 2) AS avg_order_value,
       ROUND(100.0 * SUM(mv.returned_orders) / SUM(mv.orders), 1) AS return_rate_pct
FROM public.dw_mv_daily_revenue mv JOIN public.dw_dim_date d ON d.date_key = mv.order_date_key
GROUP BY d.year, d.month ORDER BY d.year, d.month;
```

| year | month | orders | revenue_usd | avg_order_value | return_rate_pct |
|---|---|---|---|---|---|
| 2024 | 1 | 152 | 68,896.09 | 453.26 | 13.20 |
| 2024 | 2 | 131 | 62,748.01 | 478.99 | 20.60 |
| 2024 | 3 | 143 | 67,806.11 | 474.17 | 18.20 |
| 2024 | 4 | 177 | 68,588.75 | 387.51 | 19.20 |
| 2024 | 5 | 138 | 53,338.12 | 386.51 | 22.50 |
| 2024 | 6 | 121 | 47,339.48 | 391.24 | 15.70 |
| 2024 | 7 | 125 | 53,161.26 | 425.29 | 14.40 |
| 2024 | 8 | 124 | 44,914.64 | 362.21 | 18.50 |
| 2024 | 9 | 126 | 52,085.23 | 413.37 | 14.30 |
| 2024 | 10 | 149 | 56,372.18 | 378.34 | 10.70 |
| 2024 | 11 | 120 | 39,497.24 | 329.14 | 11.70 |
| 2024 | 12 | 131 | 61,027.37 | 465.86 | 13.70 |

### Revenue by channel and device

```sql
SELECT ch.channel, dv.device_type, COUNT(*) AS orders, ROUND(SUM(f.order_total_usd), 2) AS revenue_usd,
       ROUND(AVG(f.order_total_usd), 2) AS avg_order_value
FROM public.dw_fact_orders f
JOIN public.dw_dim_channel ch ON ch.channel_sk = f.channel_sk
JOIN public.dw_dim_device dv ON dv.device_sk = f.device_sk
GROUP BY ch.channel, dv.device_type ORDER BY revenue_usd DESC LIMIT 10;
```

| channel | device_type | orders | revenue_usd | avg_order_value |
|---|---|---|---|---|
| android_app | tablet | 177 | 78,253.32 | 442.10 |
| ios_app | desktop | 159 | 75,889.12 | 477.29 |
| android_app | mobile | 167 | 73,577.08 | 440.58 |
| ios_app | tablet | 163 | 73,244.82 | 449.35 |
| ios_app | mobile | 176 | 72,285.89 | 410.71 |
| android_app | desktop | 191 | 72,229.64 | 378.16 |
| marketplace | mobile | 167 | 72,157.28 | 432.07 |
| web | mobile | 170 | 69,981.62 | 411.65 |
| web | tablet | 153 | 68,312.32 | 446.48 |
| web | desktop | 177 | 67,702.00 | 382.49 |

### Campaign performance

```sql
SELECT cp.campaign, COUNT(*) AS orders, ROUND(SUM(f.order_total_usd), 2) AS revenue_usd,
       ROUND(AVG(f.discount_rate) * 100, 1) AS avg_discount_pct,
       ROUND(100.0 * SUM(CASE WHEN f.returned THEN 1 ELSE 0 END) / COUNT(*), 1) AS return_rate_pct
FROM public.dw_fact_orders f JOIN public.dw_dim_campaign cp ON cp.campaign_sk = f.campaign_sk
GROUP BY cp.campaign ORDER BY revenue_usd DESC;
```

| campaign | orders | revenue_usd | avg_discount_pct | return_rate_pct |
|---|---|---|---|---|
| Holiday | 597 | 248,679.89 | 12.90 | 16.40 |
| SpringSale | 447 | 200,267.09 | 12.60 | 18.80 |
| No Campaign | 409 | 162,281.90 | 13.20 | 15.90 |
| Loyalty | 263 | 118,877.40 | 13.00 | 14.10 |
| BackToSchool | 292 | 117,062.83 | 13.10 | 18.50 |
| NewArrivals | 238 | 104,257.55 | 12.90 | 15.10 |
| Clearance | 254 | 87,991.03 | 12.90 | 15.00 |

### Clickstream event mix

```sql
SELECT event_type, COUNT(*) AS events, COUNT(DISTINCT session_id) AS sessions,
       COUNT(DISTINCT customer_sk) AS customers, ROUND(AVG(dwell_seconds), 1) AS avg_dwell_s,
       ROUND(100.0 * COUNT(*) / SUM(COUNT(*)) OVER (), 1) AS pct_of_events
FROM public.dw_fact_events GROUP BY event_type ORDER BY events DESC;
```

| event_type | events | sessions | customers | avg_dwell_s | pct_of_events |
|---|---|---|---|---|---|
| product_view | 696 | 696 | 693 | 39 | 27.80 |
| page_view | 641 | 641 | 636 | 38 | 25.60 |
| add_to_cart | 480 | 480 | 479 | 40 | 19.20 |
| checkout_start | 259 | 259 | 259 | 40 | 10.40 |
| payment_attempt | 218 | 218 | 218 | 39 | 8.70 |
| purchase | 155 | 155 | 155 | 40 | 6.20 |
| return_initiated | 51 | 51 | 51 | 32 | 2.00 |

### Product category performance (graph MV)

```sql
SELECT category, SUM(CASE WHEN relationship = 'PURCHASED' THEN units ELSE 0 END) AS units_purchased,
       ROUND(SUM(CASE WHEN relationship = 'PURCHASED' THEN gross_value_usd ELSE 0 END), 2) AS purchased_value_usd,
       SUM(CASE WHEN relationship = 'VIEWED' THEN edges ELSE 0 END) AS views,
       SUM(edges) AS all_edges
FROM public.dw_mv_product_performance GROUP BY category ORDER BY purchased_value_usd DESC;
```

| category | units_purchased | purchased_value_usd | views | all_edges |
|---|---|---|---|---|
| Home | 72 | 14,985.13 | 70 | 250 |
| Sports | 92 | 13,116.19 | 125 | 307 |
| Pets | 91 | 11,420.02 | 65 | 261 |
| Grocery | 64 | 9,663.43 | 91 | 252 |
| Beauty | 52 | 8,344.36 | 93 | 275 |
| Electronics | 57 | 8,119.56 | 69 | 225 |
| Toys | 53 | 7,722.47 | 86 | 250 |
| Apparel | 60 | 7,243.72 | 88 | 253 |
| Books | 68 | 7,124.15 | 69 | 207 |
| Automotive | 49 | 4,790.99 | 74 | 220 |

## Analytics Capabilities

- Revenue analysis: daily, monthly and channel/device/campaign revenue, average order value and return rate.
- Customer behaviour: clickstream event mix by type (share of events, dwell time) and engagement per customer, joined to orders through `customer_sk`. Each session in this sample holds one event, so a step-by-step session funnel is not meaningful here.
- Product performance: views, carts and purchases per product and category from the graph, with price buckets and edge strength.
- Operations: delivery days, on-time delivery and payment authorisation rates by shipping and payment method.
