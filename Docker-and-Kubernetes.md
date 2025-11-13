# Docker and Kubernetes Integration

Advanced Docker and Kubernetes integration patterns. For basic Docker usage, see [Tutorials](Tutorials) and [Examples](Examples).

## Docker Compose Advanced Patterns

### Multi-Stage Dependencies

```yaml
version: "3.8"
services:
  postgres:
    image: postgres:15
    environment:
      POSTGRES_PASSWORD: password
    healthcheck:
      test: ["CMD-SHELL", "pg_isready"]
      interval: 5s

  migrate:
    image: myapp:latest
    command: ["waitup", "postgres:5432", "--timeout", "60s", "--", "npm", "run", "migrate"]
    depends_on:
      postgres:
        condition: service_healthy

  app:
    image: myapp:latest
    command: ["waitup", "postgres:5432", "--timeout", "30s", "--", "npm", "start"]
    depends_on:
      migrate:
        condition: service_completed_successfully
```

### Health Check Integration

```yaml
services:
  api:
    image: myapp:latest
    healthcheck:
      test: ["CMD", "waitup", "localhost:8080/health", "--timeout", "5s"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 60s
```

### Dependency Waiting Service

```yaml
services:
  app:
    image: myapp:latest
    depends_on:
      wait-for-deps:
        condition: service_completed_successfully
    command: ["npm", "start"]

  wait-for-deps:
    image: ghcr.io/grok-rs/waitup:alpine
    command: ["waitup", "postgres:5432", "redis:6379", "elasticsearch:9200", "--all", "--timeout", "120s"]
    depends_on:
      - postgres
      - redis
      - elasticsearch
```

## Docker Networking

### Service Discovery

```bash
# Same Docker network - use service names
waitup postgres:5432 redis:6379 --all

# Container names
waitup myapp_postgres_1:5432 myapp_redis_1:6379 --all

# External services
waitup external-db.company.com:5432 --timeout 60s

# Mixed internal and external
waitup postgres:5432 external-api.com:443 --all
```

## Kubernetes Init Containers

### Basic Init Container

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
          - --timeout
          - "300s"
          - --all
      containers:
      - name: app
        image: myapp:latest
        ports:
        - containerPort: 8080
```

### Staged Init Containers

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web-app
spec:
  initContainers:
  # Stage 1: Wait for database
  - name: wait-db
    image: ghcr.io/grok-rs/waitup:alpine
    command: ["waitup", "postgres:5432", "--timeout", "180s"]

  # Stage 2: Wait for cache
  - name: wait-cache
    image: ghcr.io/grok-rs/waitup:alpine
    command: ["waitup", "redis:6379", "--timeout", "60s"]

  # Stage 3: Wait for external API
  - name: wait-external
    image: ghcr.io/grok-rs/waitup:alpine
    command:
      - waitup
      - https://external-api.example.com/health
      - --expect-status
      - "200"
      - --timeout
      - "120s"

  containers:
  - name: app
    image: myapp:latest
```

### ConfigMap Configuration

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
        command: ["waitup", "postgres:5432", "redis:6379", "--all"]
        envFrom:
        - configMapRef:
            name: waitup-config
      containers:
      - name: app
        image: myapp:latest
```

## Job Patterns

### Database Migration Job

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
        image: ghcr.io/grok-rs/waitup:alpine
        command: ["waitup", "postgres:5432", "--timeout", "300s", "--verbose"]
      containers:
      - name: migrate
        image: myapp:latest
        command: ["./run-migrations.sh"]
      restartPolicy: Never
  backoffLimit: 3
```

### CronJob with Dependencies

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: daily-report
spec:
  schedule: "0 2 * * *"
  jobTemplate:
    spec:
      template:
        spec:
          initContainers:
          - name: wait-services
            image: ghcr.io/grok-rs/waitup:alpine
            command:
              - waitup
              - postgres:5432
              - redis:6379
              - https://api-service/health
              - --all
              - --timeout
              - "600s"
          containers:
          - name: report
            image: myapp:latest
            command: ["./generate-report.sh"]
          restartPolicy: OnFailure
```

## StatefulSet Integration

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: web
spec:
  serviceName: "web"
  replicas: 3
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      initContainers:
      - name: wait-for-db-cluster
        image: ghcr.io/grok-rs/waitup:alpine
        command:
          - waitup
          - postgres-0.postgres:5432
          - postgres-1.postgres:5432
          - postgres-2.postgres:5432
          - --any
          - --timeout
          - "300s"
      containers:
      - name: app
        image: myapp:latest
```

## Liveness and Readiness Probes

