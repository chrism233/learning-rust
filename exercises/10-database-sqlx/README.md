# Exercise 10: Database with SQLx

## Learning Objectives
- Use `sqlx` for compile-time checked SQL queries
- Async PostgreSQL with connection pooling
- Migrations and transactions
- Compare with Go's `database/sql`

## Tasks

### 1. Setup
```toml
[dependencies]
sqlx = { version = "0.7", features = ["runtime-tokio", "postgres", "chrono", "uuid"] }
```

### 2. Compile-time checked queries
```rust
// This is checked against your actual database schema at compile time!
let order = sqlx::query_as!(
    Order,
    "SELECT id, product, quantity, price FROM orders WHERE id = $1",
    id
)
.fetch_optional(&pool)
.await?;
```

### 3. Migrations
```bash
sqlx migrate add create_orders
# Edit the migration file
sqlx migrate run
```

### 4. Transactions
```rust
let mut tx = pool.begin().await?;
sqlx::query!("INSERT INTO orders (...) VALUES (...)")
    .execute(&mut *tx).await?;
sqlx::query!("UPDATE inventory SET ...")
    .execute(&mut *tx).await?;
tx.commit().await?;
```

## Key Difference from Go
Go's `database/sql` checks queries at runtime. `sqlx` checks them at **compile time** against your actual database schema. SQL typos become compile errors, not runtime crashes.

## Success Criteria
- [ ] Connection pool configured
- [ ] CRUD operations with compile-time checked queries
- [ ] Migrations working
- [ ] Transactions with rollback on error
