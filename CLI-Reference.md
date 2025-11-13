# CLI Reference

Advanced command-line interface reference. For basic usage, see the [main README](https://github.com/grok-rs/waitup#readme).

## Syntax

```bash
waitup [OPTIONS] <TARGET>... [-- <COMMAND>...]
```

## Options Reference

### Timing Options

| Option | Short | Default | Description |
|--------|-------|---------|------------|
| `--timeout <DURATION>` | `-t` | `30s` | Total timeout for all checks |
| `--interval <DURATION>` | `-i` | `1s` | Initial retry interval |
| `--max-interval <DURATION>` | | `30s` | Maximum interval for exponential backoff |
| `--connection-timeout <DURATION>` | | `10s` | Per-attempt connection timeout |
| `--retry-limit <COUNT>` | | unlimited | Maximum retry attempts |

### Strategy Options

| Option | Description |
|--------|------------|
| `--all` | Wait for ALL targets (default) |
| `--any` | Wait for ANY target (first available) |

### HTTP Options

| Option | Description |
|--------|------------|
| `--expect-status <CODE>` | Expected HTTP status code (default: 200) |
| `--header <NAME:VALUE>` | Custom HTTP header (repeatable) |

### Output Options

| Option | Short | Description |
|--------|-------|------------|
| `--verbose` | `-v` | Show detailed progress |
| `--quiet` | `-q` | Suppress output except errors |
| `--json` | | Output JSON format |

## Time Format

Duration format: `30s`, `2m`, `1h30m`, `500ms`, `1h`

## Exit Codes

| Code | Meaning | Use Case |
|------|---------|----------|
| `0` | Success | All targets reachable |
| `1` | Timeout | Connection failed within timeout |
| `2` | Invalid Arguments | Configuration error |
| `3` | Command Failed | Executed command returned non-zero |

## Advanced Patterns

### Custom Exponential Backoff

```bash
# Start at 500ms, max 10s intervals
waitup slow-service:8080 \
  --interval 500ms \
  --max-interval 10s \
  --timeout 5m

# Fixed interval (no backoff)
waitup api:8080 --interval 2s --max-interval 2s
```

### Limited Retry Attempts

```bash
# Try exactly 5 times
waitup flaky-service:8080 --retry-limit 5 --interval 1s

# Fast fail for health checks
waitup api:8080 --retry-limit 1 --connection-timeout 3s
```

### HTTP Status Codes

```bash
# Accept 204 No Content
waitup http://api/health --expect-status 204

# Accept any 2xx status
waitup http://api/health --expect-status 2xx

# Accept 200 or 204
waitup http://api/health --expect-status 200,204
```

### Multiple HTTP Headers

```bash
waitup https://api.example.com/health \
  --header "Authorization:Bearer token" \
  --header "X-API-Key:secret" \
  --header "Accept:application/json"
```

### IPv6 Support

```bash
# IPv6 loopback
waitup [::1]:8080

# IPv6 address with port
waitup [2001:db8::1]:5432

# Mixed IPv4 and IPv6
waitup localhost:8080 [::1]:9000 --all
```

### Failover Scenarios

```bash
# Connect to first available database
waitup primary.db:5432 secondary.db:5432 backup.db:5432 --any

# Any of multiple API endpoints
waitup https://api1.example.com/health \
       https://api2.example.com/health \
       https://api3.example.com/health \
  --any --timeout 30s
```

### Complex Command Execution

```bash
# Execute script with arguments
waitup db:5432 -- ./migrate.sh --env production

# Shell command with pipes
waitup redis:6379 -- bash -c "echo 'Ready' | tee /tmp/status"

# Multiple services, complex startup
waitup db:5432 redis:6379 rabbitmq:5672 --all --timeout 5m -- \
  bash -c "npm run migrate && npm start"
```

### JSON Output Parsing

```bash
# Parse with jq
RESULT=$(waitup db:5432 --json --quiet)
SUCCESS=$(echo "$RESULT" | jq -r '.success')
ELAPSED=$(echo "$RESULT" | jq -r '.elapsed_ms')

if [ "$SUCCESS" = "true" ]; then
  echo "Connected in ${ELAPSED}ms"
fi

# Extract target details
waitup db:5432 redis:6379 --json | \
  jq -r '.targets[] | "\(.target): \(.success)"'
```

Example JSON output:
```json
{
  "success": true,
  "elapsed_ms": 2341,
  "total_attempts": 3,
  "targets": [
    {
      "target": "db:5432",
      "success": true,
      "elapsed_ms": 1205,
      "attempts": 2,
      "error": null
    }
  ]
}
```

### Environment Variables

```bash
# Set defaults
export WAITUP_TIMEOUT=60s
export WAITUP_INTERVAL=2s

# Use with overrides
waitup db:5432                    # Uses 60s timeout
waitup db:5432 --timeout 30s      # Override to 30s
```

### Docker Compose Integration

```yaml
services:
  app:
    image: myapp
    command: ["waitup", "postgres:5432", "redis:6379", "--", "npm", "start"]
    environment:
      - WAITUP_TIMEOUT=120s
```

### Kubernetes Init Container

```yaml
initContainers:
- name: wait-for-services
  image: ghcr.io/grok-rs/waitup:latest
  args:
    - "postgres:5432"
    - "redis:6379"
    - "--timeout"
    - "300s"
    - "--verbose"
```

### Health Check Script

```bash
#!/bin/bash
# health-check.sh

waitup localhost:8080/health \
  --expect-status 200 \
  --connection-timeout 5s \
  --retry-limit 1 \
  --quiet

exit $?
```

### CI/CD Pipeline Usage

```bash
# Start services and run tests
docker-compose up -d
waitup localhost:5432 localhost:6379 --timeout 60s -- npm test

# With proper cleanup
trap "docker-compose down" EXIT
docker-compose up -d
waitup db:5432 redis:6379 --all --json --timeout 30s
npm test
```

## Debugging

**Verbose mode:**
```bash
waitup db:5432 --verbose
```

**Test connectivity:**
```bash
# Quick connection test
waitup google.com:80 --timeout 5s

# Test with immediate failure
waitup localhost:99999 --retry-limit 1
```

**Check DNS resolution:**
```bash
# Will show DNS errors if hostname doesn't resolve
waitup nonexistent.example.com:80 --verbose
```