### Liveness Probe

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: myapp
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
      periodSeconds: 30
      failureThreshold: 3
```

### Readiness Probe

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: myapp
spec:
  containers:
  - name: app
    image: myapp:latest
    readinessProbe:
      exec:
        command:
        - waitup
        - localhost:8080/ready
        - --timeout
        - "3s"
      initialDelaySeconds: 10
      periodSeconds: 5
```

## Service Mesh Integration

### Istio Init Container

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: myapp
spec:
  initContainers:
  # Wait for Istio proxy
  - name: wait-istio
    image: ghcr.io/grok-rs/waitup:alpine
    command: ["waitup", "localhost:15000", "--timeout", "60s"]

  # Wait for application dependencies
  - name: wait-deps
    image: ghcr.io/grok-rs/waitup:alpine
    command:
      - waitup
      - postgres:5432
      - redis:6379
      - --timeout
      - "180s"

  containers:
  - name: app
    image: myapp:latest
```

### Service Mesh External Dependencies

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: myapp
spec:
  initContainers:
  - name: wait-external-services
    image: ghcr.io/grok-rs/waitup:alpine
    command:
      - waitup
      - https://external-api.company.com/health
      - https://auth.company.com/health
      - --all
      - --timeout
      - "300s"
      - --header
      - "Authorization:Bearer ${API_TOKEN}"
    env:
    - name: API_TOKEN
      valueFrom:
        secretKeyRef:
          name: api-credentials
          key: token
  containers:
  - name: app
    image: myapp:latest
```

## Helm Chart Integration

### Helm Template

```yaml
{{- if .Values.waitFor.enabled }}
initContainers:
{{- range .Values.waitFor.services }}
- name: wait-{{ .name }}
  image: {{ $.Values.waitFor.image | default "ghcr.io/grok-rs/waitup:alpine" }}
  command: ["waitup"]
  args:
    - "{{ .target }}"
    - "--timeout={{ .timeout | default "60s" }}"
    {{- if .expectStatus }}
    - "--expect-status={{ .expectStatus }}"
    {{- end }}
    {{- if .headers }}
    {{- range .headers }}
    - "--header={{ . }}"
    {{- end }}
    {{- end }}
{{- end }}
{{- end }}
```

### Helm Values

```yaml
waitFor:
  enabled: true
  image: "ghcr.io/grok-rs/waitup:alpine"
  services:
    - name: database
      target: "postgres:5432"
      timeout: "120s"
    - name: cache
      target: "redis:6379"
      timeout: "30s"
    - name: api
      target: "https://api-service/health"
      timeout: "60s"
      expectStatus: "200"
      headers:
        - "Authorization:Bearer token"
```

## Namespace and Cross-Namespace

### Same Namespace

```yaml
initContainers:
- name: wait-services
  image: ghcr.io/grok-rs/waitup:alpine
  command:
    - waitup
    - postgres:5432
    - redis:6379
    - --timeout
    - "180s"
```

### Cross-Namespace

```yaml
initContainers:
- name: wait-cross-ns
  image: ghcr.io/grok-rs/waitup:alpine
  command:
    - waitup
    - postgres.database-ns.svc.cluster.local:5432
    - redis.cache-ns.svc.cluster.local:6379
    - --timeout
    - "300s"
```

## Debugging

### View Init Container Logs

```bash
# Check init container status
kubectl describe pod <pod-name>

# View logs
kubectl logs <pod-name> -c wait-for-deps

# Follow logs in real-time
kubectl logs <pod-name> -c wait-for-deps -f
```

### Check Events

```bash
# View events sorted by time
kubectl get events --sort-by=.metadata.creationTimestamp

# Filter events for specific pod
kubectl get events --field-selector involvedObject.name=<pod-name>
```

### Test Connectivity from Pod

```bash
# Run debug pod
kubectl run debug --image=ghcr.io/grok-rs/waitup:alpine --rm -it -- sh

# Test from within pod
waitup postgres:5432 --verbose
waitup redis:6379 --timeout 10s
waitup https://external-api.com/health --expect-status 200
```

### Common Issues

**Init container fails immediately:**
```bash
# Check if service exists
kubectl get svc

# Verify DNS resolution
kubectl run debug --image=alpine --rm -it -- nslookup postgres
```

**Timeout errors:**
```bash
# Check if pods are running
kubectl get pods

# Check service endpoints
kubectl get endpoints

# Increase timeout in deployment
kubectl edit deployment <deployment-name>
```

**Network policy blocking:**
```bash
# Check network policies
kubectl get networkpolicies

# Test connectivity
kubectl exec -it <pod-name> -- waitup <service>:port --verbose
```
