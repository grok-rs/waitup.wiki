# Configuration

Complete guide to waitup configuration options, environment variables, and settings.

## Configuration Methods

waitup can be configured through:

1. **Command-line arguments** (highest priority)
2. **Environment variables** (medium priority) 
3. **Default values** (lowest priority)

## Environment Variables

Set default values to avoid repetitive command-line flags:

### Timing Configuration

| Variable | Description | Default | Example |
|----------|-------------|---------|---------|
| `WAITUP_TIMEOUT` | Total timeout for all checks | `30s` | `export WAITUP_TIMEOUT=120s` |
| `WAITUP_INTERVAL` | Initial retry interval | `1s` | `export WAITUP_INTERVAL=2s` |
| `WAITUP_CONNECTION_TIMEOUT` | Per-attempt timeout | `10s` | `export WAITUP_CONNECTION_TIMEOUT=5s` |

### Usage Examples

```bash
# Set defaults in your shell profile
echo 'export WAITUP_TIMEOUT=60s' >> ~/.bashrc
echo 'export WAITUP_INTERVAL=2s' >> ~/.bashrc
source ~/.bashrc

# Now commands use these defaults
waitup db:5432  # Uses 60s timeout, 2s interval

# Override with explicit flags
waitup db:5432 --timeout 30s  # Uses 30s timeout, 2s interval
```

## Command-Line Options

Complete reference of all configuration options.

### Timing Options

```bash
# Basic timeout configuration
waitup target:port --timeout 2m
waitup target:port --interval 5s  
waitup target:port --max-interval 30s

# Connection-specific timeout
waitup target:port --connection-timeout 10s

# Retry limits
waitup target:port --retry-limit 10
```

### Strategy Options

```bash
# Wait for ALL targets (default)
waitup db:5432 redis:6379 --all

# Wait for ANY target to succeed
waitup primary-db:5432 backup-db:5432 --any
```

### HTTP Configuration

```bash
# Expected status code
waitup https://api.com/health --expect-status 200

# Custom headers
waitup https://api.com/health \
  --header "Authorization:Bearer token" \
  --header "Content-Type:application/json"
```

### Output Configuration

```bash
# Verbose output
waitup target:port --verbose

# Quiet mode
waitup target:port --quiet

# JSON output
waitup target:port --json
```

## Configuration Patterns

### Development Environment

```bash
# ~/.bashrc or ~/.zshrc
export WAITUP_TIMEOUT=60s
export WAITUP_INTERVAL=1s

# Quick dev checks
alias wait-db='waitup localhost:5432'
alias wait-redis='waitup localhost:6379' 
alias wait-api='waitup localhost:8080'
```

### Production Environment

```bash
# Longer timeouts for production
export WAITUP_TIMEOUT=300s
export WAITUP_INTERVAL=5s
export WAITUP_CONNECTION_TIMEOUT=30s

# Use in startup scripts
waitup postgres:5432 redis:6379 --all --timeout 300s -- npm start
```

### CI/CD Environment

```bash
# GitHub Actions
env:
  WAITUP_TIMEOUT: "120s"
  WAITUP_INTERVAL: "2s"
  
run: |
  waitup localhost:5432 localhost:6379 --all
  npm test
```

### Docker Environment

```dockerfile
# Set defaults in Dockerfile
ENV WAITUP_TIMEOUT=120s
ENV WAITUP_INTERVAL=2s

# Use in entrypoint
ENTRYPOINT ["waitup", "postgres:5432", "--", "npm", "start"]
```

### Kubernetes Environment

```yaml
# ConfigMap for waitup settings
apiVersion: v1
kind: ConfigMap
metadata:
  name: waitup-config
data:
  WAITUP_TIMEOUT: "300s"
  WAITUP_INTERVAL: "5s"

---
# Use in Pod
spec:
  containers:
  - name: app
    envFrom:
    - configMapRef:
        name: waitup-config
```

## Advanced Configuration

### Exponential Backoff Tuning

```bash
# Fast initial checks, longer max intervals
waitup slow-service:8080 \
  --interval 100ms \
  --max-interval 30s \
  --timeout 5m

# Conservative backoff for unreliable services
waitup unreliable-service:8080 \
  --interval 5s \
  --max-interval 60s \
  --retry-limit 20
```

### Multi-Environment Configuration

```bash
# development.env
WAITUP_TIMEOUT=30s
WAITUP_INTERVAL=1s

# staging.env
WAITUP_TIMEOUT=120s
WAITUP_INTERVAL=2s

# production.env
WAITUP_TIMEOUT=300s
WAITUP_INTERVAL=5s

# Usage
source production.env
waitup db:5432 redis:6379 --all
```

### Service-Specific Configuration

```bash
# Database (slow startup)
waitup postgres:5432 --timeout 120s --interval 5s

# Cache (fast startup)  
waitup redis:6379 --timeout 30s --interval 1s

# API (health check)
waitup https://api.com/health --expect-status 200 --timeout 60s
```

## Configuration Validation

waitup validates configuration at startup:

### Valid Configurations

```bash
# These are valid
waitup target:port --timeout 60s --interval 1s
waitup target:port --timeout 60s --max-interval 30s
waitup target:port --retry-limit 10
```

