# Exercise 05: Collections & Iterators

## Learning Objectives
- Use `Vec<T>`, `HashMap<K, V>`, `HashSet<T>`
- Master iterator combinators (`map`, `filter`, `collect`)
- Write closures and use method chaining
- Understand zero-cost abstractions

## Tasks

### 1. Collection basics
```rust
let mut orders: Vec<Order> = Vec::new();
orders.push(order1);

let mut inventory: HashMap<String, u32> = HashMap::new();
inventory.insert("laptop".to_string(), 100);
```

### 2. Iterator chains (the Rust way!)
```rust
let high_value: Vec<&Order> = orders.iter()
    .filter(|o| o.total() > 100.0)
    .collect();

let total_revenue: f64 = orders.iter()
    .map(|o| o.total())
    .sum();

let by_product: HashMap<&str, Vec<&Order>> = orders.iter()
    .fold(HashMap::new(), |mut acc, o| {
        acc.entry(&o.product).or_default().push(o);
        acc
    });
```

### 3. Closures
```rust
let multiplier = 1.1;
let with_tax: Vec<f64> = prices.iter()
    .map(|p| p * multiplier)  // closure captures `multiplier`
    .collect();
```

### 4. Compare with Python
| Python | Rust |
|---|---|
| `[x for x in items if x > 0]` | `items.iter().filter(\|x\| *x > 0).collect()` |
| `list(map(fn, items))` | `items.iter().map(fn).collect()` |
| `sum(items)` | `items.iter().sum()` |

The key difference: Rust iterators are **zero-cost** — the compiler optimizes them to the same machine code as a hand-written loop.

## Success Criteria
- [ ] Comfortable with Vec, HashMap, HashSet
- [ ] Can write iterator chains fluently
- [ ] Understand closures and capture
- [ ] Believe "zero-cost abstractions" after benchmarking
