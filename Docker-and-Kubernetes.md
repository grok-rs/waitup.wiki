# Docker and Kubernetes Integration

Complete guide for using waitup with Docker containers and Kubernetes clusters.

## Docker Integration

### Basic Docker Usage

#### Single Container Dependency

```bash
# Wait for a service before starting
docker run --rm --network myapp_default myapp:latest \
  sh -c "waitup postgres:5432 --timeout 60s && npm start"
```

#### Multi-Container Dependencies

```bash
# Wait for multiple services
docker run --rm --network myapp_default myapp:latest \
  waitup postgres:5432 redis:6379 elasticsearch:9200 --all --timeout 120s
```

### Docker Compose Patterns

#### Pattern 1: Basic Service Dependency

```yaml
version: "3.8"
services:
  app:
    image: myapp:latest
    command: ["waitup", "postgres:5432", "--timeout", "60s", "--", "npm", "start"]
    depends_on:
      - postgres

  postgres:
    image: postgres:15
    environment:
      POSTGRES_PASSWORD: password
```

#### Pattern 2: Multi-Stage Dependencies

```yaml
version: "3.8"
services:
  # Database
  postgres:
    image: postgres:15
    environment:
      POSTGRES_PASSWORD: password
    healthcheck:
      test: ["CMD-SHELL", "pg_isready"]
      interval: 5s

  # Run migrations after DB is ready
  migrate:
    image: myapp:latest
    command: |
      sh -c "
        waitup postgres:5432 --timeout 60s &&
        npm run migrate
      "
    depends_on:
      postgres:
        condition: service_healthy

  # Start app after migrations complete
  app:
    image: myapp:latest
    command: |
      sh -c "
        waitup postgres:5432 --timeout 30s &&
        npm start
      "
    depends_on:
      migrate:
        condition: service_completed_successfully
```

#### Pattern 3: Health Check Integration

```yaml
services:
  app:
    image: myapp:latest
    healthcheck:
      test: ["CMD", "waitup", "localhost:8080/health", "--timeout", "5s"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 60s
    ports:
      - "8080:8080"
```

#### Pattern 4: Sidecar Pattern

```yaml
services:
  app:
    image: myapp:latest
    depends_on:
      - wait-for-deps
    
  wait-for-deps:
    image: waitup:alpine
    command: |
      sh -c "
        waitup postgres:5432 redis:6379 --all --timeout 120s &&
        echo 'All dependencies ready'
      "
    depends_on:
      - postgres
      - redis
```

### Docker Build Integration

#### Multi-Stage Build with waitup

```dockerfile
# Build waitup
FROM rust:1.70 as waitup-builder
WORKDIR /app
RUN git clone https://github.com/grok-rs/waitup.git .
RUN cargo build --release --target x86_64-unknown-linux-musl

# Application image
FROM node:18-alpine
RUN apk add --no-cache ca-certificates

# Copy waitup binary
COPY --from=waitup-builder /app/target/x86_64-unknown-linux-musl/release/waitup /usr/local/bin/

WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .

# Use waitup in entrypoint
ENTRYPOINT ["waitup", "postgres:5432", "redis:6379", "--timeout", "120s", "--", "npm", "start"]
```

#### Using Official waitup Image

```dockerfile
FROM waitup:alpine as waitup

FROM node:18-alpine
COPY --from=waitup /usr/local/bin/waitup /usr/local/bin/

WORKDIR /app
COPY . .
RUN npm install

ENTRYPOINT ["waitup", "db:5432", "--", "npm", "start"]
```

### Docker Networking Considerations

#### Same Network Communication

```bash
# Services on same Docker network can use service names
waitup postgres:5432 redis:6379 --all

# Or use container names
waitup myapp_postgres_1:5432 myapp_redis_1:6379 --all
```

#### External Service Dependencies

```bash
# Connect to services outside Docker
waitup external-db.company.com:5432 --timeout 60s

# Mix internal and external
waitup postgres:5432 external-api.com:443 --all
```

## Kubernetes Integration

### Init Container Pattern

#### Basic Init Container

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: myapp
spec:
  initContainers:
  - name: wait-for-deps
    image: waitup:alpine
    command: ["waitup"]
    args: 
      - "postgres:5432"
      - "redis:6379"
      - "--timeout"
      - "300s"
      - "--all"
  containers:
  - name: app
    image: myapp:latest
    ports:
    - containerPort: 8080
