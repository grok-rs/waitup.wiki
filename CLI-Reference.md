# CLI Reference

Complete command-line interface documentation for waitup.

## Basic Syntax

```bash
waitup [OPTIONS] <TARGET>... [-- <COMMAND>...]
```

## Arguments

### Targets

Specify one or more targets to check. Targets can be:

- **TCP**: `hostname:port` or `ip:port`
- **HTTP/HTTPS**: Full URLs with optional status code expectations

**Examples:**
```bash
waitup localhost:8080                           # TCP target
waitup db:5432 redis:6379                      # Multiple TCP targets
waitup https://api.example.com/health           # HTTP target
waitup postgres:5432 https://api/ready          # Mixed targets
```

### Command Execution

Use `--` to separate waitup options from a command to execute after successful connection:

```bash
waitup db:5432 -- npm start                    # Execute npm start after db is ready
waitup api:8080 redis:6379 --all -- ./app      # Execute ./app after all services ready
```

## Options

### Timing and Retry Options

| Option | Short | Description | Default | Example |
|--------|-------|-------------|---------|-------|
| `--timeout <DURATION>` | `-t` | Total timeout for all checks | `30s` | `--timeout 2m` |
| `--interval <DURATION>` | `-i` | Initial retry interval | `1s` | `--interval 2s` |
| `--max-interval <DURATION>` | | Maximum retry interval for backoff | `30s` | `--max-interval 10s` |
| `--connection-timeout <DURATION>` | | Per-attempt connection timeout | `10s` | `--connection-timeout 5s` |
| `--retry-limit <COUNT>` | | Maximum number of retry attempts | unlimited | `--retry-limit 5` |

### Strategy Options

| Option | Short | Description | Default |
|--------|-------|-------------|--------|
| `--all` | | Wait for ALL targets to be ready | `true` |
| `--any` | | Wait for ANY target to be ready | `false` |

### HTTP Options

| Option | Description | Example |
|--------|-------------|--------|
| `--expect-status <CODE>` | Expected HTTP status code | `--expect-status 204` |
| `--header <NAME:VALUE>` | Add custom HTTP header | `--header "Authorization:Bearer token"` |

### Output Options

| Option | Short | Description |
|--------|-------|------------|
| `--verbose` | `-v` | Show detailed progress information |
| `--quiet` | `-q` | Suppress all output except errors |
| `--json` | | Output results in JSON format |

### Utility Options

| Option | Description |
|--------|------------|
| `--generate-completion <SHELL>` | Generate shell completion script |
| `--help` | Show help information |
| `--version` | Show version information |

## Time Format

waitup supports human-readable duration formats:

| Format | Description | Example |
|--------|-------------|--------|
| `30s` | 30 seconds | `--timeout 30s` |
| `2m` | 2 minutes | `--timeout 2m` |
| `1h30m` | 1 hour 30 minutes | `--timeout 1h30m` |
| `500ms` | 500 milliseconds | `--interval 500ms` |
| `1h` | 1 hour | `--timeout 1h` |

## Exit Codes

waitup uses standard exit codes for scripting:

| Code | Meaning | Description |
|------|---------|------------|
| `0` | Success | All targets are reachable |
| `1` | Timeout | Failed to connect within timeout |
| `2` | Invalid Arguments | Configuration or argument error |
| `3` | Command Failed | Executed command returned non-zero |

## Environment Variables

Set defaults using environment variables:

| Variable | Option Equivalent | Example |
|----------|-------------------|--------|
| `WAITUP_TIMEOUT` | `--timeout` | `export WAITUP_TIMEOUT=60s` |
| `WAITUP_INTERVAL` | `--interval` | `export WAITUP_INTERVAL=2s` |

## Usage Examples

### Basic TCP Connection

```bash
# Wait for a service to be ready
waitup localhost:8080

# With custom timeout and interval
waitup db:5432 --timeout 2m --interval 5s

# Multiple targets (wait for all by default)
waitup db:5432 redis:6379 api:8080
```

### HTTP Health Checks

```bash
# Basic HTTP health check
waitup https://api.example.com/health

# Custom status code expectation
waitup http://localhost:8080/ready --expect-status 204

# With authentication headers
waitup https://api.example.com/private \
  --header "Authorization:Bearer token123" \
  --header "X-API-Key:secret"

# Multiple headers
waitup https://api.example.com/health \
  --header "Accept:application/json" \
  --header "User-Agent:waitup/1.0"
```

