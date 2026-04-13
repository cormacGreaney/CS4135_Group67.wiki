# Order Service

Spring Boot **3.5.13** service (`com.cs4135.group3:order-service`; note `spring.application.name=order-Service`). Java **21**. Package root: `com.cs4135.group3.order_service`. Owns **orders**, **line items**, and **cart-style** operations, integrates with **RabbitMQ** for async handoff to payment, and can call **product-service** over HTTP for validation or stock.

## Runtime

- **Port:** **8085** (`SERVER_PORT` / `server.port`).
- **Database:** MySQL **`order_service`**. Flyway migrations; `ddl-auto=validate`.
- **RabbitMQ:** `spring.rabbitmq.host|port|username|password` (defaults: localhost **5672**, user/pass **app**).
- **JWT:** `app.jwt.secret`, `app.jwt.expiration-ms`.
- **Internal token:** `app.internal-api.token` / `INTERNAL_API_TOKEN` (payment-service calls internal order endpoints with this).
- **Product HTTP:** `app.product-service.base-url` / `PRODUCT_SERVICE_BASE_URL` (Compose: `http://product-service:8082`).

## HTTP API (via gateway) — `/api/order`

| Method | Path | Purpose |
|--------|------|---------|
| POST | `/api/order` | Create order |
| GET | `/api/order` | List orders (context-dependent) |
| GET | `/api/order/allOrders` | Admin-style list |
| GET | `/api/order/orderBy/{status}` | Filter by status |
| GET | `/api/order/user/{userId}` | Orders for user |
| GET | `/api/order/{id}` | Order by id |
| PUT | `/api/order/{orderId}/status` | Update status |
| PUT | `/api/order/{orderId}/cancel` | Cancel |
| POST | `/api/order/{orderId}/items` | Add line item |
| DELETE | `/api/order/{orderId}/items/{itemId}` | Remove line |
| PUT | `/api/order/{orderId}/items/{itemId}/increase` | Quantity +1 |
| PUT | `/api/order/{orderId}/items/{itemId}/decrease` | Quantity −1 |

## Internal API — `/internal/orders`

- `POST /internal/orders/{orderId}/payment-result` — callback from **payment-service** to record payment outcome (secured with shared internal token).

## Messaging

- After an order is created, **order-service** publishes to RabbitMQ (topic exchange **`ecommerce.topic`**, routing key **`order.created`**). See wiki page **RabbitMQ** for queue names.
- **order-service** consumes **`payment.completed`** messages from queue **`q.order.payment.completed`** and updates order state accordingly.

## Seeding

- `app.orders.seed.enabled` (default `true`); `app.orders.seed.demo-user-id` (default **1**) ties demo orders to a user id.

## Docker

- **`order-service`** depends on **`order-mysql`**, **RabbitMQ**, and **`product-service`**. Publishes **8085:8085**.

## Tests

- Integration and smoke tests under `backend/order-service/src/test/java`, including **RabbitMQ Testcontainers** where applicable and security tests for internal endpoints.