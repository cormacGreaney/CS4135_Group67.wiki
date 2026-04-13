# User Service

Spring Boot **3.5.13** service (`com.cs4135.group3:user-service`, Java **21**) for **authentication**, **JWT issuance**, and **user profile** APIs. Package root: `com.cs4135.group3.user_service`.

## Runtime

- **Port:** **8081** (`server.port`).
- **Database:** PostgreSQL, database name **`user_service`** (Flyway owns schema; Hibernate `ddl-auto=validate`).
- **Security:** Spring Security with **stateless JWT** (no default form user; `UserDetailsServiceAutoConfiguration` excluded). `BCryptPasswordEncoder` for passwords.
- **JWT:** HS256 using `app.jwt.secret` (override with `JWT_SECRET`); `app.jwt.expiration-ms` (default 86400000 ms).

## HTTP API (public contract via gateway)

Base paths as seen through the gateway:

### `POST /api/auth/register`

Register a new user (typically **CUSTOMER** role).

### `POST /api/auth/login`

Login; response includes a **Bearer** JWT and expiry.

### `GET /api/users/me`

Current user (requires `Authorization: Bearer …`).

### `PUT /api/users/me/password`

Change password for the authenticated user.

## Behaviour and data loading

- **Flyway:** migrations under `classpath:db/migration`.
- **Demo customers:** `app.users.seed.enabled` (default `true`) seeds demo accounts with password from `USERS_SEED_DEMO_PASSWORD` (default `password12`).
- **Bootstrap admin:** if both `BOOTSTRAP_ADMIN_EMAIL` and `BOOTSTRAP_ADMIN_PASSWORD` (8+ characters) are set, an **ADMINISTRATOR** is created when that email is not yet registered. Docker Compose sets these to `admin@example.com` / `adminadmin12`.

## Observability

- **Spring Boot Actuator:** health exposed (`management.endpoints.web.exposure.include=health`), suitable for liveness/readiness-style checks.

## Configuration files

- `backend/user-service/src/main/resources/application.properties`
- Docker: `user-service` service in `docker-compose.yml` (PostgreSQL host `postgres`, no host port for the app—only reachable via gateway or internal network).

## Tests

- Integration tests use **Testcontainers** (PostgreSQL). Run `mvn test` in `backend/user-service` with Docker available.