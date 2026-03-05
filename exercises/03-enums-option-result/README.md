# Exercise 03: Enums, Pattern Matching & Option/Result

## Learning Objectives
- Define enums with data (algebraic data types)
- Use `match` for exhaustive pattern matching
- Master `Option<T>` (Rust's null replacement)
- Master `Result<T, E>` (Rust's error handling)
- The `?` operator for error propagation

## Tasks

### 1. Enums with data
```rust
enum OrderStatus {
    Pending,
    Processing { worker_id: u32 },
    Shipped { tracking: String },
    Delivered { timestamp: String },
    Cancelled { reason: String },
}
```

### 2. Pattern matching
```rust
match status {
    OrderStatus::Pending => println!("Waiting..."),
    OrderStatus::Shipped { tracking } => println!("Track: {}", tracking),
    _ => println!("Other status"),
}
```

### 3. Option — no more null
```rust
fn find_order(id: &str) -> Option<Order> {
    // Returns Some(order) or None — never null!
}

if let Some(order) = find_order("123") {
    println!("Found: {}", order.id);
}
```

### 4. Result — errors as values
```rust
fn parse_order(json: &str) -> Result<Order, serde_json::Error> {
    serde_json::from_str(json)  // returns Result
}

// The ? operator: return early on error
let order = parse_order(input)?;  // if Err, return it; if Ok, unwrap
```

### 5. Compare with Go
| Concept | Go | Rust |
|---|---|---|
| Null | `nil` (runtime panic risk) | `Option<T>` (compile-time safe) |
| Errors | `error` interface + `if err != nil` | `Result<T, E>` + `?` operator |
| Sum types | Not built in (use interfaces) | `enum` with variants |

## Success Criteria
- [ ] Enums with data variants defined
- [ ] Exhaustive `match` expressions
- [ ] Functions returning `Option` and `Result`
- [ ] Using `?` for clean error propagation
- [ ] No `.unwrap()` in production code
