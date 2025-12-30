# Build & Deployment

This document covers the build system, configuration, and deployment strategies for Platformatic applications.

## Table of Contents
- [Build System](#build-system)
- [Configuration Management](#configuration-management)
- [Development Build](#development-build)
- [Production Build](#production-build)
- [Docker Deployment](#docker-deployment)
- [Kubernetes Deployment](#kubernetes-deployment)
- [Environment Variables](#environment-variables)

## Build System

### Build Tools

#### TypeScript Compilation
Most packages use TypeScript with standard `tsc` compilation:

```json
{
  "scripts": {
    "build": "tsc",
    "dev": "tsc --watch"
  }
}
```

**Configuration** (`tsconfig.json`):
```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ES2022",
    "moduleResolution": "node",
    "esModuleInterop": true,
    "strict": true,
    "skipLibCheck": true
  }
}
```

#### Schema Generation
Packages with configuration generate JSON Schema files:

```bash
# Generate schema for a package
cd packages/service
npm run gen-schema

# Generate schemas for all packages
pnpm gen-schema
```

**Schema Generation Script**:
```javascript
// lib/schema.js
import { schema } from './schema-definition.js'
console.log(JSON.stringify(schema, null, 2))
```

#### Type Generation
Auto-generate TypeScript types from JSON Schema:

```bash
# Generate types for a package
cd packages/service
npm run gen-types

# Generate types for all packages
pnpm gen-types
```

Uses `json-schema-to-typescript` to create `config.d.ts` files.

### Build Scripts

#### Root Level
```json
{
  "scripts": {
    "build": "pnpm -r --workspace-concurrency=1 run --if-present build",
    "gen-schema": "pnpm -r --workspace-concurrency=1 run --if-present gen-schema",
    "gen-types": "pnpm -r --workspace-concurrency=1 run --if-present gen-types",
    "gen-schemas-types": "node ./scripts/gen-schemas-types.js"
  }
}
```

#### Package Level
```json
{
  "scripts": {
    "build": "npm run gen-schema && npm run gen-types",
    "gen-schema": "node lib/schema.js > schema.json",
    "gen-types": "json2ts > config.d.ts < schema.json",
    "prepublishOnly": "npm run build"
  }
}
```

### Build Order

Packages must be built in dependency order:

1. **Foundation Layer**
   - `@platformatic/foundation`
   - `@platformatic/globals`

2. **Core Infrastructure**
   - `@platformatic/itc`
   - `@platformatic/metrics`
   - `@platformatic/telemetry`

3. **SQL Layer**
   - `@platformatic/sql-mapper`
   - `@platformatic/sql-json-schema-mapper`
   - `@platformatic/sql-graphql`
   - `@platformatic/sql-openapi`
   - `@platformatic/sql-events`

4. **Database Layer**
   - `@platformatic/db-core`
   - `@platformatic/db-authorization`
   - `@platformatic/db`

5. **Service Layer**
   - `@platformatic/basic`
   - `@platformatic/service`
   - `@platformatic/composer`
   - `@platformatic/gateway`

6. **Framework Integrations**
   - `@platformatic/node`
   - `@platformatic/next`
   - `@platformatic/astro`
   - `@platformatic/remix`
   - `@platformatic/vite`
   - `@platformatic/nest`

7. **Runtime & CLI**
   - `@platformatic/runtime`
   - `@platformatic/control`
   - `@platformatic/cli`
   - `@platformatic/wattpm`

## Configuration Management

### Configuration Formats

Platformatic supports multiple configuration formats:
- **JSON** - `platformatic.json`
- **YAML** - `platformatic.yml`
- **TOML** - `platformatic.toml`
- **JavaScript** - `platformatic.config.js` (for dynamic config)

### Configuration Schema

Each package defines its configuration schema:

```javascript
// packages/service/lib/schema.js
export const schema = {
  $id: 'https://schemas.platformatic.dev/@platformatic/service/2.0.0.json',
  type: 'object',
  properties: {
    server: {
      type: 'object',
      properties: {
        hostname: { type: 'string' },
        port: { type: 'integer' }
      }
    },
    plugins: {
      type: 'object',
      properties: {
        paths: {
          type: 'array',
          items: { type: 'string' }
        }
      }
    }
  }
}
```

### Environment Variable Interpolation

Configuration files support environment variable interpolation:

```json
{
  "server": {
    "hostname": "{PLT_SERVER_HOSTNAME}",
    "port": "{PORT}"
  },
  "db": {
    "connectionString": "{DATABASE_URL}"
  }
}
```

**Syntax**:
- `{VAR_NAME}` - Required variable (throws if missing)
- `{VAR_NAME:-default}` - Optional with default value

## Development Build

### Local Development Setup

```bash
# Install dependencies
pnpm install

# Build all packages
pnpm build

# Link CLI tools globally
pnpm global-links

# Verify installation
wattpm --version
```

### Watch Mode

For active development:

```bash
# Watch a specific package
cd packages/service
pnpm dev

# Or use tsc directly
tsc --watch
```

### Development Server

```bash
# Create a test application
wattpm create my-app
cd my-app

# Start in development mode
wattpm start

# Or with auto-reload
wattpm start --watch
```

## Production Build

### Building for Production

```bash
# Build all packages
pnpm build

# Run tests
pnpm test

# Lint code
pnpm lint
```

### Application Build

```bash
# Navigate to your application
cd my-app

# Build the application
wattpm build

# Start in production mode
NODE_ENV=production wattpm start
```

### Optimization

**Production Configuration**:
```json
{
  "server": {
    "logger": {
      "level": "info"
    }
  },
  "metrics": {
    "server": "prometheus",
    "port": 9090
  },
  "telemetry": {
    "serviceName": "my-service",
    "exporter": {
      "type": "otlp"
    }
  }
}
```

## Docker Deployment

### Dockerfile

**Multi-stage build for production**:

```dockerfile
# Build stage
FROM node:22-alpine AS builder

WORKDIR /app

# Install pnpm
RUN npm install -g pnpm

# Copy package files
COPY package.json pnpm-lock.yaml ./
COPY pnpm-workspace.yaml ./
COPY packages ./packages

# Install dependencies
RUN pnpm install --frozen-lockfile

# Build packages
RUN pnpm build

# Production stage
FROM node:22-alpine

WORKDIR /app

# Install pnpm
RUN npm install -g pnpm

# Copy built artifacts
COPY --from=builder /app/package.json ./
COPY --from=builder /app/pnpm-lock.yaml ./
COPY --from=builder /app/packages ./packages

# Install production dependencies only
RUN pnpm install --prod --frozen-lockfile

# Expose port
EXPOSE 3042

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD node -e "require('http').get('http://localhost:3042/_health', (r) => process.exit(r.statusCode === 200 ? 0 : 1))"

# Start application
CMD ["node", "packages/wattpm/dist/cli.js", "start"]
```

### Docker Compose

**Development setup**:

```yaml
version: '3.8'

services:
  app:
    build: .
    ports:
      - "3042:3042"
      - "9090:9090"  # Metrics
    environment:
      - DATABASE_URL=postgres://postgres:postgres@db:5432/mydb
      - LOG_LEVEL=info
      - NODE_ENV=production
    depends_on:
      - db
    volumes:
      - ./config:/app/config

  db:
    image: postgres:15-alpine
    environment:
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=postgres
      - POSTGRES_DB=mydb
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

### Building Docker Image

```bash
# Build image
docker build -t my-platformatic-app .

# Run container
docker run -p 3042:3042 \
  -e DATABASE_URL=postgres://localhost/mydb \
  my-platformatic-app

# Using Docker Compose
docker-compose up -d
```

## Kubernetes Deployment

### Deployment Manifest

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: platformatic-app
  labels:
    app: platformatic-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: platformatic-app
  template:
    metadata:
      labels:
        app: platformatic-app
    spec:
      containers:
      - name: app
        image: my-platformatic-app:latest
        ports:
        - containerPort: 3042
          name: http
        - containerPort: 9090
          name: metrics
        env:
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: db-credentials
              key: url
        - name: NODE_ENV
          value: "production"
        - name: LOG_LEVEL
          value: "info"
        livenessProbe:
          httpGet:
            path: /_health
            port: 3042
          initialDelaySeconds: 10
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /_health
            port: 3042
          initialDelaySeconds: 5
          periodSeconds: 5
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
```

### Service Manifest

```yaml
apiVersion: v1
kind: Service
metadata:
  name: platformatic-app
spec:
  selector:
    app: platformatic-app
  ports:
  - name: http
    port: 80
    targetPort: 3042
  - name: metrics
    port: 9090
    targetPort: 9090
  type: LoadBalancer
```

### ConfigMap

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: platformatic-config
data:
  platformatic.json: |
    {
      "server": {
        "hostname": "0.0.0.0",
        "port": 3042
      },
      "metrics": {
        "server": "prometheus",
        "port": 9090
      }
    }
```

### Deployment Commands

```bash
# Apply manifests
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl apply -f configmap.yaml

# Check status
kubectl get pods
kubectl get services

# View logs
kubectl logs -f deployment/platformatic-app

# Scale deployment
kubectl scale deployment platformatic-app --replicas=5
```

## Environment Variables

### Common Variables

#### Server Configuration
- `PLT_SERVER_HOSTNAME` - Server hostname (default: `127.0.0.1`)
- `PLT_SERVER_PORT` / `PORT` - Server port (default: `3042`)
- `PLT_SERVER_LOGGER_LEVEL` / `LOG_LEVEL` - Log level (trace, debug, info, warn, error)

#### Database Configuration
- `DATABASE_URL` - Database connection string
- `PLT_DATABASE_POOL_SIZE` - Connection pool size

#### Observability
- `PLT_METRICS_PORT` - Metrics server port (default: `9090`)
- `PLT_TELEMETRY_SERVICE_NAME` - Service name for tracing
- `PLT_TELEMETRY_EXPORTER_TYPE` - Exporter type (otlp, zipkin, jaeger)
- `PLT_TELEMETRY_EXPORTER_ENDPOINT` - Exporter endpoint URL

#### Runtime
- `NODE_ENV` - Environment (development, production, test)
- `PLT_ROOT` - Application root directory

### Environment File

Create `.env` file:

```bash
# Server
PORT=3042
LOG_LEVEL=info

# Database
DATABASE_URL=postgres://user:pass@localhost:5432/mydb

# Metrics
PLT_METRICS_PORT=9090

# Telemetry
PLT_TELEMETRY_SERVICE_NAME=my-service
PLT_TELEMETRY_EXPORTER_TYPE=otlp
PLT_TELEMETRY_EXPORTER_ENDPOINT=http://localhost:4318
```

### Loading Environment Variables

Platformatic automatically loads `.env` files using `env-schema`:

```javascript
// Loaded automatically on startup
import envSchema from 'env-schema'

const config = envSchema({
  schema: {
    type: 'object',
    properties: {
      PORT: { type: 'integer', default: 3042 },
      DATABASE_URL: { type: 'string' }
    },
    required: ['DATABASE_URL']
  }
})
```

## Next Steps

- **Runtime Architecture**: See [Runtime Architecture](./04-runtime-architecture.md) for orchestration details
- **Service Layer**: Check [Service Layer](./05-service-layer.md) for HTTP service configuration
- **Database Services**: Review [Database Services](./06-database-services.md) for database setup
- **Development Workflow**: Explore [Development Workflow](./18-development-workflow.md) for local development
