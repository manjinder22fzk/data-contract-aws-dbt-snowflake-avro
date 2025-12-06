# OrderCreated v1 – Data Contract

**Event name:** `OrderCreated`  
**Domain:** Orders  
**Version:** v1  
**Schema file:** `contracts/events/orders/order_created_v1.avsc`  
**Owner team:** `checkout-platform`  

## Purpose

Emitted when a customer successfully places an order in the checkout system.

## Key Fields (Semantics)

- `event_id`  
  - Globally unique UUID for this event.
  - Used for deduplication in downstream pipelines.

- `event_time`  
  - UTC timestamp when the event was produced.
  - Used for time-based aggregations and ordering.

- `order_id`  
  - Business identifier for the order.
  - Stable across all Order events (created, updated, cancelled).

- `customer_id`  
  - Internal customer identifier.
  - Joins to `dim_customer.customer_id` in the warehouse.

- `currency`  
  - ISO 4217 currency code (e.g., `USD`, `CAD`).

- `amount_gross`  
  - Decimal(18,2).
  - Total order amount **including tax and discounts**.

- `amount_net`  
  - Decimal(18,2), optional.
  - Net amount excluding tax; may be null if not calculated for some regions.

- `items`  
  - Array of line items:
    - `sku`: stock keeping unit.
    - `name`: human-readable product name.
    - `unit_price`: unit price (decimal).
    - `quantity`: integer > 0.

- `order_created_at`  
  - UTC timestamp when the order row was created in the source database.

- `tenant_id`  
  - Optional multi-tenant/account identifier.

- `country_code`  
  - ISO 3166-1 alpha-2 (e.g., `US`, `CA`).

## Operational Expectations

- Expected rate: ~500 events/sec (peak up to 2000).
- Freshness:
  - S3 raw within 1 minute.
  - Snowflake Bronze within 3 minutes.
  - Snowflake Silver/Gold within 5–10 minutes.
- Delivery:
  - At-least-once; duplicates are possible.
  - Consumers must deduplicate using `(event_id)`.

## Governance

- Compatibility mode in schema registry: `BACKWARD` compatible.
- Allowed changes:
  - Adding new **optional** fields.
  - Adding fields with defaults.
- Breaking changes:
  - Renaming fields.
  - Changing types.
  - Removing required fields.
- Breaking changes require:
  - New major version (e.g., `OrderCreated` v2) and/or
  - New stream/topic (e.g. `order_created_v2`).
