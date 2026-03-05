# Exercise 06: Error Handling Deep Dive

## Learning Objectives
- Define custom error types
- Use `thiserror` for library errors and `anyhow` for applications
- Build error chains for debugging
- Know when to `panic!` vs return `Result`

## Tasks

### 1. Custom error type with thiserror
```rust
use thiserror::Error;

#[derive(Error, Debug)]
enum OrderError {
    #[error("order not found: {id}")]
    NotFound { id: String },

    #[error("validation failed: {0}")]
    Validation(String),

    #[error("database error")]
    Database(#[from] sqlx::Error),

    #[error("serialization error")]
    Serialization(#[from] serde_json::Error),
}
```

### 2. Application errors with anyhow
```rust
use anyhow::{Context, Result};

fn process_order(id: &str) -> Result<()> {
    let order = find_order(id)
        .context("failed to find order")?;
    validate(&order)
        .context("order validation failed")?;
    save(&order)
        .context("failed to save order")?;
    Ok(())
}
```

### 3. When to panic vs Result
- `panic!`: unrecoverable bugs (index out of bounds, broken invariants)
- `Result`: expected failures (file not found, network error, invalid input)
- Rule of thumb: libraries return `Result`, binaries can use `anyhow`

## Success Criteria
- [ ] Custom error type with `thiserror`
- [ ] Error context with `anyhow`
- [ ] Error chain produces useful debug output
- [ ] No `.unwrap()` except in tests
