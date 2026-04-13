# Database - PostgreSQL (Payment Service)

Dedicated PostgreSQL instance for **`payment-service`**, separate from the user database. This keeps payment persistence isolated from identity data.

## Identity in Docker Compose

- **Service name:** `payment-postgres`
- **Image:** `postgres:16-alpine`
- **Host port:** **5433** → container **5432** (avoids clashing with user PostgreSQL on 5432)
- **Credentials:** `postgres` / `postgres`
- **Database name:** **`payment_service`** (`POSTGRES_DB`)

## JDBC URL used by the application

- **Inside Compose:** `jdbc:postgresql://payment-postgres:5432/payment_service`.
- **Local default** in `application.properties`: `jdbc:postgresql://localhost:5432/payment_service` (matches a local Postgres on standard port; use5433 on the host when connecting a desktop client to the payment container).

## Schema management

- **Flyway** in `payment-service` applies `backend/payment-service/src/main/resources/db/migration`.
- **Hibernate:** `ddl-auto=validate`.

## Health and startup

- `pg_isready` healthcheck; `payment-service` waits for this database before starting.

## Data scope

- Payment entities and related rows only—no shared foreign keys to MySQL order/product databases; cross-service links use identifiers (e.g. order id) at the application level.