# Data Dictionary

**public.stg_orders_raw**: Landing table for orders extracted from PostgreSQL. Distribution AUTO, sort key -.

| Column | Type | Key | Description |
|---|---|---|---|
| order_id | VARCHAR(32) |  | order id |
| customer_id | VARCHAR(32) |  | customer id |
| order_datetime | TIMESTAMP |  | order datetime |
| ship_datetime | TIMESTAMP |  | ship datetime |
| channel | VARCHAR(32) |  | channel |
| device_type | VARCHAR(16) |  | device type |
| browser | VARCHAR(16) |  | browser |
| country | VARCHAR(8) |  | country |
| state | VARCHAR(8) |  | state |
| payment_method | VARCHAR(16) |  | payment method |
| campaign | VARCHAR(32) |  | campaign |
| primary_category | VARCHAR(32) |  | primary category |
| num_distinct_items | INTEGER |  | num distinct items |
| subtotal_usd | DECIMAL(12,2) |  | subtotal usd |
| discount_rate | DECIMAL(5,3) |  | discount rate |
| discount_amount_usd | DECIMAL(12,2) |  | discount amount usd |
| shipping_method | VARCHAR(16) |  | shipping method |
| shipping_cost_usd | DECIMAL(12,2) |  | shipping cost usd |
| tax_rate | DECIMAL(6,4) |  | tax rate |
| tax_amount_usd | DECIMAL(12,2) |  | tax amount usd |
| order_total_usd | DECIMAL(12,2) |  | Subtotal - discount + shipping + tax |
| order_weight_kg | DECIMAL(10,2) |  | order weight kg |
| delivery_days | INTEGER |  | delivery days |
| on_time_delivery | BOOLEAN |  | on time delivery |
| authorization_approved | BOOLEAN |  | authorization approved |
| returned | BOOLEAN |  | returned |

**public.stg_events_raw**: Landing table for clickstream events extracted from Cassandra. Distribution AUTO, sort key -.

| Column | Type | Key | Description |
|---|---|---|---|
| event_id | VARCHAR(32) |  | event id |
| customer_id | VARCHAR(32) |  | customer id |
| session_id | VARCHAR(32) |  | session id |
| event_type | VARCHAR(32) |  | event type |
| event_ts | TIMESTAMP |  | event ts |
| device_type | VARCHAR(16) |  | device type |
| browser | VARCHAR(16) |  | browser |
| os | VARCHAR(16) |  | os |
| referrer | VARCHAR(32) |  | referrer |
| country | VARCHAR(8) |  | country |
| state | VARCHAR(8) |  | state |
| ab_variant | VARCHAR(4) |  | ab variant |
| is_logged_in | BOOLEAN |  | is logged in |
| page_depth | INTEGER |  | page depth |
| latency_ms | INTEGER |  | latency ms |
| dwell_seconds | INTEGER |  | dwell seconds |
| cart_value_usd | DECIMAL(12,2) |  | cart value usd |
| discount_rate | DECIMAL(5,3) |  | discount rate |
| fraud_score | DECIMAL(6,3) |  | Fraud model score (0 to 1) |
| payment_outcome | VARCHAR(16) |  | payment outcome |
| sequence_num | INTEGER |  | sequence num |
| product_id | VARCHAR(32) |  | product id |
| category | VARCHAR(32) |  | category |
| promo_code | VARCHAR(32) |  | promo code |

**public.stg_edges_raw**: Landing table for relationship edges extracted from Neo4j. Distribution AUTO, sort key -.

| Column | Type | Key | Description |
|---|---|---|---|
| edge_id | VARCHAR(32) |  | edge id |
| from_node_id | VARCHAR(32) |  | from node id |
| from_node_type | VARCHAR(16) |  | from node type |
| to_node_id | VARCHAR(32) |  | to node id |
| to_node_type | VARCHAR(16) |  | to node type |
| relationship | VARCHAR(32) |  | relationship |
| timestamp | TIMESTAMP |  | timestamp |
| order_id | VARCHAR(32) |  | order id |
| category | VARCHAR(32) |  | category |
| customer_segment | VARCHAR(16) |  | customer segment |
| edge_strength | DECIMAL(6,3) |  | Model score for the relationship strength (0 to 1) |
| price_bucket | VARCHAR(16) |  | price bucket |
| region | VARCHAR(16) |  | region |
| state | VARCHAR(8) |  | state |
| campaign | VARCHAR(32) |  | campaign |
| same_household | BOOLEAN |  | same household |
| prior_interactions | INTEGER |  | prior interactions |
| dwell_seconds | INTEGER |  | dwell seconds |
| product_id | VARCHAR(32) |  | product id |
| unit_price_usd | DECIMAL(12,2) |  | unit price usd |
| quantity | INTEGER |  | quantity |
| returned_flag | BOOLEAN |  | returned flag |
| auth_approved | BOOLEAN |  | auth approved |

