# Exercise 14: Complete Microservice

## Learning Objectives
- Build a production-grade Rust microservice
- Combine Axum, SQLx, rdkafka, tracing, metrics
- Deploy to Kubernetes
- Integration test the full stack

## Tasks

### 1. Architecture
```
┌─────────────────────────────────────────┐
│           Order Service (Rust)          │
│                                         │
│  ┌─────────┐  ┌──────────┐  ┌────────┐│
│  │  Axum   │  │  rdkafka │  │  SQLx  ││
│  │  HTTP   │  │  Kafka   │  │ Postgres││
│  └─────────┘  └──────────┘  └────────┘│
│  ┌──────────────────────────────────┐  │
│  │  tracing + prometheus metrics    │  │
│  └──────────────────────────────────┘  │
└─────────────────────────────────────────┘
```

### 2. Features
- REST API: CRUD for orders (Axum + Serde)
- Event publishing: new orders → Kafka topic (rdkafka)
- Persistence: PostgreSQL (SQLx with compile-time checking)
- Caching: Redis (optional)
- Observability: structured logging + Prometheus metrics
- Health checks: `/healthz`, `/readyz`

### 3. Dockerfile
Multi-stage build → debian-slim runtime image

### 4. Kubernetes deployment
- Deployment + Service
- ConfigMap for settings
- HPA for autoscaling
- Resource limits (much lower than Python/Java equivalents)

### 5. Integration tests
```rust
#[tokio::test]
async fn test_create_and_get_order() {
    let app = create_test_app().await;
    // POST /orders
    // GET /orders/{id}
    // Verify Kafka message published
}
```

## Success Criteria
- [ ] API serves HTTP requests
- [ ] Orders persisted to PostgreSQL
- [ ] Events published to Kafka
- [ ] Structured logs and Prometheus metrics
- [ ] Deployed to Kubernetes
- [ ] Integration tests passing
- [ ] Docker image < 50MB
- [ ] Portfolio-ready documentation
