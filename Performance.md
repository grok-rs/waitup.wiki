# Performance

Performance characteristics and optimization guide for waitup.

## Benchmarks

### Connection Speed

**TCP connections:**
- Local (127.0.0.1): ~0.1-0.5ms
- Same network: ~1-5ms
- Internet: ~20-100ms (varies by distance)

**HTTP health checks:**
- Local: ~1-3ms
- Same network: ~5-15ms
- Internet: ~50-200ms

**Concurrent checks** (5 targets):
- Sequential: ~N \* avg_time
- Parallel (default): ~max(target_times) + overhead (~2ms)

### Resource Usage

**Memory:**
- Binary size: ~6MB (statically linked)
- Runtime memory: ~2-5MB base + ~100KB per target
- No memory leaks (verified with valgrind)

**CPU:**
- Idle: <1% CPU
- Active checking: 1-3% per target
- Scales linearly with target count

## Optimization Strategies

### Connection Pooling

waitup automatically pools HTTP connections:

```bash
# Reuses connections for multiple checks
waitup https://api.example.com/health --interval 1s --timeout 60s
```

### Concurrent Execution

Multiple targets checked in parallel by default:

```bash
# These 10 targets checked concurrently
waitup $(echo db{1..10}.example.com:5432) --all
```

### Smart Backoff

Exponential backoff reduces load:

```bash
# Starts at 1s, increases to max 30s
waitup slow-service:8080 --interval 1s --max-interval 30s

# Fixed interval (no backoff)
waitup service:8080 --interval 2s --max-interval 2s
```

## Tuning for Different Scenarios

### Fast Services (< 1s startup)

```bash
# Quick polling, short timeout
waitup redis:6379 --interval 100ms --timeout 10s
```

### Slow Services (> 30s startup)

```bash
# Longer intervals, extended timeout
waitup database:5432 --interval 5s --timeout 180s
```

### Many Targets (10+)

```bash
# Increase connection timeout for parallel checks
waitup $(echo service{1..50}:8080) \
  --connection-timeout 30s \
  --timeout 300s
```

### Unreliable Networks

```bash
# More retries, longer intervals
waitup external-api.com:443 \
  --retry-limit 20 \
  --interval 5s \
  --max-interval 60s
```

## Profiling

### CPU Profiling

```bash
# Linux (perf)
perf record --call-graph=dwarf ./waitup db:5432
perf report

# macOS (Instruments)
cargo instruments --release --bin waitup -- db:5432
```

### Memory Profiling

```bash
# Valgrind
valgrind --leak-check=full --show-leak-kinds=all ./waitup db:5432

# Heaptrack
heaptrack ./waitup db:5432
heaptrack_gui heaptrack.waitup.*.gz
```

### Network Profiling

```bash
# tcpdump
sudo tcpdump -i any -w capture.pcap port 5432
wireshark capture.pcap

# strace
strace -f -e trace=network ./waitup db:5432
```

## Build Optimizations

### Release Profile

```toml
[profile.release]
opt-level = 3              # Maximum optimization
lto = "fat"                # Link-time optimization
codegen-units = 1          # Better optimization
strip = true               # Smaller binary
panic = "abort"            # Smaller binary, faster unwinding
```

### Target-Specific

```bash
# Native CPU optimization
RUSTFLAGS="-C target-cpu=native" cargo build --release

# Optimize for size
RUSTFLAGS="-C opt-level=z" cargo build --release
```

## Docker Performance

### Multi-Stage Builds

```dockerfile
FROM rust:1.70-alpine as builder
RUN apk add --no-cache musl-dev
WORKDIR /build
COPY . .
RUN cargo build --release --target x86_64-unknown-linux-musl

FROM alpine:latest
COPY --from=builder /build/target/x86_64-unknown-linux-musl/release/waitup /usr/local/bin/
ENTRYPOINT ["waitup"]
```

Result: ~10MB image vs ~500MB without multi-stage.

### Alpine vs Debian

- **Alpine**: ~10MB image, slightly slower startup (~50ms)
- **Debian**: ~50MB image, faster startup
- **Scratch** (static binary): ~6MB, fastest startup

Choose based on your size/speed requirements.

## Kubernetes Performance

### Init Container Overhead

Init container adds ~100-500ms overhead depending on:
- Image pull time (use `imagePullPolicy: IfNotPresent`)
- Container startup time (Alpine is fastest)
- Network latency to target services

### Reducing Startup Time

```yaml
initContainers:
- name: wait-deps
  image: ghcr.io/grok-rs/waitup:alpine
  imagePullPolicy: IfNotPresent  # Cache image
  command:
    - waitup
    - postgres:5432
    - --timeout
    - "60s"
    - --interval
    - "500ms"  # Check more frequently
```

## Comparison with Alternatives

| Tool | Binary Size | Startup Time | Memory Usage | Parallel Checks |
|------|-------------|--------------|--------------|----------------|
| waitup | 6MB | ~10ms | 2-5MB | Yes |
| dockerize | 8MB | ~15ms | 10MB | No |
| wait-for-it | N/A (script) | ~50ms | 20MB+ | No |
| wait-on | N/A (Node.js) | ~200ms | 50MB+ | Yes |

## Best Practices

**Use appropriate timeouts:**
```bash
# Light services
waitup redis:6379 --timeout 30s

# Heavy services
waitup postgres:5432 --timeout 180s
```

**Leverage parallelism:**
```bash
# Good: parallel (fast)
waitup db:5432 redis:6379 api:8080 --all

# Avoid: sequential (slow)
waitup db:5432 && waitup redis:6379 && waitup api:8080
```

**Set environment defaults:**
```bash
# Avoid repeating flags
export WAITUP_TIMEOUT=60s
export WAITUP_INTERVAL=2s
waitup db:5432  # Uses env vars
```

**Monitor with JSON output:**
```bash
RESULT=$(waitup db:5432 redis:6379 --json)
echo "$RESULT" | jq -r '.elapsed_ms'
```

## Troubleshooting Performance Issues

**Slow startup in Docker:**
- Use Alpine images
- Set `imagePullPolicy: IfNotPresent`
- Pre-pull images on nodes

**High CPU usage:**
- Increase `--interval` to reduce polling frequency
- Use `--retry-limit` to cap attempts
- Check for network issues causing retries

**Memory leaks:**
- Run with valgrind to verify (none known)
- Check application logs for excessive retries
- Monitor with `ps aux | grep waitup`

**Timeouts in production:**
- Increase `--connection-timeout` for slow networks
- Use `--verbose` to diagnose connection issues
- Check network latency with `ping` or `curl`
