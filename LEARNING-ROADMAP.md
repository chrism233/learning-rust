# Learning Roadmap: Rust for Systems Programming & High-Performance Services

## Your Learning Journey

This roadmap takes you from Rust basics through the ownership model to building high-performance Kafka consumers and systems tools. Rust gives you C/C++ performance with memory safety guarantees — no garbage collector, no null pointers, no data races at compile time.

## Why Rust?

- **Performance**: Same speed as C/C++, often faster than Go for compute-heavy work
- **Memory safety without GC**: The borrow checker catches bugs at compile time, not runtime
- **Zero-cost abstractions**: High-level code compiles to low-level machine code
- **Fearless concurrency**: Data races are compile errors, not runtime bugs
- **Growing adoption**: Linux kernel, Cloudflare, Discord, AWS (Firecracker), Microsoft, Meta
- **Tiny containers**: Static binaries, minimal Docker images

## Why Rust is Harder Than Go (And That's OK)

Be honest with yourself: Rust has a steep learning curve. The borrow checker will fight you for the first 2-3 weeks. This is normal. The payoff is that once your code compiles, entire classes of bugs are impossible.

| | Go | Rust |
|---|---|---|
| **Learning curve** | Days to productive | Weeks to productive |
| **Memory model** | Garbage collected | Ownership + borrowing |
| **Error handling** | `if err != nil` | `Result<T, E>` + `?` operator |
| **Concurrency** | Goroutines + channels | `async/await` + `tokio` (or threads) |
| **Best for** | Cloud services, DevOps tools | High-throughput, latency-critical, systems |

**Recommendation**: Learn Go first (simpler), then Rust. Go gives you 80% of the benefit; Rust gives you the remaining 20% when you truly need it.

## Prerequisites (Week 0)

### Knowledge
- [ ] Comfortable in Go or Python
- [ ] Basic understanding of pointers/references (Go helps here)
- [ ] Docker and Kubernetes basics
- [ ] Have completed Go exercises or equivalent

### Environment Setup
- [ ] Install Rust via rustup: `curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh`
- [ ] Verify: `rustc --version` and `cargo --version`
- [ ] Install VS Code + rust-analyzer extension
- [ ] Docker Desktop running

**Time**: 30 minutes

## Phase 1: Ownership & Fundamentals (Week 1-3)

### Goal
Understand Rust's ownership system. This is the single most important concept — everything else builds on it.

### Exercises
1. **Exercise 01: Hello Rust + Cargo**
   - `cargo new`, `cargo build`, `cargo run`
   - Project structure (`src/main.rs`, `Cargo.toml`)
   - Variables, mutability (`let` vs `let mut`)
   - Basic types: `i32`, `f64`, `String`, `&str`, `bool`
   - `println!` macro and formatting
   - **Time**: 2 hours

