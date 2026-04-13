# Payment Service

Spring Boot **3.5.13** service (`com.cs4135.group3:payment-service`, Java **21**). Package root: `com.cs4135.group3.payment_service`. Implements **simulated payments**, persists payment records in PostgreSQL, consumes **order-created** events from RabbitMQ, and notifies **order-service** of results (events plus HTTP callback).

## Runtime

- **Port:** **8084**.
- **Database:** PostgreSQL database **`payment_service`**. Local default JDBC uses **`localhost:5432`**; in Docker the DB runs in a separate container mapped to host **5433** for `payment_service`.
- **Flyway:** `classpath:db/migration`; `ddl-auto=validate`.
- **JWT:** `app.jwt.secret`, `app.jwt.expiration-ms`.
- **RabbitMQ:** same property pattern as order-service.
- **Order HTTP:** `app.order-service.base-url` / `ORDER_SERVICE_BASE_URL` (Compose: `http://order-service:8085`).
- **Internal token:** `app.internal-api.token` / `INTERNAL_API_TOKEN` (must match order-service).

## Behaviour flags

- `app.payment.auto-from-order-created` (`AUTO_PAY_FROM_ORDER_CREATED`, default **false**): when false, orders can stay **pending** until an explicit checkout call from the API.

## HTTP API (via gateway) — `/api/payments`

| Method | Path | Purpose |
|--------|------|---------|
| POST | `/api/payments` | Create payment record / flow as implemented |
| POST | `/api/payments/checkout-card` | Card-style checkout simulation |
| GET | `/api/payments/{id}` | Payment by id |
| GET | `/api/payments/order/{orderId}` | Payments for an order |

## Messaging

- Listens on queue **`q.payment.order.created`** for **`order.created`** routing key on exchange **`ecommerce.topic`**.
- Publishes **`payment.completed`** on the same exchange for order-service to consume.

## Seeding

- `app.payments.seed.enabled` / `PAYMENTS_SEED_ENABLED` (default **true**); optional SQL seed `classpath:db/seed/demo_payments.sql` after Flyway.

## Docker

- **`payment-service`** depends on **`payment-postgres`**, **RabbitMQ**, and **`order-service`**. Ports **8084:8084**.

## Tests

- Tests under `backend/payment-service/src/test/java` (integration tests for seeded/demo payment flows, JWT test helpers).