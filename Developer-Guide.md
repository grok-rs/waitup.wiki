# Developer Guide

Technical guide for contributing to waitup. See [CONTRIBUTING.md](../CONTRIBUTING.md) for contribution guidelines and [Architecture](Architecture) for system design.

## Development Setup

### Prerequisites

```bash
# Install Rust toolchain
rustup install stable

# Development tools
cargo install cargo-watch cargo-audit cargo-deny

# Optional: faster testing and coverage
cargo install cargo-nextest cargo-llvm-cov
```

### IDE Configuration

**VS Code:**
```json
{
    "rust-analyzer.check.command": "clippy",
    "rust-analyzer.check.extraArgs": ["--all-targets"]
}
```

**IntelliJ/CLion**: Install Rust plugin, enable "Use clippy instead of cargo check".

### Development Workflow

```bash
# Watch mode during development
cargo watch -x 'check --all-targets' -x 'test --lib'

# Run all checks
cargo fmt --all
cargo clippy --all-targets
cargo test
cargo doc --no-deps

# Integration tests with Docker
docker-compose -f docker-compose.test.yml up -d
cargo test --test integration_tests
docker-compose -f docker-compose.test.yml down
```

## Key Design Patterns

### NewType for Type Safety

```rust
pub struct Port(NonZeroU16);

impl Port {
    pub fn new(port: u16) -> Option<Self> {
        NonZeroU16::new(port).map(Self)
    }
}
```

Prevents invalid values (like port 0) at compile time. Zero runtime overhead.

### Builder Pattern

```rust
pub struct TcpTargetBuilder {
    host: Option<Hostname>,
    port: Option<Port>,
}

impl TcpTargetBuilder {
    pub fn port(mut self, port: u16) -> Self {
        self.port = Port::new(port);
        self
    }

    pub fn build(self) -> Result<Target, TargetError> {
        let host = self.host.ok_or(TargetError::MissingHost)?;
        let port = self.port.ok_or(TargetError::MissingPort)?;
        Ok(Target::Tcp { host, port })
    }
}
```

Fluent API with deferred validation.

### Strategy Pattern

```rust
#[async_trait]
pub trait AsyncConnectionStrategy: Send + Sync {
    async fn wait_for_targets(&self, targets: &[Target], config: &WaitConfig) -> WaitResult;
}

pub struct WaitForAllStrategy;
pub struct WaitForAnyStrategy;
```

Pluggable behavior for extensibility.

## Testing

### Unit Tests

```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_port_validation() {
        assert!(Port::new(0).is_none());
        assert!(Port::new(80).is_some());
        assert!(Port::new(65535).is_some());
    }

    #[tokio::test]
    async fn test_tcp_connection() {
        let target = Target::tcp("localhost:8080").unwrap();
        // Test logic
    }
}
```

### Property-Based Testing

```rust
use proptest::prelude::*;

proptest! {
    #[test]
    fn test_port_roundtrip(port in 1u16..=65535) {
        let p = Port::new(port).unwrap();
        assert_eq!(p.value(), port);
    }
}
```

### Integration Tests

```rust
// tests/integration_tests.rs
#[tokio::test]
async fn test_wait_for_postgres() {
    let result = waitup::wait_for(
        &[Target::tcp("localhost:5432").unwrap()],
        WaitConfig::default().timeout(Duration::from_secs(30))
    ).await;

    assert!(result.is_ok());
}
```

### Test Organization

```
tests/
├── integration_tests.rs      # End-to-end tests
├── docker_tests.rs            # Docker-specific tests
├── kubernetes_tests.rs        # Kubernetes integration
└── common/
    └── mod.rs                 # Shared test utilities
```

## Extension Points

### Custom Target Checker

```rust
use waitup::{AsyncTargetChecker, Target, ConnectionError};

struct GrpcChecker;

#[async_trait]
impl AsyncTargetChecker for GrpcChecker {
    async fn check_target(&self, target: &Target) -> Result<(), ConnectionError> {
        // Custom gRPC health check logic
        Ok(())
    }
}
```

### Custom Retry Strategy

```rust
use waitup::{AsyncRetryStrategy, WaitForError};

struct LinearBackoffStrategy {
    interval: Duration,
}

#[async_trait]
impl AsyncRetryStrategy for LinearBackoffStrategy {
    async fn execute_with_retry<F, T>(&self, mut operation: F) -> Result<T, WaitForError>
    where
        F: FnMut() -> Result<T, WaitForError> + Send,
    {
        loop {
            match operation() {
                Ok(result) => return Ok(result),
                Err(e) => {
                    tokio::time::sleep(self.interval).await;
                }
            }
        }
    }
}
```

