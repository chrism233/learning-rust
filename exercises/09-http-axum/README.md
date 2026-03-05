# Exercise 09: HTTP API with Axum

## Learning Objectives
- Build REST APIs with `axum` (by the Tokio team)
- Routing, extractors, shared state
- JSON request/response with serde
- Error handling middleware

## Tasks

### 1. Basic Axum server
```rust
use axum::{routing::get, Router, Json};

#[tokio::main]
async fn main() {
    let app = Router::new()
        .route("/orders", get(list_orders).post(create_order))
        .route("/orders/:id", get(get_order));

    let listener = tokio::net::TcpListener::bind("0.0.0.0:3000").await.unwrap();
    axum::serve(listener, app).await.unwrap();
}
```

### 2. Full CRUD API for Orders
- `POST /orders` — create
- `GET /orders` — list
- `GET /orders/:id` — get by ID
- `PUT /orders/:id` — update
- `DELETE /orders/:id` — delete

### 3. Shared state
```rust
use std::sync::Arc;
use tokio::sync::RwLock;

struct AppState {
    orders: RwLock<HashMap<String, Order>>,
}

let state = Arc::new(AppState { ... });
let app = Router::new().with_state(state);
```

### 4. Error handling
Return proper HTTP status codes with structured error responses.

## Success Criteria
- [ ] Full CRUD API working
- [ ] Shared state with `Arc<RwLock<T>>`
- [ ] Proper error responses (400, 404, 500)
- [ ] JSON serialization/deserialization
