# Database - MySQL (Product Service)

Second MySQL **8.3.0** deployment, independent from order MySQL, holding the **product catalogue** for **`product-service`**.

## Identity in Docker Compose

- **Service name:** `product-mysql`
- **Image:** `mysql:8.3.0`
- **Host port:** **3307** → container **3306** (order MySQL already uses 3306 on the host)
- **Root password:** `mysql`
- **Database:** **`product_service`** (`MYSQL_DATABASE`)

## JDBC URL used by the application

- **Inside Compose:** `jdbc:mysql://product-mysql:3306/product_service?...` (same query flags as order-service URL).
- **Local default** in `application.properties`: **`localhost:3307`** so developers hit the product container’s mapped port.

## Schema management

- **Flyway** migrations under `backend/product-service/src/main/resources/db/migration`.
- **Hibernate:** `ddl-auto=validate`.

## Seeding

- After Flyway, optional **`alcohol_products.sql`** seed when `app.catalog.seed-alcohol.enabled` is true.

## Health

- Same `mysqladmin ping` pattern as `order-mysql`; `product-service` starts after healthy DB.

## Persistence

- Named volume **`product-mysql-data`** for durable catalogue data.