# Exercise 04: Structs, Traits & Generics

## Learning Objectives
- Define structs with `impl` blocks
- Understand traits (Rust's interfaces, but explicit)
- Use `derive` macros for common traits
- Write generic functions with trait bounds

## Tasks

### 1. Define Order struct with serde
```rust
use serde::{Serialize, Deserialize};

#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(rename_all = "camelCase")]
struct Order {
    order_id: String,
    customer_id: String,
    product: String,
    quantity: u32,
    price: f64,
}
```

### 2. Implement methods
```rust
impl Order {
    fn new(product: &str, quantity: u32, price: f64) -> Self { ... }
    fn total(&self) -> f64 { ... }
    fn apply_discount(&mut self, pct: f64) { ... }
}
```

### 3. Define and implement traits
```rust
trait Processor {
    fn process(&self, order: &Order) -> Result<(), Box<dyn std::error::Error>>;
}

struct LogProcessor;
struct EmailProcessor { smtp_host: String }

impl Processor for LogProcessor { ... }
impl Processor for EmailProcessor { ... }
```

### 4. Generics
```rust
fn process_all<P: Processor>(processor: &P, orders: &[Order]) -> Result<(), ...> {
    for order in orders {
        processor.process(order)?;
    }
    Ok(())
}
```

## Key Concepts
- Traits must be explicitly implemented (unlike Go's implicit interfaces)
- `derive` auto-generates trait implementations at compile time
- `Self` refers to the implementing type
- `&self` = `self: &Self` (borrowing)
- Trait bounds restrict generics: `<T: Display + Debug>`

## Success Criteria
- [ ] Order struct with serde derive macros
- [ ] Methods with `&self` and `&mut self`
- [ ] Custom trait implemented by multiple types
- [ ] Generic function with trait bounds