## Performance Tips

### Profiling

```bash
# CPU profiling
cargo build --release
perf record --call-graph=dwarf ./target/release/waitup db:5432
perf report

# Memory profiling
valgrind --tool=massif ./target/release/waitup db:5432
ms_print massif.out.*
```

### Benchmarking

```rust
// benches/connection_bench.rs
use criterion::{criterion_group, criterion_main, Criterion};

fn benchmark_tcp_connection(c: &mut Criterion) {
    c.bench_function("tcp connection", |b| {
        b.to_async(tokio::runtime::Runtime::new().unwrap())
            .iter(|| async {
                // Benchmark code
            });
    });
}

criterion_group!(benches, benchmark_tcp_connection);
criterion_main!(benches);
```

Run with:
```bash
cargo bench
```

### Optimization Flags

```toml
# Cargo.toml
[profile.release]
opt-level = 3
lto = "fat"
codegen-units = 1
strip = true
```

## Debugging

### Logging

```bash
# Enable debug logging
RUST_LOG=waitup=debug cargo run -- db:5432

# Trace level for detailed output
RUST_LOG=waitup=trace cargo run -- db:5432 --verbose
```

### GDB/LLDB

```bash
# Debug build
cargo build
rust-gdb ./target/debug/waitup

# Set breakpoints
(gdb) break waitup::connection::check_target
(gdb) run db:5432
```

### Tokio Console

```bash
# Add to Cargo.toml (dev only)
[dependencies]
console-subscriber = "0.1"

# Run with tokio console
cargo run --features tokio-console -- db:5432
tokio-console
```

## Common Development Tasks

### Adding a New Target Type

1. Define target variant in `types.rs`:
```rust
pub enum Target {
    Tcp { host: Hostname, port: Port },
    Http { url: Url, expected_status: u16, headers: HeaderMap },
    Grpc { host: Hostname, port: Port, service: String }, // New
}
```

2. Implement checker in `connection.rs`:
```rust
async fn check_grpc_target(host: &Hostname, port: &Port, service: &str) -> Result<(), ConnectionError> {
    // Implementation
}
```

3. Update parser in `target.rs`:
```rust
pub fn parse_target(s: &str) -> Result<Target, TargetError> {
    // Add grpc:// parsing
}
```

4. Add tests in `tests/grpc_tests.rs`

### Adding Configuration Options

1. Add field to `WaitConfig` in `types.rs`
2. Update builder in `config.rs`
3. Parse CLI arg in `cli.rs`
4. Update documentation
5. Add migration notes if breaking

### Release Checklist

```bash
# 1. Update version
# Edit Cargo.toml, update CHANGELOG.md

# 2. Run full test suite
cargo test --all-features
cargo clippy --all-targets
cargo audit

# 3. Build for all targets
cargo build --release --target x86_64-unknown-linux-musl
cargo build --release --target x86_64-apple-darwin
cargo build --release --target x86_64-pc-windows-gnu

# 4. Tag and push
git tag -a v1.2.3 -m "Release v1.2.3"
git push origin v1.2.3

# 5. Publish to crates.io
cargo publish
```

## Troubleshooting Development Issues

**Linker errors on Linux:**
```bash
sudo apt-get install musl-tools
rustup target add x86_64-unknown-linux-musl
```

**Slow compile times:**
```bash
# Use mold linker
cargo install -f cargo-binutils
rustup component add llvm-tools-preview

# Add to .cargo/config.toml
[target.x86_64-unknown-linux-gnu]
linker = "clang"
rustflags = ["-C", "link-arg=-fuse-ld=/usr/bin/mold"]
```

**Test failures with Docker:**
```bash
# Check Docker daemon
docker ps

# Restart test containers
docker-compose -f docker-compose.test.yml down -v
docker-compose -f docker-compose.test.yml up -d
```

## Resources

- [Rust API Guidelines](https://rust-lang.github.io/api-guidelines/)
- [Tokio Tutorial](https://tokio.rs/tokio/tutorial)
- [Async Rust Book](https://rust-lang.github.io/async-book/)
- [Architecture Documentation](Architecture)
