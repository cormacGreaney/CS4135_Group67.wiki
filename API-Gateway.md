# API Gateway

The API gateway is a **Spring Boot** application using **Spring Cloud Gateway** (`spring-cloud.version` **2025.0.0**, parent Spring Boot **3.5.13**, Java **21**). Maven artifact: `com.cs4135.group3:api-gateway`. It is the **only** HTTP entry point intended for the browser: the React app calls `http://localhost:8080` (or the host-mapped gateway port in your environment), not individual service ports.

## Responsibilities

- **Path-based routing** to four backend services using environment-specific base URLs.
- **CORS** for the Vite dev server: origin `http://localhost:5173`, methods GET/POST/PUT/DELETE/OPTIONS, all headers, credentials allowed.

## Configuration

- Main config: `backend/api-gateway/src/main/resources/application.yml`.
- Server port: **8080** (`server.port`).
- Downstream URLs (defaults are for local dev; Docker Compose overrides these):

| Environment variable | Default | Routed paths |
|----------------------|---------|--------------|
| `USER_SERVICE_URL` | `http://localhost:8081` | `/api/auth/**`, `/api/users/**` |
| `PRODUCT_SERVICE_URL` | `http://localhost:8082` | `/api/products/**` |
| `ORDER_SERVICE_URL` | `http://localhost:8085` | `/api/order/**` |
| `PAYMENT_SERVICE_URL` | `http://localhost:8084` | `/api/payments/**` |

Routing is declarative: each route has an `id`, `uri`, and `Path=` predicate. There is no service-discovery client in this project; URIs are **explicit HTTP bases** (in Docker, these point at Compose service names such as `http://user-service:8081`).

## What the gateway does not do

- It does **not** issue or validate JWTs; services enforce security on their own routes.
- Internal-only paths such as `/internal/**` are **not** exposed as separate gateway routes in `application.yml`; those are used for service-to-service calls on the Docker network (or localhost when developing).

## Run and test

- **Docker:** the `api-gateway` service in `docker-compose.yml` builds from `./backend/api-gateway`, publishes **8080:8080**, and depends on all four application services.
- **Local:** run after backends are up, with env vars or defaults matching their ports.
- Tests live under `backend/api-gateway/src/test/java/`.