# Exercise 01: Hello Rust + Cargo

## Learning Objectives
- Create projects with `cargo`
- Understand Rust project structure
- Variables, mutability, and basic types
- `println!` macro and string formatting

## Tasks

### 1. Create a project
```bash
cargo new hello-rust
cd hello-rust
cargo run
```

### 2. Explore mutability
```rust
let x = 5;          // immutable (default!)
let mut y = 10;     // mutable (opt-in)
y += x;             // OK
// x += 1;          // ERROR: can't mutate immutable binding
```

### 3. Basic types
- `i32`, `i64`, `u32`, `f64`, `bool`, `char`
- `String` (owned, heap) vs `&str` (borrowed, usually stack/static)
- Type inference: `let x = 42;` → compiler knows it's `i32`

### 4. String formatting
```rust
let name = "World";
println!("Hello, {}!", name);           // positional
println!("Price: ${:.2}", 19.99);       // format specifiers
println!("{name} has {count} items", name="Alice", count=3);
```

### 5. Build a greeting CLI
Accept a name via `std::env::args()` and print a greeting. Handle the missing argument case.

## Key Concepts
- `let` is immutable by default — this prevents bugs
- `String` vs `&str` is the first taste of ownership
- `cargo` handles build, dependencies, testing, docs — all in one
- Macros (`println!`, `vec!`) end with `!`

## Success Criteria
- [ ] `cargo build` and `cargo run` work
- [ ] Understand `let` vs `let mut`
- [ ] Know the difference between `String` and `&str`
- [ ] CLI greeting tool working
