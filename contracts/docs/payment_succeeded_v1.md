# PaymentSucceeded v1 – Data Contract

**Event name:** `PaymentSucceeded`  
**Domain:** Payments  
**Version:** v1  
**Schema file:** `contracts/events/payments/payment_succeeded_v1.avsc`  
**Owner team:** `payments-platform`  

## Purpose

Emitted when a payment attempt for an order is successfully completed.

## Key Fields (Semantics)

- `event_id`  
  - Globally unique UUID for this payment event.
  - Used for deduplication.

- `event_time`  
  - UTC timestamp when the payment was confirmed as succeeded.

- `payment_id`  
  - Internal identifier for the payment attempt.

- `order_id`  
  - The order that this payment is associated with.
  - Should join to `OrderCreated.order_id`.

- `customer_id`  
  - Customer who made the payment.

- `payment_provider`  
  - E.g. `stripe`, `adyen`, `paypal`.
  - Must come from a controlled list defined by the payments team.

- `payment_method_type`  
  - E.g. `card`, `wallet`, `bank_transfer`.
  - Will be validated in dbt as an enum.

- `card_brand`  
  - E.g. `VISA`, `MASTERCARD`, `AMEX`.
  - Null for non-card methods.

- `currency`  
  - ISO 4217 currency code.

- `amount`  
  - Decimal(18,2).
  - Authorized and captured amount in `currency`.

- `fee_amount`  
  - Decimal(18,2), optional.
  - Provider fee where available.

- `payment_status`  
  - Enum, currently only `SUCCEEDED`.
  - May be extended in future for more granular success states.

- `provider_transaction_id`  
  - The id used by the external provider to identify this transaction.

- `tenant_id`  
  - Optional, for multi-tenant environments.

## Operational Expectations

- Expected rate: ~400 events/sec (may spike to match order volume).
- Freshness:
  - S3 raw within 1 minute.
  - Snowflake Bronze within 3 minutes.
  - Snowflake Silver/Gold within 5–10 minutes.
- Delivery:
  - At-least-once; duplicates possible.
  - Deduplicate using `(event_id)`.

## Governance

- Compatibility mode in schema registry: `BACKWARD` compatible.
- Allowed changes:
  - Adding new **optional** fields.
  - Adding enums to `PaymentStatus`.
- Breaking changes:
  - Renaming fields.
  - Changing types.
  - Removing required fields.
- Breaking changes require:
  - New major version and/or new event name / stream.
