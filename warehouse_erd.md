# Warehouse ERD (generated from project-ddl-long.md)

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

# Data Flow

```mermaid
flowchart LR
    A[ecom_orders_postgres.csv] -->|psycopg2 execute_values| PG[(PostgreSQL raw.orders)]
    B[ecom_events_cassandra.csv] -->|execute_concurrent| CS[(Cassandra events_by_customer)]
    C[ecom_graph_edges_neo4j.csv] -->|Cypher UNWIND MERGE| N4[(Neo4j nodes and relationships)]
    PG -->|SQLAlchemy read_sql| T[pandas transform: conform IDs, clean categories, derive date keys]
    CS -->|SELECT dict rows| T
    N4 -->|MATCH a-r-b| T
    T -->|Redshift Data API batch INSERT| S[(stg_orders_raw / stg_events_raw / stg_edges_raw)]
    S -->|INSERT SELECT| D[(dw_dim_* dimensions)]
    S -->|INSERT SELECT with surrogate key lookups| F[(dw_fact_orders / dw_fact_events / dw_fact_graph_edges)]
    D --> F
    F --> MV[(dw_mv_daily_revenue / dw_mv_product_performance)]
    MV --> R[Validation, analytics, report]
```
