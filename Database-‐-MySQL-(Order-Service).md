# Database - MySQL (Order Service)

MySQL **8.3.0** database used exclusively by **`order-service`** for orders and line items.

## Identity in Docker Compose

- **Service name:** `order-mysql`
- **Image:** `mysql:8.3.0`
- **Host port:** **3306** → container3306
- **Root password:** `mysql`
- **Database:** **`order_service`** (`MYSQL_DATABASE`)

## Initialization

- On first start, `./backend/order-service/docker/mysql/init.sql` is mounted to `/docker-entrypoint-initdb.d/init.sql` for container bootstrap (alongside persisted volume `order-mysql-data`).

## JDBC URL used by the application

- **Inside Compose:** `jdbc:mysql://order-mysql:3306/order_service?createDatabaseIfNotExist=true&allowPublicKeyRetrieval=true&serverTimezone=UTC&useSSL=false`
- **Credentials:** `root` / `mysql`
- **Local default** in `application.properties`: `localhost:3306` with the same database name and options.

## Schema management

- **Flyway** runs on startup (`spring.flyway.locations=classpath:db/migration`); Hibernate validates (`ddl-auto=validate`).

## Health

- `mysqladmin ping` healthcheck with retries; `order-service` uses `depends_on` with `condition: service_healthy`.

## Persistence

- Named volume **`order-mysql-data`** stores `/var/lib/mysql` so order data survives container restarts until you remove the volume.