```

#### Init Container with Multiple Dependencies

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web-app
spec:
  initContainers:
  # Wait for internal services
  - name: wait-internal
    image: waitup:alpine
    command: ["waitup"]
    args: ["postgres:5432", "redis:6379", "--all", "--timeout", "180s"]
    
  # Wait for external services
  - name: wait-external
    image: waitup:alpine
    command: ["waitup"]
    args: 
      - "https://external-api.example.com/health"
      - "--expect-status"
      - "200"
      - "--timeout"
      - "120s"
  
  containers:
  - name: app
    image: myapp:latest
```

### Deployment Integration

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
        command: ["waitup"]
        args:
          - "postgres-service:5432"
          - "redis-service:6379"
          - "https://auth-service:8080/health"
          - "--all"
          - "--timeout"
          - "300s"
        env:
        - name: WAITUP_INTERVAL
          value: "5s"
          
      containers:
      - name: myapp
        image: myapp:latest
        ports:
        - containerPort: 8080
        livenessProbe:
          exec:
            command:
            - waitup
            - localhost:8080/health
            - --timeout
            - "5s"
          initialDelaySeconds: 30
          periodSeconds: 30
```

### Job and CronJob Integration

#### Database Migration Job

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: db-migration
spec:
  template:
    spec:
      initContainers:
      - name: wait-for-db
        image: waitup:alpine
        command: ["waitup", "postgres:5432", "--timeout", "300s"]
        
      containers:
      - name: migrate
        image: myapp:latest
        command: ["npm", "run", "migrate"]
        env:
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: db-secret
              key: url
      restartPolicy: Never
  backoffLimit: 3
```

#### Periodic Health Check CronJob

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: service-health-check
spec:
  schedule: "*/5 * * * *"  # Every 5 minutes
  jobTemplate:
    spec:
      template:
        spec:
          containers:
          - name: health-check
            image: waitup:alpine
            command:
            - sh
            - -c
            - |
              if waitup api-service:8080 db-service:5432 --all --timeout 30s --json | jq -r '.success' | grep -q true; then
                echo "All services healthy"
              else
                echo "Some services unhealthy - sending alert"
                # Send alert logic here
              fi
          restartPolicy: OnFailure
```

### Service Discovery Integration

#### With Consul

```yaml
apiVersion: v1
kind: Pod
spec:
  initContainers:
  - name: wait-consul-services
    image: waitup:alpine
    command:
    - sh
    - -c
    - |
      # Wait for Consul
      waitup consul:8500 --timeout 60s
      
      # Wait for services registered in Consul
      waitup https://consul:8500/v1/health/service/api-service --expect-status 200
      waitup https://consul:8500/v1/health/service/db-service --expect-status 200
```

#### With Istio Service Mesh

```yaml
apiVersion: v1
kind: Pod
metadata:
  annotations:
    sidecar.istio.io/inject: "true"
spec:
  initContainers:
  - name: wait-istio-proxy
    image: waitup:alpine
    command: ["waitup", "localhost:15000", "--timeout", "60s"]  # Envoy admin port
    
  - name: wait-services
    image: waitup:alpine
    command: ["waitup"]
    args:
      - "api-service.default.svc.cluster.local:8080"
      - "db-service.default.svc.cluster.local:5432" 
      - "--all"
      - "--timeout"
      - "180s"
```

### ConfigMap and Secret Integration

#### Using ConfigMap for Configuration

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: waitup-config
data:
  WAITUP_TIMEOUT: "300s"
  WAITUP_INTERVAL: "5s"
  WAITUP_CONNECTION_TIMEOUT: "30s"

---
apiVersion: v1
kind: Pod
spec:
  initContainers:
  - name: wait-deps
    image: waitup:alpine
    envFrom:
    - configMapRef:
        name: waitup-config
    command: ["waitup", "postgres:5432", "redis:6379", "--all"]
```

#### Using Secrets for Authenticated Health Checks

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: api-credentials
data:
  token: <base64-encoded-token>

---
apiVersion: v1
kind: Pod
spec:
  initContainers:
  - name: wait-authenticated-api
    image: waitup:alpine
    env:
    - name: API_TOKEN
      valueFrom:
        secretKeyRef:
          name: api-credentials
          key: token
    command:
    - sh
    - -c
    - waitup "https://api.example.com/health" --header "Authorization:Bearer $API_TOKEN" --expect-status 200
