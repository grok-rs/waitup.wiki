# Examples

Real-world usage examples and recipes for waitup in different scenarios.

## Quick Start

### Basic Usage

```bash
# Wait for a single service
waitup localhost:8080

# Wait for multiple services  
waitup db:5432 redis:6379 api:8080

# Execute command after services are ready
waitup postgres:5432 -- npm start
```

### With Timeouts

```bash
# Custom timeout and retry interval
waitup slow-service:8080 --timeout 5m --interval 10s

# Quick check with short timeout
waitup api:8080 --timeout 10s
```

## Database Scenarios

### PostgreSQL

```bash
# Wait for PostgreSQL before running migrations
waitup postgres:5432 --timeout 60s -- npm run migrate

# Multiple database instances
waitup primary-db:5432 replica-db:5432 --any --timeout 30s
```

### MySQL

```bash
# Wait for MySQL with longer timeout (slow startup)
waitup mysql:3306 --timeout 120s --interval 5s

# MySQL with custom port
waitup mysql-server:3307 --timeout 60s
```

### MongoDB

```bash
# Wait for MongoDB replica set
waitup mongo1:27017 mongo2:27017 mongo3:27017 --any

# Single MongoDB instance
waitup mongodb:27017 --timeout 90s
```

### Redis

```bash
# Wait for Redis cache
waitup redis:6379 --timeout 30s

# Redis Cluster
waitup redis-1:7000 redis-2:7001 redis-3:7002 --all
```

## HTTP Health Checks

### Basic Health Endpoints

```bash
# Simple health check
waitup https://api.example.com/health

# Health check with specific status
waitup http://localhost:8080/ready --expect-status 204
```

### Authenticated Endpoints

```bash
# Bearer token authentication
waitup https://api.example.com/health \\
  --header \"Authorization:Bearer eyJhbGciOiJIUzI1NiIs...\"

# API key authentication  
waitup https://api.example.com/status \\
  --header \"X-API-Key:your-secret-key\" \\
  --header \"Accept:application/json\"

# Basic authentication (base64 encoded)
waitup https://api.example.com/health \\
  --header \"Authorization:Basic dXNlcjpwYXNzd29yZA==\"
```

### Custom Headers

```bash
# Multiple custom headers
waitup https://api.example.com/health \\
  --header \"Content-Type:application/json\" \\
  --header \"User-Agent:MyApp/1.0\" \\
  --header \"X-Request-ID:$(uuidgen)\"

# Health check with retry configuration
waitup https://flaky-api.com/health \\
  --expect-status 200 \\
  --timeout 2m \\
  --interval 5s \\
  --max-interval 30s
```

## Docker Integration

### Docker Compose

**docker-compose.yml:**
```yaml
version: \"3.8\"
services:
  app:
    image: myapp:latest
    depends_on:
      db-ready:
        condition: service_completed_successfully
    command: [\"npm\", \"start\"]

  db-ready:
    image: waitup:alpine
    command: [\"waitup\", \"postgres:5432\", \"--timeout\", \"60s\"]
    depends_on:
      - postgres

  postgres:
    image: postgres:15
    environment:
      POSTGRES_PASSWORD: password
```

### Dockerfile Integration

```dockerfile
FROM node:18-alpine

# Install waitup
COPY --from=waitup:alpine /usr/local/bin/waitup /usr/local/bin/waitup

COPY package*.json ./
RUN npm install

COPY . .

# Wait for dependencies before starting
ENTRYPOINT [\"waitup\", \"postgres:5432\", \"redis:6379\", \"--timeout\", \"120s\", \"--\", \"npm\", \"start\"]
```

### Multi-stage Build

```dockerfile
# Build stage
FROM rust:1.70 as waitup-builder
WORKDIR /app
RUN git clone https://github.com/grok-rs/waitup.git .
RUN cargo build --release

# Application stage  
FROM node:18-alpine
COPY --from=waitup-builder /app/target/release/waitup /usr/local/bin/waitup

WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .

ENTRYPOINT [\"waitup\", \"db:5432\", \"--\", \"npm\", \"start\"]
```

## Kubernetes Integration