### Invalid Configurations

```bash
# These will fail
waitup target:port --interval 60s --max-interval 30s  # max < interval
waitup target:port --timeout 10s --connection-timeout 30s  # connection > total
waitup target:port --retry-limit 0  # must be > 0
```

### Configuration Precedence

When the same option is specified multiple ways:

1. **Command-line flag** (highest priority)
2. **Environment variable** 
3. **Default value** (lowest priority)

```bash
# Example with WAITUP_TIMEOUT=60s set
waitup target:port                    # Uses 60s from env var
waitup target:port --timeout 30s      # Uses 30s from flag (overrides env)
```

## Shell Integration

### Bash Completion

```bash
# Enable completions
waitup --generate-completion bash > ~/.local/share/bash-completion/completions/waitup
source ~/.bashrc

# Now tab completion works
waitup <TAB>  # Shows available options
```

### Shell Aliases

```bash
# Useful aliases
alias wdb='waitup localhost:5432'
alias wredis='waitup localhost:6379'
alias wapi='waitup localhost:8080'
alias wall='waitup localhost:5432 localhost:6379 localhost:8080 --all'

# With custom timeouts
alias wdb-long='waitup localhost:5432 --timeout 2m'
alias wapi-quick='waitup localhost:8080 --timeout 10s'
```

### Shell Functions

```bash
# Wait for service with custom message
wait_for() {
  echo "Waiting for $1..."
  if waitup "$1" --timeout "${2:-60s}" --verbose; then
    echo "✓ $1 is ready!"
  else
    echo "✗ $1 failed to start within ${2:-60s}"
    return 1
  fi
}

# Usage
wait_for "postgres:5432" "2m"
wait_for "api:8080"
```

## Configuration Files

While waitup doesn't use configuration files directly, you can create wrapper scripts:

### YAML Configuration (via script)

```yaml
# waitup-config.yml
default:
  timeout: "60s"
  interval: "2s"
  
services:
  database:
    target: "postgres:5432"
    timeout: "120s"
    interval: "5s"
    
  cache:
    target: "redis:6379" 
    timeout: "30s"
    interval: "1s"
```

```bash
#!/bin/bash
# waitup-wrapper.sh
SERVICE=$1
CONFIG=$(yq eval ".services.${SERVICE}" waitup-config.yml)

TARGET=$(echo "$CONFIG" | yq eval '.target' -)
TIMEOUT=$(echo "$CONFIG" | yq eval '.timeout' -)
INTERVAL=$(echo "$CONFIG" | yq eval '.interval' -)

waitup "$TARGET" --timeout "$TIMEOUT" --interval "$INTERVAL"
```

### JSON Configuration

```json
{
  "services": {
    "web": {
      "targets": ["api:8080", "worker:8081"], 
      "timeout": "60s",
      "strategy": "all"
    },
    "data": {
      "targets": ["postgres:5432", "redis:6379"],
      "timeout": "120s", 
      "strategy": "all"
    }
  }
}
```

## Monitoring Configuration

### JSON Output for Monitoring

```bash
# Structured output for monitoring tools
RESULT=$(waitup db:5432 redis:6379 --json --timeout 30s)

# Parse with jq
echo "$RESULT" | jq -r '.success'
echo "$RESULT" | jq -r '.targets[] | "\(.target): \(.success)"'
```

### Prometheus Integration

```bash
# Generate metrics
waitup api:8080 --json | jq -r '
  .targets[] | 
  "waitup_check{target=\"\(.target)\",success=\"\(.success)\"} \(.elapsed_ms)"
' | curl -X POST http://pushgateway:9091/metrics/job/waitup -d @-
```

### Health Check Scripts

```bash
#!/bin/bash
# health-check.sh

# Load configuration
source /etc/waitup/config.env

# Check services
for service in "${SERVICES[@]}"; do
  if ! waitup "$service" --timeout "$HEALTH_TIMEOUT" --quiet; then
    echo "CRITICAL: $service is down"
    exit 2
  fi
done

echo "OK: All services healthy"
exit 0
```

## Best Practices

### 1. Environment-Specific Timeouts

```bash
# Development (fast feedback)
export WAITUP_TIMEOUT=30s
export WAITUP_INTERVAL=1s

# Production (resilient)  
export WAITUP_TIMEOUT=300s
export WAITUP_INTERVAL=5s
```

### 2. Service-Specific Configuration

```bash
# Fast services
waitup redis:6379 --timeout 30s

# Slow services
waitup postgres:5432 --timeout 120s --interval 5s

# External services  
waitup external-api.com:443 --timeout 60s --retry-limit 10
```

### 3. Graceful Degradation

```bash
# Primary service with fallback
waitup primary-api:8080 --timeout 30s || \
waitup backup-api:8080 --timeout 30s || \
(echo "All APIs unavailable" && exit 1)
```

## Related Documentation

- [🏠 Home](Home) - Project overview
- [⚙️ CLI Reference](CLI-Reference) - Complete command reference
- [📝 Examples](Examples) - Usage examples
- [🔍 Troubleshooting](Troubleshooting) - Common issues