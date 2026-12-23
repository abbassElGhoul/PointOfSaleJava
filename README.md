# pointofsalejava

Spring Boot REST API for a simple point of sale: categories, products and invoices, stored in PostgreSQL.

## Endpoints

- `api/category`: `get-all`, `get-category-by-id`, `add-category`, `update-category`, `delete-category`
- `api/product`: `get-all`, `get-product-by-id`, `add-product`, `update-product`, `delete-product`, `decrement-product`
- `api/invoice`: `generate-receipt`

## Stack

Java 8, Spring Boot 2.7 (web, data JPA), PostgreSQL, Maven.

## Run

1. Create a PostgreSQL database named `point_of_sale` on `localhost:5432`.
2. Set `DB_USERNAME` and `DB_PASSWORD` (see `.env.example`).
3. Start the app:

```bash
./mvnw spring-boot:run
```
