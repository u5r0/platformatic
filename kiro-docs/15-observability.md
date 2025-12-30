# Observability

Built-in logging, metrics, and distributed tracing.

## Logging

### Pino Logger

High-performance JSON logging:

```javascript
app.log.info('User created')
app.log.error({ err }, 'Error occurred')
app.log.debug({ user }, 'User details')
```

### Configuration

```json
{
  "server": {
    "logger": {
      "level": "info",
      "pretty": true
    }
  }
}
```

### Log Levels
- `trace` - Very detailed
- `debug` - Debug information
- `info` - General information
- `warn` - Warnings
- `error` - Errors
- `fatal` - Fatal errors

## Metrics

### Prometheus Metrics

**Package**: `@platformatic/metrics`

Auto-collected metrics:
- HTTP request duration
- HTTP request count
- Process CPU usage
- Process memory usage
- Event loop lag

### Configuration

```json
{
  "metrics": {
    "server": "prometheus",
    "port": 9090,
    "hostname": "0.0.0.0"
  }
}
```

### Accessing Metrics

```bash
curl http://localhost:9090/metrics
```

## Distributed Tracing

### OpenTelemetry

**Package**: `@platformatic/telemetry`

Automatic trace collection:
- HTTP requests
- Database queries
- Service-to-service calls

### Configuration

```json
{
  "telemetry": {
    "serviceName": "my-service",
    "exporter": {
      "type": "otlp",
      "endpoint": "http://localhost:4318"
    }
  }
}
```

### Exporters
- OTLP (OpenTelemetry Protocol)
- Zipkin
- Jaeger

---

*See [Runtime Architecture](./04-runtime-architecture.md) for unified observability.*
