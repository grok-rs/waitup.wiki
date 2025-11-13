# Configuration

Advanced configuration patterns and environment-specific setups. For basic options, see the [main README](https://github.com/grok-rs/waitup#readme).

## Configuration Priority

1. Command-line flags (highest)
2. Environment variables
3. Default values (lowest)

```bash
# Example with WAITUP_TIMEOUT=60s set
waitup db:5432                  # Uses 60s from environment
waitup db:5432 --timeout 30s    # Uses 30s from flag
```

## Environment Variables

| Variable | Default | Description |
|----------|---------|------------|
| `WAITUP_TIMEOUT` | `30s` | Total timeout for checks |
| `WAITUP_INTERVAL` | `1s` | Initial retry interval |
| `WAITUP_CONNECTION_TIMEOUT` | `10s` | Per-attempt timeout |

## Multi-Environment Setup

### Development

```bash
# ~/.bashrc or ~/.zshrc
export WAITUP_TIMEOUT=30s
export WAITUP_INTERVAL=1s

# Quick aliases
alias wdb='waitup localhost:5432'
alias wredis='waitup localhost:6379'
alias wapi='waitup localhost:8080'
```

### Staging/Production

```bash
# /etc/environment or systemd service file
WAITUP_TIMEOUT=300s
WAITUP_INTERVAL=5s
WAITUP_CONNECTION_TIMEOUT=30s
```

### Environment Files

```bash
# dev.env
WAITUP_TIMEOUT=30s
WAITUP_INTERVAL=1s

# prod.env
WAITUP_TIMEOUT=300s
WAITUP_INTERVAL=5s

# Usage
source prod.env
waitup db:5432 redis:6379 --all
```

## Docker Configuration

### Dockerfile

```dockerfile
ENV WAITUP_TIMEOUT=120s
ENV WAITUP_INTERVAL=2s
ENTRYPOINT ["waitup", "postgres:5432", "--", "npm", "start"]
```

### Docker Compose

```yaml
services:
  app:
    image: myapp
    command: ["waitup", "postgres:5432", "redis:6379", "--", "npm", "start"]
    environment:
      WAITUP_TIMEOUT: "120s"
      WAITUP_INTERVAL: "2s"
```

## Kubernetes Configuration

### ConfigMap

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: waitup-config
data:
  WAITUP_TIMEOUT: "300s"
  WAITUP_INTERVAL: "5s"
  WAITUP_CONNECTION_TIMEOUT: "30s"
```

### Pod Configuration

```yaml
spec:
  initContainers:
  - name: wait-for-services
    image: ghcr.io/grok-rs/waitup:latest
    args: ["postgres:5432", "redis:6379", "--all"]
    envFrom:
    - configMapRef:
        name: waitup-config
```

## CI/CD Configuration

### GitHub Actions

```yaml
jobs:
  test:
    env:
      WAITUP_TIMEOUT: "120s"
      WAITUP_INTERVAL: "2s"
    steps:
      - run: waitup localhost:5432 localhost:6379 --all
      - run: npm test
```

### GitLab CI

```yaml
test:
  variables:
    WAITUP_TIMEOUT: "120s"
    WAITUP_INTERVAL: "2s"
  script:
    - waitup db:5432 redis:6379 --all
    - npm test
```

## Advanced Patterns

### Exponential Backoff Tuning

```bash
# Fast initial checks, longer max intervals
waitup slow-service:8080 \
  --interval 100ms \
  --max-interval 30s \
  --timeout 5m

# Conservative for unreliable services
waitup unreliable:8080 \
  --interval 5s \
  --max-interval 60s \
  --retry-limit 20

# Fixed interval (no exponential backoff)
waitup api:8080 --interval 2s --max-interval 2s
```

### Service-Specific Configuration

```bash
# Database (slow startup)
waitup postgres:5432 --timeout 120s --interval 5s

# Cache (fast startup)
waitup redis:6379 --timeout 30s --interval 1s

# External API (with retry limits)
waitup external-api.com:443 --timeout 60s --retry-limit 10
```

### Wrapper Functions

```bash
# wait-for-service.sh
wait_for() {
  local service=$1
  local timeout=${2:-60s}

  echo "Waiting for $service..."
  if waitup "$service" --timeout "$timeout" --verbose; then
    echo "✓ $service ready"
    return 0
  else
    echo "✗ $service failed to start"
    return 1
  fi
}

# Usage
wait_for "postgres:5432" "2m"
wait_for "redis:6379"
```

### Configuration from File

```bash
#!/bin/bash
# config-loader.sh

SERVICE=$1
CONFIG_FILE="services.json"

TARGET=$(jq -r ".services.${SERVICE}.target" "$CONFIG_FILE")
TIMEOUT=$(jq -r ".services.${SERVICE}.timeout" "$CONFIG_FILE")
INTERVAL=$(jq -r ".services.${SERVICE}.interval" "$CONFIG_FILE")

waitup "$TARGET" --timeout "$TIMEOUT" --interval "$INTERVAL"
```

```json
{
  "services": {
    "database": {
      "target": "postgres:5432",
      "timeout": "120s",
      "interval": "5s"
    },
    "cache": {
      "target": "redis:6379",
      "timeout": "30s",
      "interval": "1s"
    }
  }
}
```

## Validation Rules

### Valid

```bash
waitup target:port --timeout 60s --interval 1s
waitup target:port --timeout 60s --max-interval 30s
waitup target:port --retry-limit 10
```

### Invalid (will error)

```bash
# max-interval < interval
waitup target:port --interval 60s --max-interval 30s

# connection-timeout > timeout
waitup target:port --timeout 10s --connection-timeout 30s

# retry-limit = 0
waitup target:port --retry-limit 0
```

## Monitoring Integration

### JSON Output Parsing

```bash
# Capture structured output
RESULT=$(waitup db:5432 redis:6379 --json --timeout 30s)

# Parse results
SUCCESS=$(echo "$RESULT" | jq -r '.success')
ELAPSED=$(echo "$RESULT" | jq -r '.elapsed_ms')
ATTEMPTS=$(echo "$RESULT" | jq -r '.total_attempts')

echo "Status: $SUCCESS, Time: ${ELAPSED}ms, Attempts: $ATTEMPTS"
```

### Health Check Script

```bash
#!/bin/bash
# health-check.sh

SERVICES=("db:5432" "redis:6379" "api:8080")
TIMEOUT=${HEALTH_TIMEOUT:-30s}

for service in "${SERVICES[@]}"; do
  if ! waitup "$service" --timeout "$TIMEOUT" --quiet; then
    echo "CRITICAL: $service is down"
    exit 2
  fi
done

echo "OK: All services healthy"
exit 0
```

## Best Practices

**Environment-specific timeouts:**
```bash
# Development (fast feedback)
export WAITUP_TIMEOUT=30s WAITUP_INTERVAL=1s

# Production (resilient)
export WAITUP_TIMEOUT=300s WAITUP_INTERVAL=5s
```

**Graceful degradation:**
```bash
waitup primary:8080 --timeout 30s || \
waitup backup:8080 --timeout 30s || \
exit 1
```

**Resource-appropriate timeouts:**
```bash
# Light services
waitup redis:6379 --timeout 30s

# Heavy services (databases with migrations)
waitup postgres:5432 --timeout 180s --interval 10s
```
