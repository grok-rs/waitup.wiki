# Tutorials

Step-by-step guides for common waitup usage patterns.

## Tutorial 1: Basic Service Checks

### Prerequisites
- waitup installed
- Docker installed

### TCP Connection Check

```bash
# Start test service
docker run -d --name nginx-test -p 8080:80 nginx:alpine

# Check if reachable
waitup localhost:8080

# Custom timeout
waitup localhost:8080 --timeout 5s

# Verbose output
waitup localhost:8080 --verbose

# Cleanup
docker stop nginx-test && docker rm nginx-test
```

### HTTP Health Check

```bash
# Basic HTTP check
waitup http://localhost:8080

# HTTPS with custom status
waitup https://api.github.com --expect-status 200

# With authentication
waitup https://api.example.com/health \
  --header "Authorization:Bearer token123" \
  --expect-status 200

# Multiple headers
waitup https://api.example.com/health \
  --header "Authorization:Bearer token" \
  --header "X-API-Key:secret" \
  --header "Content-Type:application/json"
```

### Timeout and Retry Configuration

```bash
# Longer timeout
waitup slow-service:8080 --timeout 2m

# Custom retry interval
waitup service:8080 --interval 500ms --timeout 10s

# Exponential backoff limits
waitup service:8080 --interval 1s --max-interval 10s --timeout 30s

# Limit retry attempts
waitup unreliable-service:8080 --retry-limit 10 --interval 2s

# Set environment defaults
export WAITUP_TIMEOUT=60s
export WAITUP_INTERVAL=2s
waitup service:8080  # Uses environment defaults
```

## Tutorial 2: Multiple Services

### Prerequisites
- Docker Compose installed

### Setup Multi-Service Environment

Create `docker-compose.yml`:

```yaml
version: "3.8"
services:
  postgres:
    image: postgres:15
    environment:
      POSTGRES_PASSWORD: password
    ports:
      - "5432:5432"

  redis:
    image: redis:alpine
    ports:
      - "6379:6379"

  api:
    image: nginx:alpine
    ports:
      - "8080:80"
```

```bash
docker-compose up -d
```

### Wait for All Services

```bash
# Default: wait for ALL services
waitup localhost:5432 localhost:6379 localhost:8080 --timeout 60s

# Explicit --all flag
waitup localhost:5432 localhost:6379 --all --timeout 30s
```

### Wait for Any Service

```bash
# First available (failover scenario)
waitup primary-db:5432 backup-db:5432 --any --timeout 30s

# Any of multiple APIs
waitup localhost:8080 localhost:8081 localhost:8082 --any
```

### Mixed TCP and HTTP

```bash
waitup \
  localhost:5432 \
  localhost:6379 \
  http://localhost:8080 \
  --timeout 45s
```

### JSON Output for Automation

```bash
# Get structured results
waitup localhost:5432 localhost:6379 localhost:8080 --json

# Parse with jq
RESULT=$(waitup localhost:5432 localhost:6379 --json --quiet)
SUCCESS=$(echo "$RESULT" | jq -r '.success')
ELAPSED=$(echo "$RESULT" | jq -r '.elapsed_ms')

if [ "$SUCCESS" = "true" ]; then
  echo "Connected in ${ELAPSED}ms"
fi
```

### Execute Command After Success

```bash
# Simple command
waitup localhost:5432 localhost:6379 -- echo "Services ready!"

# Start application
waitup localhost:5432 localhost:6379 -- npm start

# Shell command
waitup localhost:5432 -- sh -c "npm run migrate && npm start"
```

### Staged Dependencies

```bash
# Database first, then cache, then app
waitup localhost:5432 --timeout 30s && \
  echo "Database ready" && \
  waitup localhost:6379 --timeout 15s && \
  echo "Cache ready" && \
  waitup http://localhost:8080 --timeout 15s && \
  echo "API ready"
```

Cleanup:
```bash
docker-compose down
```

## Tutorial 3: Docker Integration

### Basic Docker Usage

```bash
# Official image
docker pull ghcr.io/grok-rs/waitup:alpine

# Test connectivity
docker run --rm ghcr.io/grok-rs/waitup:alpine google.com:80 --timeout 5s
```

### Docker Compose Integration

Create `docker-compose.yml`:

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
    environment:
      POSTGRES_PASSWORD: password

  redis:
    image: redis:7-alpine