### Strategy Options

```bash
# Wait for ALL services (default behavior)
waitup db:5432 redis:6379 api:8080 --all

# Wait for ANY service to be ready (failover scenario)
waitup primary-db:5432 backup-db:5432 --any

# Mixed with HTTP endpoints
waitup postgres:5432 https://api/health --all --timeout 5m
```

### Command Execution

```bash
# Execute command after successful connection
waitup db:5432 -- npm start

# Multiple services before command
waitup db:5432 redis:6379 --all -- ./start-app.sh

# Complex command with arguments
waitup api:8080 -- bash -c "echo 'Service ready' && npm test"
```

### Output Formats

```bash
# Verbose mode with progress information
waitup db:5432 --verbose

# Quiet mode (no output except errors)
waitup db:5432 --quiet

# JSON output for CI/CD integration
waitup db:5432 redis:6379 --json

# Example JSON output:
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

### Advanced Retry Configuration

```bash
# Custom exponential backoff
waitup slow-service:8080 \
  --interval 1s \
  --max-interval 30s \
  --timeout 10m

# Limit retry attempts
waitup flaky-service:8080 --retry-limit 5

# Per-connection timeout
waitup slow-service:8080 --connection-timeout 30s
```

### DNS Resolution

```bash
# Works with hostnames (DNS resolution)
waitup postgres-db:5432
waitup api.example.com:443

# IPv6 support
waitup [::1]:8080
waitup [2001:db8::1]:5432
```

## Shell Completions

Generate completion scripts for your shell:

```bash
# Bash
waitup --generate-completion bash > ~/.local/share/bash-completion/completions/waitup

# Zsh  
waitup --generate-completion zsh > ~/.local/share/zsh/site-functions/_waitup

# Fish
waitup --generate-completion fish > ~/.config/fish/completions/waitup.fish

# PowerShell
waitup --generate-completion powershell > waitup.ps1
```

## Common Patterns

### Docker Compose Entry Point

```bash
# As an entrypoint
entrypoint: ["waitup", "postgres:5432", "--", "npm", "start"]

# In a script
#!/bin/bash
waitup postgres:5432 redis:6379 --timeout 120s
exec "$@"
```

### CI/CD Pipeline

```bash
# Wait for test services before running tests
waitup localhost:5432 localhost:6379 --timeout 30s -- npm test

# With JSON output for parsing
RESULT=$(waitup api:8080 --json --timeout 10s)
if echo "$RESULT" | jq -r '.success' | grep -q true; then
  npm test
fi
```

### Kubernetes Init Container

```bash
# As an init container command
command: ["waitup"]
args: ["postgres:5432", "redis:6379", "--timeout", "300s"]
```

### Health Check Scripts

```bash
#!/bin/bash
# health-check.sh
waitup localhost:8080/health --expect-status 200 --timeout 5s
exit $?
```

## Debugging and Troubleshooting

### Verbose Output

Use `--verbose` to see detailed connection attempts:

```bash
waitup db:5432 --verbose
# Output:
# [2024-01-15T10:30:00Z] Attempting connection to db:5432 (attempt 1/∞)
# [2024-01-15T10:30:01Z] Connection failed: Connection refused
# [2024-01-15T10:30:02Z] Retrying in 1s...
# [2024-01-15T10:30:03Z] Attempting connection to db:5432 (attempt 2/∞)
# [2024-01-15T10:30:03Z] ✓ Successfully connected to db:5432
```

### Error Messages

Common error patterns and meanings:

```bash
# Connection refused - service not started
waitup app:8080
# Error: Connection refused (target: app:8080)

# DNS resolution failure
waitup nonexistent.host:80
# Error: DNS resolution failed for 'nonexistent.host'

# HTTP status mismatch
waitup http://api/health --expect-status 200
# Error: HTTP status 503 (expected 200) for http://api/health

# Timeout
waitup slow.service:8080 --timeout 5s
# Error: Timeout after 5s waiting for slow.service:8080
```

## Related Documentation

- [📝 Examples](Examples) - Real-world usage patterns
- [🔧 Configuration](Configuration) - Environment variables and settings
- [🐳 Docker Integration](Docker-and-Kubernetes) - Container usage
- [🔍 Troubleshooting](Troubleshooting) - Common issues and solutions