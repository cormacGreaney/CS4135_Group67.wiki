# RabbitMQ

**RabbitMQ 3** with the **management plugin** provides **asynchronous messaging** between **`order-service`** and **`payment-service`**. Both services use **Spring AMQP**, a **topic exchange**, JSON message conversion, and durable queues.

## Docker Compose

- **Service name:** `rabbitmq`
- **Image:** `rabbitmq:3-management-alpine`
- **AMQP port:** **5672** (host and container)
- **Management UI:** **15672** (default credentials in Compose: **`app` / `app`**, from `RABBITMQ_USER` / `RABBITMQ_PASS` with those defaults)
- **Health:** `rabbitmq-diagnostics ping` with retries; order and payment services wait until RabbitMQ is healthy.

## Topology (as implemented in code)

Constants are shared conceptually between services (`MessagingConstants` in each project):

| Constant / concept | Value |
|--------------------|--------|
| Topic exchange | **`ecommerce.topic`** (durable) |
| Routing key: order created | **`order.created`** |
| Routing key: payment completed | **`payment.completed`** |
| Payment service queue (consumes orders) | **`q.payment.order.created`** |
| Order service queue (consumes payments) | **`q.order.payment.completed`** |

## Message flow

1. **order-service** publishes to **`ecommerce.topic`** with routing key **`order.created`** when an order is created (see `OrderCreatedRabbitPublisher`).
2. **payment-service** consumes from **`q.payment.order.created`**, bound to **`order.created`** (`OrderCreatedListener`).
3. **payment-service** publishes **`payment.completed`** on the same exchange (`PaymentCompletedPublisher`).
4. **order-service** consumes **`payment.completed`** on **`q.order.payment.completed`** (`PaymentCompletedListener`) and updates order status.

## Application configuration

- **order-service** and **payment-service** use `spring.rabbitmq.host` (in Docker: hostname **`rabbitmq`**), port **5672**, and credentials from `SPRING_RABBITMQ_USERNAME` / `SPRING_RABBITMQ_PASSWORD`.

## Optional synchronous fallback

**payment-service** can call **order-service** over HTTP at **`ORDER_SERVICE_BASE_URL`** with **`INTERNAL_API_TOKEN`** for internal payment-result updates in addition to or alongside messaging, depending on implementation paths.

## Why RabbitMQ is here

It decouples **order creation** (fast HTTP response) from **payment simulation** and allows the payment consumer to scale or restart without blocking the order API, in line with an event-driven integration between bounded services.