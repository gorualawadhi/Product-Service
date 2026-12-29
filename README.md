# Product Service

Spring Boot REST API for managing product categories and products. Built as a backend bootcamp learning project.

## Tech stack

- Java 21
- Spring Boot 4.1.1
- Spring Web MVC
- Spring Data JPA
- Bean Validation
- PostgreSQL
- Lombok
- Maven

## Prerequisites

- JDK 21
- Maven (or use `./mvnw`)
- PostgreSQL running locally
- Database `productdb` created

## Configuration

Edit `src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/productdb
spring.datasource.username=YOUR_USERNAME
spring.datasource.password=YOUR_PASSWORD
spring.jpa.hibernate.ddl-auto=validate
```

`ddl-auto=validate` means Hibernate will **not** create tables. Create the schema in PostgreSQL before starting the app. You can run `src/main/resources/schema.sql`.

## Database schema

```sql
CREATE TABLE IF NOT EXISTS categories (
    id          BIGSERIAL PRIMARY KEY,
    name        TEXT NOT NULL UNIQUE,
    description TEXT
);

CREATE TABLE IF NOT EXISTS products (
    id          BIGSERIAL PRIMARY KEY,
    name        TEXT NOT NULL,
    description TEXT,
    price       NUMERIC(12, 2) NOT NULL CHECK (price > 0),
    quantity    INT NOT NULL CHECK (quantity >= 0),
    sku         TEXT NOT NULL UNIQUE,
    category_id BIGINT NOT NULL REFERENCES categories(id),
    created_at  TIMESTAMP NOT NULL DEFAULT now(),
    updated_at  TIMESTAMP NOT NULL DEFAULT now()
);

CREATE INDEX IF NOT EXISTS idx_products_category_id ON products(category_id);
CREATE INDEX IF NOT EXISTS idx_products_sku ON products(sku);
```
## Indexes
These index are defined in `src/main/resources/schema.sql`.

### `idx_products_category_id` on `products(category_id)`
Speeds queries that filter products by category:
- `GET` products by category (`findByCategoryId`)
- Bulk price update: `PUT /api/v1/categories/{id}/products/price` loads all products with `WHERE category_id = ?`
Without this index, PostgreSQL would scan the whole `products` table for those lookups.

### `idx_products_sku` on `products(sku)`
Speeds lookups by SKU:
- Enforce/check unique SKU on create and update
- Find a product by SKU without scanning every row
`sku` is also `UNIQUE`, which already creates a unique index. This named index documents the same access path: fast SKU search.

## Run

```bash
./mvnw spring-boot:run
```

Base URL: `http://localhost:8080`

## Architecture

```
Controller → Service → Repository
                ↓
             Mapper (DTO ↔ Entity)
```

- **Entity** — JPA tables (`ProductEntity`, `CategoryEntity`)
- **DTO** — request/response JSON
- **Service** — business rules and transactions
- **GlobalExceptionHandler** — consistent error JSON

Products belong to a category (`ManyToOne`). Create a category before creating products.

## Category APIs

| Method | URL | Description |
|--------|-----|-------------|
| POST | `/api/v1/categories` | Create category |
| GET | `/api/v1/categories` | List categories |
| GET | `/api/v1/categories/{id}` | Get category by id |
| PUT | `/api/v1/categories/{id}/products/price` | Bulk price update for all products in the category |

### Create category

`POST /api/v1/categories`

```json
{
  "name": "Electronics",
  "description": "Gadgets and devices"
}
```

**201 Created**

```json
{
  "id": 1,
  "name": "Electronics",
  "description": "Gadgets and devices"
}
```

### Bulk price update

Updates every product in the category in **one transaction**. If any update fails, all changes roll back (`@Transactional(rollbackOn = Exception.class)`).

`PUT /api/v1/categories/{categoryId}/products/price`

```json
{
  "priceAdjustmentPercent": 10.0
}
```

Formula: `newPrice = oldPrice × (1 + percent / 100)`

Example: price `100` and `10` → `110`

**200 OK**

```json
{
  "updatedCount": 5
}
```

| Case | Status |
|------|--------|
| Category not found | 404 |
| `priceAdjustmentPercent` is `0` | 400 |
| `priceAdjustmentPercent` ≤ `-99` | 400 |
| Success (including 0 products) | 200 + `updatedCount` |

Negative values are allowed when greater than `-99` (discount). Example: `-10` lowers prices by 10%.

## Product APIs

| Method | URL | Description |
|--------|-----|-------------|
| POST | `/api/v1/products` | Create product |
| GET | `/api/v1/products` | List products |
| GET | `/api/v1/products/{id}` | Get product by id |
| PUT | `/api/v1/products/{id}` | Full update |
| PATCH | `/api/v1/products/{id}` | Partial update |
| DELETE | `/api/v1/products/{id}` | Delete product |

### Create product

`POST /api/v1/products`

```json
{
  "name": "Phone",
  "description": "Smartphone",
  "price": 100.00,
  "quantity": 10,
  "categoryId": 1,
  "sku": "PHN-001"
}
```

**201 Created** — response includes nested `category`.

Rules:

- `name` required, max 100
- `price` required, min `0.01`
- `quantity` required, min `0`
- `categoryId` required and must exist (404 if not)
- `sku` required, unique, max 50

### PATCH

Send only fields to change. `categoryId` is optional; omit it to keep the current category.

## Error format

```json
{
  "timestamp": "2026-10-04T18:16:24.242652",
  "status": 404,
  "error": "Not Found",
  "message": "Category not found with id: 99",
  "path": "/api/v1/categories/99/products/price",
  "details": []
}
```

| Status | When |
|--------|------|
| 400 | Bean validation (`@Valid`) or invalid price percent (`0`) |
| 404 | Product or category not found |
| 409 | Duplicate SKU |
| 500 | Unhandled errors |

## Quick test flow

1. Create a category → note `id`
2. Create 2–3 products with that `categoryId`
3. `PUT /api/v1/categories/{id}/products/price` with `"priceAdjustmentPercent": 10.0`
4. `GET /api/v1/products` and confirm prices
5. Repeat with `0` → expect 400
6. Use a fake category id → expect 404

## Project layout

```
src/main/java/com/bootcamp/productservice/
  controller/     REST endpoints
  service/        business logic
  repository/     Spring Data JPA
  entity/         database mapping
  dto/            request/response
  mapper/         entity ↔ DTO
  exception/      errors + GlobalExceptionHandler
  model/          shared response fields
```