### Init Container

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: myapp
spec:
  initContainers:
    - name: wait-for-deps
      image: waitup:alpine
      command: [\"waitup\"]
      args: 
        - \"postgres:5432\"
        - \"redis:6379\" 
        - \"https://external-api.com/health\"
        - \"--timeout\"
        - \"300s\"
        - \"--all\"
  containers:
    - name: app
      image: myapp:latest
```

### Deployment with Init Container

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      initContainers:
        - name: waitup-deps
          image: waitup:alpine
          command: [\"waitup\"]
          args:
            - \"postgres-service:5432\"
            - \"redis-service:6379\"
            - \"--timeout\"
            - \"180s\"
      containers:
        - name: myapp
          image: myapp:latest
          ports:
            - containerPort: 8080
```

### Job with Dependency Waiting

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: migration-job
spec:
  template:
    spec:
      initContainers:
        - name: wait-for-db
          image: waitup:alpine
          command: [\"waitup\", \"postgres:5432\", \"--timeout\", \"300s\"]
      containers:
        - name: migrate
          image: myapp:latest
          command: [\"npm\", \"run\", \"migrate\"]
      restartPolicy: Never
```

## CI/CD Pipeline Examples

### GitHub Actions

```yaml
name: Test
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:13
        env:
          POSTGRES_PASSWORD: postgres
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

    steps:
      - uses: actions/checkout@v3
      
      - name: Install waitup
        run: |
          git clone https://github.com/grok-rs/waitup.git
          cd waitup
          cargo install --path .
          
      - name: Wait for services
        run: |
          waitup localhost:5432 --timeout 60s --verbose
          
      - name: Run tests
        run: npm test
```

### GitLab CI

```yaml
stages:
  - test

test:
  stage: test
  image: rust:1.70
  services:
    - postgres:13
    - redis:6
  variables:
    POSTGRES_PASSWORD: \"postgres\"
  before_script:
    - git clone https://github.com/grok-rs/waitup.git /tmp/waitup
    - cd /tmp/waitup && cargo install --path .
  script:
    - waitup postgres:5432 redis:6379 --timeout 120s --all
    - npm test
```

### Jenkins Pipeline

```groovy
pipeline {
    agent any
    
    stages {
        stage('Setup') {
            steps {
                sh '''
                    git clone https://github.com/grok-rs/waitup.git
                    cd waitup
                    cargo install --path .
                '''
            }
        }
        
        stage('Wait for Services') {
            steps {
                sh '''
                    docker-compose up -d postgres redis
                    waitup localhost:5432 localhost:6379 --timeout 120s --all --verbose
                '''
            }
        }
        
        stage('Test') {
            steps {
                sh 'npm test'
            }
        }
    }
}
```

## Microservices Architecture

### Service Mesh Readiness

```bash
# Wait for service mesh components
waitup istio-pilot:15010 istio-proxy:15000 --any --timeout 5m

# Wait for multiple microservices
waitup \\
  user-service:8001 \\
  order-service:8002 \\
  payment-service:8003 \\
  notification-service:8004 \\
  --all --timeout 3m
```

### API Gateway Dependencies

```bash
# Wait for backend services before starting gateway
waitup \\
  auth-service:8080 \\
  user-service:8081 \\
  product-service:8082 \\
  https://external-payment-api.com/health \\
  --all --timeout 2m \\
  -- ./start-gateway.sh
```

### Service Discovery

```bash
# Wait for service discovery components
waitup consul:8500 vault:8200 --all --timeout 60s

# Wait for services registered in Consul
waitup \\
  https://consul:8500/v1/health/service/api-service \\
  https://consul:8500/v1/health/service/db-service \\
  --expect-status 200 \\
  --timeout 120s
```

## Development Workflows

### Local Development Setup

```bash
#!/bin/bash
# dev-setup.sh

echo \"Starting development environment...\"

# Start infrastructure services
docker-compose up -d postgres redis elasticsearch

# Wait for all services to be ready
waitup \\
  localhost:5432 \\
  localhost:6379 \\
  localhost:9200 \\
  --all --timeout 60s --verbose

echo \"All services ready! Starting application...\"

# Start the application
npm run dev
```

### Testing Environment

```bash
#!/bin/bash
# test-env.sh

# Start test services
docker-compose -f docker-compose.test.yml up -d

# Wait for test database and cache
waitup \\
  localhost:5433 \\
  localhost:6380 \\
  --timeout 30s \\
  --interval 1s

# Run tests
npm test

# Cleanup
docker-compose -f docker-compose.test.yml down
```

### Load Testing Preparation

```bash
#!/bin/bash
# load-test-prep.sh

# Scale up services for load testing
docker-compose up -d --scale app=5 --scale worker=3

# Wait for all instances to be ready
for i in {1..5}; do
  waitup localhost:$((8080 + i)) --timeout 30s &
done

# Wait for workers
for i in {1..3}; do  
  waitup localhost:$((9090 + i)) --timeout 30s &
done

wait  # Wait for all background processes

echo \"All instances ready for load testing!\"
k6 run load-test.js
```

## Error Handling and Retry Patterns

### Exponential Backoff

```bash
# Start with short intervals, increase up to max
waitup unreliable-service:8080 \\
  --interval 100ms \\
  --max-interval 10s \\
  --timeout 5m \\
  --verbose
```

### Limited Retries

```bash
# Fail fast after specific number of attempts
waitup flaky-api:8080 \\
  --retry-limit 10 \\
  --interval 2s \\
  --timeout 30s
```

### Failover Scenarios

```bash
# Try primary first, fallback to secondary
waitup primary-api:8080 --timeout 30s || \\
waitup secondary-api:8080 --timeout 30s || \\
(echo \"Both APIs unavailable\" && exit 1)

# Or wait for any to be available
waitup primary-api:8080 secondary-api:8080 --any --timeout 60s
```

## Monitoring and Observability

### Health Check Monitoring

```bash
#!/bin/bash
# health-monitor.sh

while true; do
  if waitup https://api.example.com/health --timeout 10s --quiet; then
    echo \"$(date): API healthy\"
  else
    echo \"$(date): API unhealthy - alerting!\"
    # Send alert (webhook, email, etc.)
    curl -X POST https://hooks.slack.com/... -d '{\"text\":\"API down!\"}'
  fi
  sleep 30
done
```

### JSON Output for Monitoring

```bash
# Generate monitoring data
RESULT=$(waitup \\
  api:8080 \\
  db:5432 \\
  redis:6379 \\
  --json --timeout 30s)

# Parse and send metrics
echo \"$RESULT\" | jq -r '.targets[] | \"\\(.target) \\(.success) \\(.elapsed_ms)\"' | \\
while read target success elapsed; do
  echo \"waitup_check{target=\\\"$target\\\",success=\\\"$success\\\"} $elapsed\"
done | curl -X POST http://pushgateway:9091/metrics/job/waitup -d @-
```

## Shell Script Integration

### Startup Script

```bash
#!/bin/bash
# app-startup.sh

set -e  # Exit on any error

echo \"Waiting for dependencies...\"

# Wait for required services
waitup \\
  postgres:5432 \\
  redis:6379 \\
  https://auth-service:8080/health \\
  --all --timeout 300s --verbose

echo \"Dependencies ready, starting application...\"

# Start the application
exec \"$@\"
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
RestartSec=10

[Install]
WantedBy=multi-user.target
```

## Performance Testing

### Connection Speed Testing

```bash
# Test how quickly services become available
time waitup fast-service:8080 --timeout 10s

# Compare startup times
time waitup postgres:5432 --timeout 60s
time waitup mysql:3306 --timeout 60s
```

### Parallel Checks

```bash
# Check multiple independent services in parallel
waitup service1:8080 --timeout 30s &
waitup service2:8081 --timeout 30s &
waitup service3:8082 --timeout 30s &

wait  # Wait for all background processes
echo \"All services checked!\"
```

## Related Documentation

- [🏠 Home](Home) - Project overview
- [⚙️ CLI Reference](CLI-Reference) - Complete command options
- [📚 API Reference](API-Reference) - Library usage
- [🐳 Docker & Kubernetes](Docker-and-Kubernetes) - Container integration