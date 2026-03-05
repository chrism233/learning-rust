# Exercise 08: Kafka Producer/Consumer in Rust

## Learning Objectives
- Use `rdkafka` crate for Kafka integration
- Async producer and consumer with tokio
- `serde` for message serialization
- Compare with Go and Python implementations

## Tasks

### 1. Start from the existing example
The Kafka Exercise 01 already has Rust implementations:
```
kafka/exercises/01-message-channel/producer-rust/
kafka/exercises/01-message-channel/consumer-rust/
```

### 2. Extend the producer
- Add batch sending for throughput
- Custom partitioner
- Error handling with `Result` chains
- Metrics for messages sent/failed

### 3. Extend the consumer
- `StreamConsumer` with async processing
- Manual offset commits
- Graceful shutdown with `tokio::signal`
- Deserialize with zero-copy where possible

### 4. Benchmark
Compare throughput: send 100K messages with Python, Go, and Rust producers. Measure:
- Messages per second
- Memory usage
- CPU usage
- p99 latency

## Success Criteria
- [ ] Async producer and consumer working
- [ ] Graceful shutdown on SIGTERM
- [ ] Performance benchmarks documented
- [ ] Interoperable with Python and Go
