# Exercise 02: Ownership & Borrowing

## Learning Objectives
- Understand Rust's ownership rules (THE core concept)
- Master borrowing: shared (`&T`) vs exclusive (`&mut T`)
- Understand moves and when they happen
- Begin to reason about lifetimes

## Tasks

### 1. Ownership and moves
```rust
let s1 = String::from("hello");
let s2 = s1;           // s1 is MOVED to s2
// println!("{}", s1);  // ERROR: s1 is no longer valid
println!("{}", s2);     // OK
```

### 2. Borrowing
```rust
fn print_length(s: &String) {  // borrows, doesn't take ownership
    println!("Length: {}", s.len());
}
let s = String::from("hello");
print_length(&s);       // lend s
println!("{}", s);       // still valid!
```

### 3. Mutable borrowing
```rust
fn add_exclamation(s: &mut String) {
    s.push('!');
}
let mut s = String::from("hello");
add_exclamation(&mut s);
// Rule: only ONE mutable borrow at a time
```

### 4. Build an Order processor
- Create a function that borrows an `Order` to read it
- Create a function that mutably borrows to update it
- Try to violate the rules and read the compiler errors

### 5. Compare with Go/Python
| | Python | Go | Rust |
|---|---|---|---|
| Passing a string | Reference (GC managed) | Copy or pointer | Move or borrow |
| Mutation | Anytime | Anytime (with pointer) | Only with `&mut` |
| Memory freed | GC decides | GC decides | When owner goes out of scope |

## Key Rules (memorize these!)
1. Each value has exactly **one owner**
2. When the owner goes out of scope, the value is **dropped** (freed)
3. You can have **either** one `&mut T` **or** any number of `&T` — never both

## Success Criteria
- [ ] Can explain ownership, moves, and drops
- [ ] Can write functions that borrow vs take ownership
- [ ] Understand the one-mutable-or-many-immutable rule
- [ ] Can read and fix borrow checker errors
