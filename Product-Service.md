# Product Service

Spring Boot **3.5.13** catalogue service (`com.cs4135.group3:product-service`, Java **21**). Package root: `com.cs4135.group3.product_service`. Manages **products**, including **images** (multipart uploads), with **JWT** validation aligned to the shared secret used by `user-service`.

## Runtime

- **Port:** **8082**.
- **Database:** MySQL, schema **`product_service`**. Default JDBC URL targets **`localhost:3307`** (host port mapped for the dedicated product MySQL container in Compose). Flyway migrations; `ddl-auto=validate`.
- **Upload limits:** `spring.servlet.multipart.max-file-size` and `max-request-size` **10MB**.
- **JWT:** `app.jwt.secret` / `JWT_SECRET`, `app.jwt.expiration-ms` / `JWT_EXPIRATION_MS`.
- **Internal API token:** `app.internal-api.token` / `INTERNAL_API_TOKEN` (shared with other services for internal endpoints).

## HTTP API (via gateway) — `/api/products`

| Method | Path | Purpose |
|--------|------|---------|
| GET | `/api/products` | List/search catalogue (public read as implemented) |
| GET | `/api/products/{id}` | Product detail |
| GET | `/api/products/{id}/image` | Product image |
| PUT | `/api/products/{id}/image` | Replace image (multipart) — admin as enforced by service |
| DELETE | `/api/products/{id}/image` | Remove image |
| POST | `/api/products` | Create product |
| PUT | `/api/products/{id}` | Update product |
| DELETE | `/api/products/{id}` | Delete product |

## Internal API — `/internal/products`

Used for **stock** adjustments from other services (protected by internal token / security config):

- `POST /internal/products/stock/deduct`
- `POST /internal/products/stock/add`

## Seeding

- `app.catalog.seed-alcohol.enabled` (default `true`) loads extra alcohol catalogue data from `classpath:db/seed/alcohol_products.sql` after Flyway.

## Docker

- Service **`product-service`** in `docker-compose.yml` connects to **`product-mysql`**, exposes **8082:8082** on the host for direct debugging (browser traffic should still use the gateway).

## Tests

- Under `backend/product-service/src/test/java`: integration tests (e.g. `ProductApiIntegrationTest`), internal controller security tests, and unit tests.