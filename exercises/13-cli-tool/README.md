# Exercise 13: CLI Tool with Clap

## Learning Objectives
- Build CLIs with `clap` (derive-based argument parsing)
- Cross-compile for multiple platforms
- Build a useful Kafka admin or log analysis tool

## Tasks

### 1. Define CLI with derive
```rust
use clap::{Parser, Subcommand};

#[derive(Parser)]
#[command(name = "kafka-tool", about = "Kafka admin CLI in Rust")]
struct Cli {
    #[arg(long, env = "KAFKA_BOOTSTRAP_SERVERS", default_value = "localhost:9092")]
    broker: String,

    #[command(subcommand)]
    command: Commands,
}

#[derive(Subcommand)]
enum Commands {
    Topics { #[command(subcommand)] action: TopicAction },
    Consume { topic: String },
    Produce { topic: String, #[arg(long)] key: String, #[arg(long)] value: String },
}
```

### 2. Implement commands
- `kafka-tool topics list`
- `kafka-tool consume orders-topic`
- `kafka-tool produce orders-topic --key=order-1 --value='{"orderId":"1"}'`

### 3. Cross-compile
```bash
# Using cross (recommended)
cargo install cross
cross build --target x86_64-unknown-linux-musl --release
cross build --target aarch64-apple-darwin --release
```

### 4. Compare with Go CLI (exercise 14)
Both produce single binaries. Compare:
- Binary size
- Startup time
- Development experience

## Success Criteria
- [ ] CLI with subcommands working
- [ ] Environment variable and flag support
- [ ] Cross-compiled for at least 2 platforms
- [ ] Single static binary
