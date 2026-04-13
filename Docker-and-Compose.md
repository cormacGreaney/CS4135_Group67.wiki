# Docker and Compose

The repository root **`docker-compose.yml`** defines the **full local stack**: RabbitMQ, two PostgreSQL instances, two MySQL instances, four Spring Boot services, the API gateway, and the Vite frontend. The root **`package.json`** wraps Compose: `npm run dev` runs `docker compose up --build`; `npm run dev:detached` adds `-d`; `npm run down` stops; `npm run reset` destroys volumes and rebuilds from scratch.

## Service list (application order)

| Compose service | Build context | Host ports (typical) |
|-----------------|---------------|----------------------|
| `rabbitmq` | Image only | 5672, 15672 |
| `postgres` | Image only | 5432 |
| `payment-postgres` | Image only | 5433 |
| `user-service` | `./backend/user-service` | none (internal8081) |
| `order-mysql` | Image only | 3306 |
| `product-mysql` | Image only | 3307 |
| `product-service` | `./backend/product-service` | 8082 |
| `order-service` | `./backend/order-service` | 8085 |
| `payment-service` | `./backend/payment-service` | 8084 |
| `api-gateway` | `./backend/api-gateway` | 8080 |
| `frontend` | `./frontend` | 5173 |

## Environment variables (not exhaustive)

- **`JWT_SECRET`** — shared HS256 secret across services (Compose default is a 64-hex dev value; change for real deployments).
- **`BOOTSTRAP_ADMIN_EMAIL` / `BOOTSTRAP_ADMIN_PASSWORD`** — first admin user in `user-service` (defaults: `admin@example.com` / `adminadmin12`).
- **`RABBITMQ_USER` / `RABBITMQ_PASS`** — broker credentials (default `app` / `app`).
- **`INTERNAL_API_TOKEN`** — shared token for internal HTTP calls between order and payment services (default `dev-internal-token`).
- **Gateway:** `USER_SERVICE_URL`, `ORDER_SERVICE_URL`, `PRODUCT_SERVICE_URL`, `PAYMENT_SERVICE_URL` — set to `http://<compose-service-name>:<port>`.

## Dependency graph (simplified)

- `user-service` → healthy `postgres`
- `product-service` → healthy `product-mysql`
- `order-service` → healthy `order-mysql`, healthy `rabbitmq`, `product-service` started
- `payment-service` → healthy `payment-postgres`, healthy `rabbitmq`, `order-service` started
- `api-gateway` → all four backends started
- `frontend` → `api-gateway`

## CI

- **`.github/workflows/ci.yml`** on push/PR to **`main`**: validates `docker compose config` and builds all images with BuildKit.

## CD

- **`.github/workflows/cd.yml`** (on push to `main`) builds and pushes images to **GitHub Container Registry** (`ghcr.io`) for stack components as defined in that workflow.