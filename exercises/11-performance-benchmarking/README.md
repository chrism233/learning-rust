# Exercise 11: Performance & Benchmarking

## Learning Objectives
- Benchmark with `criterion` crate
- Profile with flamegraphs
- Compare Python vs Go vs Rust throughput
- Zero-copy deserialization

## Tasks

### 1. Criterion benchmarks
```rust
use criterion::{criterion_group, criterion_main, Criterion};

fn bench_serialize(c: &mut Criterion) {
    let order = Order::new("laptop", 1, 999.99);
    c.bench_function("serialize_order", |b| {
        b.iter(|| serde_json::to_string(&order).unwrap())
    });
}
```

### 2. Flamegraph profiling
```bash
cargo install flamegraph
cargo flamegraph --bin producer
```

### 3. Kafka throughput benchmark
Send 100K messages and measure:
| Metric | Python | Go | Rust |
|---|---|---|---|
| Messages/sec | | | |
| Memory (RSS) | | | |
| CPU usage | | | |
| p99 latency | | | |
| Docker image size | | | |

### 4. Zero-copy deserialization
Explore `serde` with borrowing to avoid allocations:
```rust
#[derive(Deserialize)]
struct OrderRef<'a> {
    #[serde(rename = "orderId")]
    order_id: &'a str,  // borrows from input, no allocation
}
```

## Success Criteria
- [ ] Criterion benchmarks for serialization/deserialization
- [ ] Flamegraph generated and analyzed
- [ ] Three-language throughput comparison documented
- [ ] Understand where Rust's performance advantage matters
