# Exercise 07: Async Rust with Tokio

## Learning Objectives
- Understand `async fn` and `.await`
- Use the `tokio` runtime
- Spawn concurrent tasks
- Channels and `select!` for multiplexing

## Tasks

### 1. Basic async
```rust
#[tokio::main]
async fn main() {
    let result = fetch_data("https://httpbin.org/json").await;
    println!("{:?}", result);
}

async fn fetch_data(url: &str) -> Result<String, reqwest::Error> {
    let body = reqwest::get(url).await?.text().await?;
    Ok(body)
}
```

### 2. Concurrent tasks
```rust
let (a, b, c) = tokio::join!(
    fetch_data("url1"),
    fetch_data("url2"),
    fetch_data("url3"),
);
```

### 3. Spawn and channels
```rust
let (tx, mut rx) = tokio::sync::mpsc::channel(100);

tokio::spawn(async move {
    tx.send("hello".to_string()).await.unwrap();
});

while let Some(msg) = rx.recv().await {
    println!("Got: {}", msg);
}
```

### 4. Select for multiplexing
```rust
tokio::select! {
    result = fetch_data(url) => { /* handle result */ }
    _ = tokio::time::sleep(Duration::from_secs(5)) => { /* timeout */ }
}
```

## Key Concepts
- Async in Rust is zero-cost — futures don't allocate until polled
- `tokio::spawn` is like Go's `go func()`
- `.await` is explicit — you see every suspension point
- Unlike Go, Rust async is opt-in, not the default concurrency model

## Success Criteria
- [ ] Async functions with `.await`
- [ ] Concurrent tasks with `tokio::join!` and `tokio::spawn`
- [ ] Channel communication between tasks
- [ ] Timeout handling with `select!`
