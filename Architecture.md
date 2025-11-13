# Architecture

Internal architecture and design principles of waitup.

## Overview

waitup is a Rust CLI tool and library for high-performance network availability checking. The architecture emphasizes type safety, async performance, and zero-cost abstractions.

## Design Principles

**Type Safety**: NewType wrappers (`Port`, `Hostname`), builder pattern with compile-time validation, strong typing prevents network programming errors.

**Zero-Cost Abstractions**: Generic parameters, inline functions, small string optimization, minimal allocations.

**Async-First**: Built on Tokio for async I/O, concurrent strategies (all vs any), graceful cancellation.

**Composable**: Trait-based extensibility, pluggable retry strategies, modular single-responsibility components.

## Module Structure

```
waitup/
├── lib.rs            # Public API
├── main.rs           # CLI entry
├── cli.rs            # Command-line parsing
├── types.rs          # Core types
├── target.rs         # Target abstraction (TCP/HTTP)
├── config.rs         # Configuration builders
├── connection.rs     # Connection logic
├── async_traits.rs   # Strategy traits
├── error.rs          # Error handling
└── security.rs       # Input validation
```

## Core Components

### Target System

```rust
pub enum Target {
    Tcp { host: Hostname, port: Port },
    Http { url: Url, expected_status: u16, headers: HeaderMap },
}
```

Type-safe construction prevents invalid hostnames/ports at compile time. Builder pattern for complex configurations. Unified interface for TCP and HTTP.

### Configuration System

```rust
pub struct WaitConfig {
    pub timeout: Duration,
    pub initial_interval: Duration,
    pub max_interval: Duration,
    pub connection_timeout: Duration,
    pub max_retries: Option<usize>,
    pub wait_for_any: bool,
    pub cancellation_token: Option<CancellationToken>,
}
```

Sensible defaults with progressive disclosure. Invalid configurations caught at build time.

### Connection Engine

Implements core waiting logic:
- Exponential backoff adapts to network conditions
- Concurrent execution for multiple targets
- Graceful cancellation without resource leaks
- Optional progress reporting

### Async Strategy System

```rust
pub trait AsyncTargetChecker: Send + Sync {
    async fn check_target(&self, target: &Target) -> Result<(), ConnectionError>;
}

pub trait AsyncConnectionStrategy: Send + Sync {
    async fn wait_for_targets(&self, targets: &[Target], config: &WaitConfig) -> WaitResult;
}
```

Extensible through traits, easy to mock for testing, supports custom strategies.

## Data Flow

```
CLI Args → Parse → Targets → Config → Strategy → Results
   ↓        ↓        ↓         ↓         ↓         ↓
main.rs  cli.rs  target.rs config.rs  async   types.rs
```

**Input Processing**: CLI args via clap, environment variables, target string parsing.

**Configuration**: Builder pattern with validation at construction.

**Execution**: Strategy selection (`WaitForAllStrategy` vs `WaitForAnyStrategy`), concurrent async tasks, optional progress indicators.

**Results**: Aggregation, error context preservation, exit code determination.

## Error Handling

```rust
pub enum WaitForError {
    InvalidTarget(String),
    InvalidConfiguration(String),
    ConnectionFailed(ConnectionError),
    Timeout(Duration),
    Cancelled,
}
```

Structured errors with context, error chaining preserves root cause, user-friendly messages, consistent exit codes.

## Performance

**Memory Efficiency:**
- Small string optimization for hostnames
- Buffer and connection pool reuse
- Prefer stack over heap allocation

**Network Optimization:**
- HTTP client connection pooling
- Parallel target checking
- Exponential backoff reduces server load

**Compile-Time Optimization:**
- Link-time optimization (LTO) in release
- Dead code elimination
- Aggressive inline expansion

## Security

**Input Validation**: All external inputs validated before use.

**Rate Limiting**: Protection against excessive requests.

**Safe Defaults**: Secure configuration out-of-the-box.

**No Sensitive Logging**: Credentials never logged.

## Extension Points

### Custom Target Types

```rust
struct CustomChecker;

impl AsyncTargetChecker for CustomChecker {
    async fn check_target(&self, target: &Target) -> Result<(), ConnectionError> {
        // Custom protocol logic
    }
}
```

### Custom Retry Strategies

```rust
struct CustomRetryStrategy;

impl AsyncRetryStrategy for CustomRetryStrategy {
    async fn execute_with_retry<F, T>(&self, operation: F) -> Result<T, WaitForError> {
        // Custom backoff algorithm
    }
}
```

## Testing

**Unit Tests**: Comprehensive per-module tests.

**Property-Based**: Using `proptest` for edge cases.

**Integration**: End-to-end tests in `tests/`.

**Parameterized**: Using `test-case` for systematic testing.

## Build System

**Cargo Features**: Default features for full functionality, optional features for minimal builds.

**Cross-Compilation**: Multi-platform support (Linux, macOS, Windows), static linking for portability.

**Configuration**: Cross.toml defines compilation targets.
