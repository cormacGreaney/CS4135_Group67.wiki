# Database - PostgreSQL (User Service)

This database backs **`user-service`** only (**database-per-service**). Schema is created and versioned by **Flyway** inside the user-service application; Hibernate validates mappings against existing tables.

## Identity in Docker Compose

- **Service name:** `postgres`
- **Image:** `postgres:16-alpine`
- **Host port:** **5432** → container5432
- **Superuser:** `postgres` / `postgres`
- **Created database:** **`user_service`** (`POSTGRES_DB`)

## JDBC URL used by the application

- **Inside Compose:** `jdbc:postgresql://postgres:5432/user_service` (set via `SPRING_DATASOURCE_URL` on `user-service`).
- **Local dev outside Compose:** default in `application.properties` is `jdbc:postgresql://localhost:5432/user_service` with the same credentials unless overridden.

## What lives here

- User accounts: email, password hash, role, timestamps, and related columns as defined in Flyway migrations under `backend/user-service/src/main/resources/db/migration`.
- No product, order, or payment tables—those belong to other databases.

## Health

- Compose defines `pg_isready` health checks; `user-service` waits for `postgres` to be healthy before starting.

## Volumes

- Anonymous Docker volume for Postgres data is implied by the default Postgres image usage (no named volume in `docker-compose.yml` for `postgres`, so data is ephemeral per `docker compose down` unless you add a volume).