```

```bash
docker-compose up
```

### Custom Dockerfile

```dockerfile
FROM node:18-alpine

# Copy waitup from official image
COPY --from=ghcr.io/grok-rs/waitup:alpine /usr/local/bin/waitup /usr/local/bin/

COPY package*.json ./
RUN npm install
COPY . .

# Wait for dependencies before starting
ENTRYPOINT ["waitup", "postgres:5432", "redis:6379", "--timeout", "120s", "--", "npm", "start"]
```

### Multi-Stage Build

```dockerfile
FROM rust:1.70-alpine as waitup-builder
RUN apk add --no-cache musl-dev git
WORKDIR /build
RUN git clone https://github.com/grok-rs/waitup.git && \
    cd waitup && \
    cargo build --release

FROM node:18-alpine
COPY --from=waitup-builder /build/waitup/target/release/waitup /usr/local/bin/
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
ENTRYPOINT ["waitup", "postgres:5432", "--", "npm", "start"]
```

### Docker Health Checks

```yaml
version: "3.8"
services:
  api:
    image: my-api:latest
    healthcheck:
      test: ["CMD", "waitup", "localhost:8080", "--timeout", "3s"]
      interval: 10s
      timeout: 5s
      retries: 3
      start_period: 30s
```

### Complex Dependencies

```yaml
version: "3.8"
services:
  postgres:
    image: postgres:15
    environment:
      POSTGRES_PASSWORD: password

  redis:
    image: redis:alpine

  migrate:
    image: myapp:latest
    command: ["waitup", "postgres:5432", "--timeout", "60s", "--", "./migrate.sh"]
    depends_on:
      - postgres

  app:
    image: myapp:latest
    command: ["waitup", "postgres:5432", "redis:6379", "--timeout", "30s", "--", "npm", "start"]
    depends_on:
      - postgres
      - redis
      - migrate
```

## Tutorial 4: Kubernetes Integration

### Prerequisites
- Kubernetes cluster (minikube/kind/cloud)
- kubectl installed

### Basic Init Container

Create `deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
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
        ports:
        - containerPort: 8080
```

```bash
kubectl apply -f deployment.yaml
kubectl get pods -w
kubectl logs <pod-name> -c wait-for-deps
```

### ConfigMap Configuration

Create `config.yaml`:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: waitup-config
data:
  WAITUP_TIMEOUT: "300s"
  WAITUP_INTERVAL: "5s"

---
apiVersion: v1
kind: Pod
metadata:
  name: app-with-config
spec:
  initContainers:
  - name: wait-for-services
    image: ghcr.io/grok-rs/waitup:alpine
    envFrom:
    - configMapRef:
        name: waitup-config
    command: ["waitup", "postgres:5432", "redis:6379", "--verbose"]
  containers:
  - name: app
    image: myapp:latest
```

### Job Pattern for Migrations

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: database-migration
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
        command: ["./run-migrations.sh"]
      restartPolicy: Never
  backoffLimit: 3
```

### Multiple Init Containers (Staged)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: staged-app
spec:
  initContainers:
  - name: wait-db
    image: ghcr.io/grok-rs/waitup:alpine
    command: ["waitup", "postgres:5432", "--timeout", "60s"]

  - name: wait-cache
    image: ghcr.io/grok-rs/waitup:alpine
    command: ["waitup", "redis:6379", "--timeout", "30s"]

  - name: wait-api
    image: ghcr.io/grok-rs/waitup:alpine
    command: ["waitup", "http://api-service/health", "--timeout", "45s"]

  containers:
  - name: app
    image: myapp:latest
```

### Debugging

```bash
# Check init container status
kubectl describe pod <pod-name>

# View logs
kubectl logs <pod-name> -c wait-for-deps

# Check events
kubectl get events --sort-by=.metadata.creationTimestamp

# Debug connectivity
kubectl run debug --image=alpine --rm -it -- sh
```

## Practice Projects

Try these to solidify your knowledge:

1. **Multi-service stack**: Docker Compose with 5+ services using waitup
2. **CI/CD integration**: Add waitup to GitHub Actions or GitLab CI
3. **Kubernetes deployment**: Deploy real app with dependency waiting
4. **Monitoring dashboard**: Use JSON output to create status dashboard
5. **Custom wrapper**: Write shell functions around waitup for your workflow
