# Examples

Advanced real-world usage examples. For basic examples, see the [main README](https://github.com/grok-rs/waitup#readme).

## Database Clusters

### PostgreSQL Primary/Replica

```bash
# Connect to first available database
waitup primary-db:5432 replica-db:5432 --any --timeout 30s

# Ensure both are ready
waitup primary-db:5432 replica-db:5432 --all --timeout 60s -- npm run migrate
```

### MongoDB Replica Set

```bash
# Connect to any replica
waitup mongo1:27017 mongo2:27017 mongo3:27017 --any
```

### Redis Cluster

```bash
# All cluster nodes must be ready
waitup redis-1:7000 redis-2:7001 redis-3:7002 --all
```

## HTTP Health Checks

### Authenticated Endpoints

```bash
# Bearer token
waitup https://api.example.com/health \
  --header "Authorization:Bearer token123" \
  --expect-status 200

# API key with multiple headers
waitup https://api.example.com/status \
  --header "X-API-Key:secret" \
  --header "Accept:application/json" \
  --timeout 2m
```

### External Services

```bash
# Third-party API with retry limits
waitup https://external-api.com/health \
  --expect-status 200 \
  --timeout 60s \
  --retry-limit 10 \
  --interval 5s
```

## Docker Integration

### Docker Compose Dependency

```yaml
version: "3.8"
services:
  app:
    image: myapp:latest
    depends_on:
      db-ready:
        condition: service_completed_successfully
    command: ["npm", "start"]

  db-ready:
    image: ghcr.io/grok-rs/waitup:alpine
    command: ["waitup", "postgres:5432", "redis:6379", "--timeout", "120s"]
    depends_on:
      - postgres
      - redis

  postgres:
    image: postgres:15

  redis:
    image: redis:7-alpine
```

### Dockerfile with waitup

```dockerfile
FROM node:18-alpine

# Copy waitup binary from official image
COPY --from=ghcr.io/grok-rs/waitup:alpine /usr/local/bin/waitup /usr/local/bin/

COPY package*.json ./
RUN npm install
COPY . .

ENTRYPOINT ["waitup", "postgres:5432", "redis:6379", "--timeout", "120s", "--", "npm", "start"]
```

## Kubernetes Integration

### Init Container

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
spec:
  template:
    spec:
      initContainers:
      - name: wait-for-deps
        image: ghcr.io/grok-rs/waitup:alpine
        command:
          - waitup
          - postgres-service:5432
          - redis-service:6379
          - https://external-api.com/health
          - --timeout
          - "300s"
          - --all
      containers:
      - name: app
        image: myapp:latest
```

### Job with Dependencies

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: migration
spec:
  template:
    spec:
      initContainers:
      - name: wait-for-db
        image: ghcr.io/grok-rs/waitup:alpine
        command: ["waitup", "postgres:5432", "--timeout", "300s"]
      containers:
      - name: migrate
        image: myapp:latest
        command: ["npm", "run", "migrate"]
      restartPolicy: Never
```

## CI/CD Integration

### GitHub Actions

```yaml
name: Test
on: [push]

jobs:
  test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_PASSWORD: postgres
        options: >-
          --health-cmd pg_isready
          --health-interval 10s

    steps:
      - uses: actions/checkout@v3

      - name: Install waitup
        run: cargo install waitup

      - name: Wait for services
        run: waitup localhost:5432 --timeout 60s

      - name: Run tests
        run: npm test
```

### GitLab CI

```yaml
test:
  stage: test
  services:
    - postgres:15
    - redis:7
  before_script:
    - cargo install waitup
  script:
    - waitup postgres:5432 redis:6379 --timeout 120s --all
    - npm test
```

## Microservices

### Service Mesh

```bash
# Wait for Istio components
waitup istio-pilot:15010 istio-proxy:15000 --any --timeout 5m

# Multiple microservices
waitup \
  user-service:8001 \
  order-service:8002 \
  payment-service:8003 \
  notification-service:8004 \
  --all --timeout 3m
```

### API Gateway

```bash
# Wait for all backend services
waitup \
  auth-service:8080 \
  user-service:8081 \
  product-service:8082 \
  https://external-payment.com/health \
  --all --timeout 2m \
  -- ./start-gateway.sh
```

### Service Discovery

```bash
# Wait for Consul-registered services
waitup \
  https://consul:8500/v1/health/service/api \
  https://consul:8500/v1/health/service/db \
  --expect-status 200 \
  --timeout 120s
```

## Development Workflows

### Local Setup Script

```bash
#!/bin/bash
# dev-setup.sh

echo "Starting development environment..."

docker-compose up -d postgres redis elasticsearch

waitup \
  localhost:5432 \
  localhost:6379 \
  localhost:9200 \
  --all --timeout 60s --verbose

echo "Services ready! Starting app..."
npm run dev
```

### Testing Environment

```bash
#!/bin/bash
# test-env.sh

docker-compose -f docker-compose.test.yml up -d

waitup localhost:5433 localhost:6380 --timeout 30s

npm test

docker-compose -f docker-compose.test.yml down
```

## Error Handling

### Exponential Backoff

```bash
# Start at 100ms, increase to max 10s
waitup unreliable-service:8080 \
  --interval 100ms \
  --max-interval 10s \
  --timeout 5m \
  --verbose
```

### Failover

```bash
# Try primary, fallback to secondary
waitup primary-api:8080 --timeout 30s || \
waitup secondary-api:8080 --timeout 30s || \
exit 1

# Or wait for any available
waitup primary-api:8080 secondary-api:8080 backup-api:8080 --any
```

### Limited Retries

```bash
# Fail after 10 attempts
waitup flaky-service:8080 \
  --retry-limit 10 \
  --interval 2s \
  --timeout 30s
```

## Monitoring

### Health Check Loop

```bash
#!/bin/bash
# health-monitor.sh

while true; do
  if waitup https://api.example.com/health --timeout 10s --quiet; then
    echo "$(date): Healthy"
  else
    echo "$(date): UNHEALTHY"
    curl -X POST https://hooks.slack.com/webhook \
      -d '{"text":"API down!"}'
  fi
  sleep 30
done
```

### JSON Metrics

```bash
# Generate monitoring data
RESULT=$(waitup api:8080 db:5432 redis:6379 --json --timeout 30s)

# Extract metrics
echo "$RESULT" | jq -r '.targets[] | "\(.target): \(.elapsed_ms)ms (\(.attempts) attempts)"'
```

## Shell Integration

### Startup Script

```bash
#!/bin/bash
# app-startup.sh

set -e

echo "Waiting for dependencies..."

waitup \
  postgres:5432 \
  redis:6379 \
  https://auth-service:8080/health \
  --all --timeout 300s --verbose

echo "Starting application..."
exec "$@"
```

### Systemd Service

```ini
[Unit]
Description=My Application
After=network.target

[Service]
Type=forking
ExecStartPre=/usr/local/bin/waitup postgres:5432 redis:6379 --timeout 60s
ExecStart=/opt/myapp/start.sh
Restart=always

[Install]
WantedBy=multi-user.target
```

### Wrapper Function

```bash
# Add to ~/.bashrc
wait_services() {
  local timeout=${1:-60s}
  waitup \
    localhost:5432 \
    localhost:6379 \
    localhost:8080 \
    --all --timeout "$timeout"
}

# Usage
wait_services 2m
```

## Load Testing

### Parallel Instance Checks

```bash
#!/bin/bash
# Scale services and wait for all instances

docker-compose up -d --scale app=5 --scale worker=3

# Check all app instances
for i in {1..5}; do
  waitup localhost:$((8080 + i)) --timeout 30s &
done

# Check all worker instances
for i in {1..3}; do
  waitup localhost:$((9090 + i)) --timeout 30s &
done

wait
echo "All instances ready!"
k6 run load-test.js
```