**public.dw_dim_date**: Calendar dimension, one row per day seen in any source. Distribution ALL, sort key date_key.

| Column | Type | Key | Description |
|---|---|---|---|
| date_key | INTEGER | PK | Calendar day as yyyymmdd |
| date_actual | DATE |  | date actual |
| year | SMALLINT |  | year |
| quarter | SMALLINT |  | quarter |
| month | SMALLINT |  | month |
| day | SMALLINT |  | day |
| week_of_year | SMALLINT |  | week of year |
| day_of_week | SMALLINT |  | day of week |
| is_weekend | BOOLEAN |  | is weekend |

**public.dw_dim_customer**: Conformed customer dimension across orders, events and graph (SCD2 ready). Distribution KEY (customer_id), sort key customer_id.

| Column | Type | Key | Description |
|---|---|---|---|
| customer_sk | BIGINT | PK | Surrogate key of the customer |
| customer_id | VARCHAR(32) |  | customer id |
| country | VARCHAR(8) |  | country |
| state | VARCHAR(8) |  | state |
| customer_segment | VARCHAR(16) |  | customer segment |
| is_logged_in | BOOLEAN |  | is logged in |
| effective_from | TIMESTAMP |  | Version valid from |
| effective_to | TIMESTAMP |  | Version valid to (9999-12-31 = open) |
| is_current | BOOLEAN |  | TRUE for the active version |

**public.dw_dim_product**: Conformed product dimension across events and graph (SCD2 ready). Distribution KEY (product_id), sort key product_id.

| Column | Type | Key | Description |
|---|---|---|---|
| product_sk | BIGINT | PK | Surrogate key of the product |
| product_id | VARCHAR(32) |  | product id |
| category | VARCHAR(32) |  | category |
| price_bucket | VARCHAR(16) |  | price bucket |
| current_unit_price_usd | DECIMAL(12,2) |  | current unit price usd |
| effective_from | TIMESTAMP |  | Version valid from |
| effective_to | TIMESTAMP |  | Version valid to (9999-12-31 = open) |
| is_current | BOOLEAN |  | TRUE for the active version |

**public.dw_dim_campaign**: Marketing campaign lookup (orders and graph edges). Distribution ALL, sort key -.

| Column | Type | Key | Description |
|---|---|---|---|
| campaign_sk | BIGINT | PK | Surrogate key |
| campaign | VARCHAR(32) |  | campaign |

**public.dw_dim_channel**: Order channel lookup (web, mobile_web, apps). Distribution ALL, sort key -.

| Column | Type | Key | Description |
|---|---|---|---|
| channel_sk | BIGINT | PK | Surrogate key |
| channel | VARCHAR(32) |  | channel |

**public.dw_dim_device**: Device type lookup (orders and events). Distribution ALL, sort key -.

| Column | Type | Key | Description |
|---|---|---|---|
| device_sk | BIGINT | PK | Surrogate key |
| device_type | VARCHAR(16) |  | device type |

**public.dw_dim_browser**: Browser lookup (orders and events). Distribution ALL, sort key -.

| Column | Type | Key | Description |
|---|---|---|---|
| browser_sk | BIGINT | PK | Surrogate key |
| browser | VARCHAR(16) |  | browser |

**public.dw_dim_os**: Operating system lookup (events). Distribution ALL, sort key -.

| Column | Type | Key | Description |
|---|---|---|---|
| os_sk | BIGINT | PK | Surrogate key |
| os | VARCHAR(16) |  | os |

**public.dw_dim_referrer**: Traffic referrer lookup (events). Distribution ALL, sort key -.

| Column | Type | Key | Description |
|---|---|---|---|
| referrer_sk | BIGINT | PK | Surrogate key |
| referrer | VARCHAR(32) |  | referrer |

**public.dw_dim_shipping_method**: Shipping method lookup (orders). Distribution ALL, sort key -.

| Column | Type | Key | Description |
|---|---|---|---|
| shipping_method_sk | BIGINT | PK | Surrogate key |
| shipping_method | VARCHAR(16) |  | shipping method |

**public.dw_dim_payment_method**: Payment method lookup (orders). Distribution ALL, sort key -.

| Column | Type | Key | Description |
|---|---|---|---|
| payment_method_sk | BIGINT | PK | Surrogate key |
| payment_method | VARCHAR(16) |  | payment method |

**public.dw_dim_ab_variant**: A/B test variant lookup (events). Distribution ALL, sort key -.

| Column | Type | Key | Description |
|---|---|---|---|
| ab_variant_sk | BIGINT | PK | Surrogate key |
| ab_variant | VARCHAR(4) |  | ab variant |

**public.dw_fact_orders**: Order fact. Grain: one row per order_id. Distribution KEY (customer_sk), sort key order_date_key.

