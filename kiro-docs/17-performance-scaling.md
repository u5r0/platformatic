# Performance & Scaling

Optimization strategies and production patterns for Platformatic applications.

## Performance Features

### 1. Worker Threads
Multiple services run in parallel worker threads for better CPU utilization.

### 2. Connection Pooling
Database connection pooling via Knex.js:

```json
{
  "db": {
    "connectionString": "postgres://localhost/mydb",
    "pool": {
      "min": 2,
      "max": 10
    }
  }
}
```

### 3. HTTP Caching
Built-in HTTP response caching with `@platformatic/undici-cache-memory`.

### 4. Schema Lock
Database schema caching to avoid repeated introspection:

```json
{
  "db": {
    "schemalock": true
  }
}
```

## Scaling Strategies

### Horizontal Scaling

Run multiple instances behind a load balancer:

```bash
# Instance 1
PORT=3001 wattpm start

# Instance 2
PORT=3002 wattpm start

# Instance 3
PORT=3003 wattpm start
```

### Kubernetes Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: platformatic-app
spec:
  replicas: 3
  template:
    spec:
      containers:
      - name: app
        image: my-app:latest
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
```

### Database Scaling

- Read replicas for read-heavy workloads
- Connection pooling
- Query optimization
- Caching layer (Redis)

## Monitoring

### Metrics
- Request rate
- Response time
- Error rate
- CPU/Memory usage

### Alerts
- High error rate
- Slow responses
- Resource exhaustion

---

*See [Observability](./15-observability.md) for monitoring setup.*