```

### Namespace and Cross-Cluster Dependencies

#### Cross-Namespace Services

```bash
# Full service DNS name
waitup api-service.production.svc.cluster.local:8080

# External service
waitup external-db.company.com:5432
```

#### Cross-Cluster Dependencies

```yaml
apiVersion: v1
kind: Pod
spec:
  initContainers:
  - name: wait-cross-cluster
    image: waitup:alpine
    command: ["waitup"]
    args:
      - "api.us-east-cluster.company.com:443"
      - "db.eu-west-cluster.company.com:5432"
      - "--all"
      - "--timeout"
      - "300s"
```

### Helm Chart Integration

#### Helm Template with waitup

```yaml
# templates/deployment.yaml
apiVersion: apps/v1
kind: Deployment
spec:
  template:
    spec:
      initContainers:
      - name: wait-dependencies
        image: {{ .Values.waitup.image }}
        command: ["waitup"]
        args:
        {{- range .Values.dependencies }}
          - "{{ .target }}"
        {{- end }}
          - "--all"
          - "--timeout"
          - "{{ .Values.waitup.timeout }}"
```

```yaml
# values.yaml
waitup:
  image: "waitup:alpine"
  timeout: "300s"

dependencies:
  - target: "postgres:5432"
  - target: "redis:6379" 
  - target: "https://auth-service:8080/health"
```

### Monitoring and Observability

#### Prometheus Metrics Integration

```yaml
apiVersion: v1
kind: Pod
spec:
  containers:
  - name: app
    image: myapp:latest
    
  - name: health-exporter
    image: waitup:alpine
    command:
    - sh
    - -c
    - |
      while true; do
        RESULT=$(waitup api:8080 db:5432 --json --timeout 30s)
        echo "$RESULT" | jq -r '.targets[] | "waitup_check{target=\"\(.target)\",success=\"\(.success)\"} \(.elapsed_ms)"' > /tmp/metrics
        curl -X POST http://pushgateway:9091/metrics/job/waitup -d @/tmp/metrics
        sleep 60
      done
```

#### Health Check Endpoint

```yaml
apiVersion: v1
kind: Pod
spec:
  containers:
  - name: app
    image: myapp:latest
    livenessProbe:
      exec:
        command:
        - waitup
        - localhost:8080/health
        - --timeout
        - "5s"
      initialDelaySeconds: 30
      periodSeconds: 10
      
    readinessProbe:
      exec:
        command:
        - waitup
        - postgres:5432
        - redis:6379
        - --all
        - --timeout
        - "10s"
      initialDelaySeconds: 5
      periodSeconds: 5
```

## Best Practices

### 1. Appropriate Timeouts

```yaml
# Development cluster (fast feedback)
args: ["--timeout", "60s", "--interval", "2s"]

# Production cluster (resilient)
args: ["--timeout", "300s", "--interval", "5s"]
```

### 2. Resource Limits

```yaml
initContainers:
- name: waitup
  image: waitup:alpine
  resources:
    requests:
      memory: "10Mi"
      cpu: "10m"
    limits:
      memory: "50Mi"
      cpu: "100m"
```

### 3. Error Handling

```yaml
initContainers:
- name: wait-deps
  image: waitup:alpine
  command:
  - sh
  - -c
  - |
    if waitup postgres:5432 --timeout 300s; then
      echo "Database ready"
    else
      echo "Database failed to start - check logs"
      kubectl logs -l app=postgres
      exit 1
    fi
```

### 4. Service Dependencies Ordering

```yaml
# Good: Specific dependency order
initContainers:
- name: wait-database
  command: ["waitup", "postgres:5432", "--timeout", "180s"]
  
- name: wait-cache  
  command: ["waitup", "redis:6379", "--timeout", "60s"]
  
- name: wait-api-deps
  command: ["waitup", "https://auth-api:8080/health", "--timeout", "120s"]
```

## Related Documentation

- [🏠 Home](Home) - Project overview
- [📝 Examples](Examples) - Usage examples
- [🔧 Configuration](Configuration) - Environment variables
- [🔍 Troubleshooting](Troubleshooting) - Container-specific issues