# Exercise 12: Logging & Observability

## Learning Objectives
- Structured logging with `tracing` crate
- OpenTelemetry integration
- Prometheus metrics with `metrics` crate
- Health check endpoints

## Tasks

### 1. Structured logging with tracing
```rust
use tracing::{info, warn, instrument};

#[instrument(skip(order))]
async fn process_order(order: &Order) -> Result<()> {
    info!(order_id = %order.order_id, product = %order.product, "processing order");
    // ... processing logic ...
    Ok(())
}
```

### 2. Subscriber setup
```rust
use tracing_subscriber::{layer::SubscriberExt, util::SubscriberInitExt};

tracing_subscriber::registry()
    .with(tracing_subscriber::fmt::layer().json())
    .with(tracing_subscriber::EnvFilter::from_default_env())
    .init();
```

### 3. Prometheus metrics
- Counter: `orders_processed_total`
- Histogram: `order_processing_duration_seconds`
- Expose on `/metrics` endpoint

### 4. Add to Kafka consumer
Instrument the Kafka consumer from exercise 08 with tracing and metrics.

## Success Criteria
- [ ] JSON structured logs with span context
- [ ] Prometheus metrics endpoint
- [ ] Tracing spans for request lifecycle
- [ ] Can correlate logs across services