2. **Exercise 02: Ownership & Borrowing**
   - **THE** fundamental Rust concept
   - Ownership rules (one owner, moves, drops)
   - Borrowing (`&T` shared, `&mut T` exclusive)
   - Lifetimes (the compiler's way of tracking borrows)
   - **Why**: Eliminates use-after-free, double-free, dangling pointers
   - **Compare**: Python/Go GC vs Rust ownership
   - **Time**: 5-6 hours (take your time here!)

3. **Exercise 03: Enums, Pattern Matching & Option/Result**
   - Enums with data (algebraic data types)
   - `match` expressions (exhaustive)
   - `Option<T>` — Rust's replacement for null
   - `Result<T, E>` — Rust's error handling
   - The `?` operator (early return on error)
   - **Compare**: Go `if err != nil` vs Rust `?`
   - **Time**: 4-5 hours

4. **Exercise 04: Structs, Traits & Generics**
   - Structs and `impl` blocks
   - Traits (like Go interfaces, but explicit)
   - `derive` macros (`Debug`, `Clone`, `Serialize`)
   - Generics (`fn process<T: Display>(item: T)`)
   - Trait bounds and where clauses
   - **Time**: 4-5 hours

5. **Exercise 05: Collections & Iterators**
   - `Vec<T>`, `HashMap<K, V>`, `HashSet<T>`
   - Iterator trait and combinators: `map`, `filter`, `collect`
   - Closures (`|x| x * 2`)
   - Method chaining (functional style)
   - **Compare**: Python list comprehensions vs Rust iterators
   - **Time**: 3-4 hours

6. **Exercise 06: Error Handling Deep Dive**
   - Custom error types
   - `thiserror` crate for derive-based errors
   - `anyhow` crate for application code
   - Error propagation patterns
   - When to `panic!` vs return `Result`
   - **Time**: 3-4 hours

### Book Reading
- **The Rust Programming Language** ("The Book") Ch 1-10: https://doc.rust-lang.org/book/
- **Rust by Example**: https://doc.rust-lang.org/rust-by-example/

### Checkpoint
- [ ] Can explain ownership, borrowing, lifetimes
- [ ] Comfortable with `Option` and `Result`
- [ ] Can write structs with traits
- [ ] Code compiles without fighting the borrow checker (mostly)
- [ ] Understand the difference between `String` and `&str`

**Total Time**: 21-26 hours

## Phase 2: Async & Networking (Week 4-6)

### Goal
Build async services with Kafka integration and HTTP APIs.

### Exercises
7. **Exercise 07: Async Rust with Tokio**
   - `async fn` and `.await`
   - `tokio` runtime (the standard async runtime)
   - `tokio::spawn` for concurrent tasks
   - `tokio::select!` for multiplexing
   - Channels: `tokio::sync::mpsc`
   - **Compare**: Go goroutines vs Rust async
   - **Time**: 5-6 hours

8. **Exercise 08: Kafka Producer/Consumer in Rust**
   - `rdkafka` crate (wraps librdkafka)
   - Port Kafka Exercise 01 (already in `kafka/exercises/01-message-channel/producer-rust/`)
   - `serde` + `serde_json` for message serialization
   - Async consumer with `StreamConsumer`
   - Error handling with `Result`
   - **Time**: 4-5 hours

9. **Exercise 09: HTTP API with Axum**
   - `axum` web framework (by Tokio team)
   - Routing, extractors, state management
   - JSON request/response with `serde`
   - Middleware and error handling
   - **Compare**: Go `net/http` vs Rust `axum`
   - **Time**: 5-6 hours

10. **Exercise 10: Database with SQLx**
    - `sqlx` crate (compile-time checked queries!)
    - PostgreSQL async driver
    - Connection pooling
    - Migrations
    - **Time**: 4-5 hours

### Book Reading
- **Asynchronous Programming in Rust** (Tokio docs)
- **Zero To Production in Rust** by Luca Palmieri (Ch 1-5)

### Checkpoint
- [ ] Can write async code with tokio
- [ ] Kafka producer/consumer working
- [ ] Built HTTP API with database
- [ ] Comfortable with `serde` serialization
- [ ] Docker multi-stage builds producing slim images

**Total Time**: 18-22 hours

## Phase 3: Performance & Production (Week 7-10)

### Goal
Write high-performance, production-quality Rust. Benchmark against Go and Python.

### Exercises
11. **Exercise 11: Performance & Benchmarking**
    - `cargo bench` with `criterion` crate
    - Profiling with `perf` / `flamegraph`
    - Benchmark: Kafka throughput Python vs Go vs Rust
    - Memory usage comparison
    - Zero-copy deserialization with `serde`
    - **Time**: 5-6 hours

12. **Exercise 12: Advanced Error Handling & Logging**
    - `tracing` crate (structured logging + spans)
    - `tracing-subscriber` for output
    - OpenTelemetry integration
    - Prometheus metrics with `metrics` crate
    - **Time**: 4-5 hours

13. **Exercise 13: CLI Tool with Clap**
    - `clap` crate (derive-based CLI parsing)
    - Build a Kafka admin tool or log analyzer
    - Cross-compile for Linux/macOS/Windows
    - Distribute as single binary
    - **Time**: 4-5 hours

14. **Exercise 14: Complete Microservice**
    - Build a production-grade Rust microservice combining:
      - Axum HTTP + gRPC (tonic)
      - PostgreSQL (sqlx) + Redis
      - Kafka integration (rdkafka)
      - Structured logging (tracing)
      - Prometheus metrics
      - Kubernetes deployment
      - Integration tests
    - **Time**: 12-15 hours

### Book Reading
- **Zero To Production in Rust** by Luca Palmieri (Ch 6-12)
- **Rust for Rustaceans** by Jon Gjengset (advanced)

### Checkpoint
- [ ] Can benchmark and profile Rust code
- [ ] Applications are observable (logs, metrics, traces)
- [ ] Built a useful CLI tool
- [ ] Complete microservice deployed to Kubernetes
- [ ] Can articulate when to use Rust vs Go vs Python

**Total Time**: 25-31 hours

## Total Learning Time

| Phase | Hours | Weeks |
|-------|-------|-------|
| Prerequisites | 0.5 | 0 |
| Phase 1: Ownership & Fundamentals | 21-26 | 3 |
| Phase 2: Async & Networking | 18-22 | 3 |
| Phase 3: Performance & Production | 25-31 | 4 |
| **Total** | **65-80** | **10-12** |

## The Borrow Checker Survival Guide

You WILL fight the borrow checker. Here's how to win:

### Common Errors and Fixes

**"cannot move out of borrowed content"**
```rust
// Problem: trying to take ownership of borrowed data
fn process(items: &Vec<String>) {
    let first = items[0]; // ERROR: can't move out of &Vec
}

// Fix: borrow instead of move
fn process(items: &Vec<String>) {
    let first = &items[0]; // OK: borrow a reference
}
```

**"cannot borrow as mutable more than once"**
```rust
// Problem: two mutable borrows
let mut v = vec![1, 2, 3];
let a = &mut v[0];
let b = &mut v[1]; // ERROR

// Fix: use split_at_mut or restructure
let (left, right) = v.split_at_mut(1);
```

### Mental Models
1. **One writer OR many readers** — never both at the same time
2. **Values have one owner** — when ownership transfers, the original can't use it
3. **References must not outlive the data** — lifetimes enforce this

## When to Use Rust vs Go vs Python

| Scenario | Best Choice | Why |
|---|---|---|
| Kafka consumer (normal throughput) | Go or Python | Simplicity wins, Kafka is the bottleneck |
| Kafka consumer (500K+ msg/sec) | Rust | Zero-copy deserialization, minimal allocations |
| REST API / microservice | Go | Fast enough, much simpler to write |
| CLI tool | Go or Rust | Single binary; Go is faster to write, Rust is smaller |
| Kubernetes operator | Go | client-go is the standard, kubebuilder ecosystem |
| Data pipeline / ETL | Python | Pandas, Spark, ecosystem dominates |
| WebAssembly module | Rust | Best Wasm support, smallest output |
| Latency-critical (p99 < 1ms) | Rust | No GC pauses, predictable performance |
| Prototyping | Python | Fastest to write, iterate, throw away |

## Recommended Resources

### Books
1. **The Rust Programming Language** ("The Book") - Free online
2. **Zero To Production in Rust** - Luca Palmieri (practical backend)
3. **Rust for Rustaceans** - Jon Gjengset (advanced)
4. **Programming Rust** - Blandy, Orendorff & Tindall

### Online
- [The Book](https://doc.rust-lang.org/book/) - Official tutorial
- [Rust by Example](https://doc.rust-lang.org/rust-by-example/) - Learn by doing
- [Rustlings](https://github.com/rust-lang/rustlings) - Small exercises
- [Jon Gjengset's YouTube](https://www.youtube.com/c/JonGjengset) - Deep dives

### Practice
- [Exercism Rust Track](https://exercism.org/tracks/rust)
- [Advent of Code in Rust](https://adventofcode.com/) - Great for practice
- [Rustlings](https://github.com/rust-lang/rustlings) - Fix compiler errors

## Connection to Other Learning Paths

| When you finish... | You can... |
|---|---|
| Kafka exercises (Python) | Rewrite them in Rust for performance comparison |
| Rust Phase 2 (Kafka + HTTP) | Build the Kafka complete project in Rust |
| Performance engineering path | Use Rust as your benchmark baseline |
| Go exercises | Compare the two for real-world trade-offs |
| System design | Propose Rust for latency-critical components |

## Getting Started

```bash
# 1. Verify Rust installation
rustc --version
cargo --version

# 2. Start the first exercise
cd rust/exercises/01-hello-rust
code README.md

# 3. Or try the Kafka Rust example right away
cd kafka/exercises/01-message-channel/producer-rust
cargo build  # First build downloads dependencies
docker build -t order-producer-rust:latest .
```

The borrow checker is your friend. It's the strictest code reviewer you'll ever have — and it catches bugs before they reach production.