| Column | Type | Key | Description |
|---|---|---|---|
| order_sk | BIGINT | PK | Surrogate key |
| order_id | VARCHAR(32) |  | order id |
| customer_sk | BIGINT | FK | Surrogate key of the customer |
| order_date_key | INTEGER | FK | Order date as yyyymmdd |
| ship_date_key | INTEGER | FK | Ship date as yyyymmdd |
| channel_sk | BIGINT | FK | channel sk |
| device_sk | BIGINT | FK | device sk |
| browser_sk | BIGINT | FK | browser sk |
| campaign_sk | BIGINT | FK | campaign sk |
| payment_method_sk | BIGINT | FK | payment method sk |
| shipping_method_sk | BIGINT | FK | shipping method sk |
| primary_category | VARCHAR(32) |  | primary category |
| num_distinct_items | INTEGER |  | num distinct items |
| subtotal_usd | DECIMAL(12,2) |  | subtotal usd |
| discount_rate | DECIMAL(5,3) |  | discount rate |
| discount_amount_usd | DECIMAL(12,2) |  | discount amount usd |
| shipping_cost_usd | DECIMAL(12,2) |  | shipping cost usd |
| tax_rate | DECIMAL(6,4) |  | tax rate |
| tax_amount_usd | DECIMAL(12,2) |  | tax amount usd |
| order_total_usd | DECIMAL(12,2) |  | Subtotal - discount + shipping + tax |
| order_weight_kg | DECIMAL(10,2) |  | order weight kg |
| delivery_days | INTEGER |  | delivery days |
| on_time_delivery | BOOLEAN |  | on time delivery |
| authorization_approved | BOOLEAN |  | authorization approved |
| returned | BOOLEAN |  | returned |

**public.dw_fact_events**: Clickstream fact. Grain: one row per event_id. Distribution KEY (customer_sk), sort key event_date_key.

| Column | Type | Key | Description |
|---|---|---|---|
| event_sk | BIGINT | PK | Surrogate key |
| event_id | VARCHAR(32) |  | event id |
| customer_sk | BIGINT | FK | Surrogate key of the customer |
| product_sk | BIGINT | FK | Surrogate key of the product |
| event_date_key | INTEGER | FK | Event date as yyyymmdd |
| session_id | VARCHAR(32) |  | session id |
| event_type | VARCHAR(32) |  | event type |
| channel_sk | BIGINT | FK | channel sk |
| device_sk | BIGINT | FK | device sk |
| browser_sk | BIGINT | FK | browser sk |
| os_sk | BIGINT | FK | os sk |
| referrer_sk | BIGINT | FK | referrer sk |
| ab_variant_sk | BIGINT | FK | ab variant sk |
| page_depth | INTEGER |  | page depth |
| latency_ms | INTEGER |  | latency ms |
| dwell_seconds | INTEGER |  | dwell seconds |
| cart_value_usd | DECIMAL(12,2) |  | cart value usd |
| discount_rate | DECIMAL(5,3) |  | discount rate |
| fraud_score | DECIMAL(6,3) |  | Fraud model score (0 to 1) |
| payment_outcome | VARCHAR(16) |  | payment outcome |
| sequence_num | INTEGER |  | sequence num |
| category | VARCHAR(32) |  | category |
| promo_code | VARCHAR(32) |  | promo code |

**public.dw_fact_graph_edges**: Graph relationship fact. Grain: one row per edge_id. Distribution KEY (to_product_sk), sort key event_date_key.

| Column | Type | Key | Description |
|---|---|---|---|
| edge_sk | BIGINT | PK | Surrogate key |
| edge_id | VARCHAR(32) |  | edge id |
| event_date_key | INTEGER | FK | Event date as yyyymmdd |
| relationship | VARCHAR(32) |  | relationship |
| from_customer_sk | BIGINT | FK | Customer at the start of the edge |
| to_customer_sk | BIGINT | FK | Customer at the end of the edge |
| from_product_sk | BIGINT | FK | Product at the start of the edge |
| to_product_sk | BIGINT | FK | Product at the end of the edge |
| order_id | VARCHAR(32) |  | order id |
| category | VARCHAR(32) |  | category |
| campaign_sk | BIGINT | FK | campaign sk |
| customer_segment | VARCHAR(16) |  | customer segment |
| region | VARCHAR(16) |  | region |
| state | VARCHAR(8) |  | state |
| edge_strength | DECIMAL(6,3) |  | Model score for the relationship strength (0 to 1) |
| price_bucket | VARCHAR(16) |  | price bucket |
| prior_interactions | INTEGER |  | prior interactions |
| dwell_seconds | INTEGER |  | dwell seconds |
| unit_price_usd | DECIMAL(12,2) |  | unit price usd |
| quantity | INTEGER |  | quantity |
| returned_flag | BOOLEAN |  | returned flag |
| auth_approved | BOOLEAN |  | auth approved |