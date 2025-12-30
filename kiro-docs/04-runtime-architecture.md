# Runtime Architecture

The Platformatic Runtime is the core orchestration layer that manages multiple Node.js services as a single application, providing unified logging, metrics, and inter-service communication.

## Table of Contents
- [Overview](#overview)
- [Multi-Service Orchestration](#multi-service-orchestration)
- [Worker Thread Architecture](#worker-thread-architecture)
- [Inter-Thread Communication](#inter-thread-communication)
- [Service Lifecycle](#service-lifecycle)
- [Configuration](#configuration)
- [Management API](#management-api)

## Overview

### What is the Runtime?

The Runtime (`@platformatic/runtime`) is the application server that:
- Runs multiple services in isolated worker threads
- Provides unified observability (logging, metrics, tracing)
- Enables inter-service communication
- Manages service lifecycle
- Exposes management APIs

### Architecture Diagram

```
┌─────────────────────────────────────────────────────────┐
│                   Main Thread                           │
│                                                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐ │
│  │   Runtime    │  │   Control    │  │   Metrics    │ │
│  │  Orchestrator│  │     API      │  │   Server     │ │
│  └──────────────┘  └──────────────┘  └──────────────┘ │
│                                                         │
│  ┌─────────────────────────────────────────────────┐  │
│  │         Inter-Thread Communication (ITC)        │  │
│  └─────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
           │                │                │
    ┌──────▼──────┐  ┌─────▼──────┐  ┌─────▼──────┐
    │  Worker 1   │  │  Worker 2  │  │  Worker 3  │
    │             │  │            │  │            │
    │ Service 1   │  │ Service 2  │  │ Service 3  │
    │ (Database)  │  │ (API)      │  │ (Frontend) │
    └─────────────┘  └────────────┘  └────────────┘
```

## Multi-Service Orchestration

### Service Types

The Runtime can orchestrate various service types:

1. **Database Services** (`@platformatic/db`)
   - Auto-generated REST/GraphQL APIs
   - Database migrations
   - Authorization rules

2. **HTTP Services** (`@platformatic/service`)
   - Custom API logic
   - Fastify-based
   - Plugin system

3. **API Gateways** (`@platformatic/composer`)
   - Aggregate multiple services
   - Request/response transformation

4. **Frontend Applications**
   - Next.js (`@platformatic/next`)
   - Astro (`@platformatic/astro`)
   - Remix (`@platformatic/remix`)
   - Vite (`@platformatic/vite`)
   - NestJS (`@platformatic/nest`)

5. **Generic Node.js** (`@platformatic/node`)
   - Any Node.js application

### Runtime Configuration

```json
{
  "$schema": "https://schemas.platformatic.dev/@platformatic/runtime/2.0.0.json",
  "entrypoint": "main",
  "autoload": {
    "path": "./services",
    "exclude": ["docs"]
  },
  "services": [
    {
      "id": "db",
      "path": "./services/db",
      "config": "platformatic.json"
    },
    {
      "id": "api",
      "path": "./services/api",
      "config": "platformatic.json"
    },
    {
      "id": "frontend",
      "path": "./services/frontend",
      "config": "platformatic.json"
    }
  ],
  "watch": true,
  "logger": {
    "level": "info"
  },
  "metrics": {
    "server": "prometheus",
    "port": 9090
  }
}
```

### Service Discovery

Services can reference each other by ID:

```javascript
// In service 'api', call service 'db'
const response = await fetch('http://db/api/users')

// Or via ITC
import { getITC } from '@platformatic/itc'
const itc = getITC()
const response = await itc.send('db', {
  method: 'GET',
  url: '/api/users'
})
```

## Worker Thread Architecture

### Why Worker Threads?

The Runtime uses Node.js worker threads to:
- **Isolate services** - Each service runs in its own thread
- **Improve performance** - Parallel execution
- **Prevent crashes** - One service crash doesn't affect others
- **Resource management** - Better CPU utilization

### Worker Thread Lifecycle

```
Main Thread
    ↓
Create Worker Thread
    ↓
Load Service Configuration
    ↓
Initialize Service
    ↓
Start HTTP Server
    ↓
Register with Runtime
    ↓
Ready to Accept Requests
```

### Worker Thread Implementation

```javascript
// runtime/lib/worker.js
import { Worker } from 'worker_threads'
import { join } from 'path'

export async function startWorker(service, config) {
  const worker = new Worker(
    join(__dirname, 'worker-entry.js'),
    {
      workerData: {
        serviceId: service.id,
        servicePath: service.path,
        config: config
      }
    }
  )
  
  // Handle worker messages
  worker.on('message', (msg) => {
    if (msg.type === 'ready') {
      console.log(`Service ${service.id} is ready`)
    }
  })
  
  // Handle worker errors
  worker.on('error', (err) => {
    console.error(`Service ${service.id} error:`, err)
  })
  
  return worker
}
```

### Worker Entry Point

```javascript
// runtime/lib/worker-entry.js
import { workerData, parentPort } from 'worker_threads'
import { loadService } from './service-loader.js'

async function start() {
  const { serviceId, servicePath, config } = workerData
  
  // Load and start service
  const service = await loadService(servicePath, config)
  await service.start()
  
  // Notify main thread
  parentPort.postMessage({ type: 'ready', serviceId })
}

start().catch(err => {
  console.error('Worker startup error:', err)
  process.exit(1)
})
```

## Inter-Thread Communication

### ITC Overview

The Inter-Thread Communication (`@platformatic/itc`) system enables fast, type-safe communication between services.

### ITC Architecture

```
Service A (Worker 1)
    ↓
ITC Client
    ↓
Message Queue (Main Thread)
    ↓
ITC Router
    ↓
ITC Server
    ↓
Service B (Worker 2)
```

### Using ITC

**In Service A**:
```javascript
import { getITC } from '@platformatic/itc'

export default async function (app) {
  const itc = getITC()
  
  app.get('/users', async (request, reply) => {
    // Call Service B via ITC
    const response = await itc.send('serviceB', {
      method: 'GET',
      url: '/api/users',
      headers: request.headers
    })
    
    return response.body
  })
}
```

**In Service B**:
```javascript
// Service B automatically receives ITC requests
// and routes them through its HTTP server
export default async function (app) {
  app.get('/api/users', async (request, reply) => {
    return [
      { id: 1, name: 'Alice' },
      { id: 2, name: 'Bob' }
    ]
  })
}
```

### ITC vs HTTP

**ITC Advantages**:
- Faster (no network overhead)
- Type-safe
- Automatic serialization
- Built-in error handling

**HTTP Advantages**:
- Standard protocol
- Works across networks
- Easier debugging
- Compatible with external services

### ITC Implementation

```javascript
// itc/lib/client.js
export class ITCClient {
  constructor(serviceId) {
    this.serviceId = serviceId
  }
  
  async send(targetService, request) {
    return new Promise((resolve, reject) => {
      const messageId = generateId()
      
      // Send message to main thread
      parentPort.postMessage({
        type: 'itc-request',
        messageId,
        from: this.serviceId,
        to: targetService,
        request
      })
      
      // Wait for response
      const handler = (msg) => {
        if (msg.type === 'itc-response' && msg.messageId === messageId) {
          parentPort.off('message', handler)
          resolve(msg.response)
        }
      }
      
      parentPort.on('message', handler)
    })
  }
}
```

## Service Lifecycle

### Startup Sequence

```
1. Load Runtime Configuration
    ↓
2. Initialize Main Thread
    ↓
3. Setup Metrics Server
    ↓
4. Setup Control API
    ↓
5. For Each Service:
    ├─→ Create Worker Thread
    ├─→ Load Service Config
    ├─→ Initialize Service
    ├─→ Start HTTP Server
    └─→ Register with Runtime
    ↓
6. Setup ITC Routing
    ↓
7. Start Entrypoint Service
    ↓
8. Runtime Ready
```

### Shutdown Sequence

```
1. Receive Shutdown Signal (SIGTERM/SIGINT)
    ↓
2. Stop Accepting New Requests
    ↓
3. For Each Service:
    ├─→ Drain Active Connections
    ├─→ Close HTTP Server
    ├─→ Cleanup Resources
    └─→ Terminate Worker Thread
    ↓
4. Close Metrics Server
    ↓
5. Close Control API
    ↓
6. Exit Process
```

### Graceful Shutdown

```javascript
// runtime/lib/runtime.js
import closeWithGrace from 'close-with-grace'

export class Runtime {
  async start() {
    // ... startup logic
    
    // Setup graceful shutdown
    closeWithGrace({ delay: 10000 }, async ({ signal, err }) => {
      if (err) {
        console.error('Shutdown error:', err)
      }
      
      console.log(`Received ${signal}, shutting down...`)
      await this.stop()
    })
  }
  
  async stop() {
    // Stop all services
    for (const worker of this.workers) {
      await worker.terminate()
    }
    
    // Close servers
    await this.metricsServer.close()
    await this.controlServer.close()
  }
}
```

## Configuration

### Runtime Configuration Schema

```json
{
  "$schema": "https://schemas.platformatic.dev/@platformatic/runtime/2.0.0.json",
  "entrypoint": "main",
  "autoload": {
    "path": "./services",
    "exclude": ["docs", "tests"]
  },
  "services": [
    {
      "id": "service-id",
      "path": "./path/to/service",
      "config": "platformatic.json",
      "useHttp": true
    }
  ],
  "watch": {
    "enabled": true,
    "ignore": ["*.test.js", "docs/**"]
  },
  "logger": {
    "level": "info",
    "pretty": true
  },
  "metrics": {
    "server": "prometheus",
    "port": 9090,
    "hostname": "0.0.0.0"
  },
  "telemetry": {
    "serviceName": "my-runtime",
    "exporter": {
      "type": "otlp",
      "endpoint": "http://localhost:4318"
    }
  },
  "managementApi": {
    "hostname": "127.0.0.1",
    "port": 3042
  }
}
```

### Service Configuration

Each service has its own configuration file:

```json
{
  "$schema": "https://schemas.platformatic.dev/@platformatic/service/2.0.0.json",
  "server": {
    "hostname": "0.0.0.0",
    "port": 0
  },
  "plugins": {
    "paths": ["./plugins"]
  }
}
```

**Note**: Port `0` means the runtime assigns a random available port.

## Management API

### Control API

The Runtime exposes a management API (`@platformatic/control`) for:
- Service status
- Health checks
- Metrics
- Configuration
- Logs

### API Endpoints

```
GET  /api/v1/services          # List all services
GET  /api/v1/services/:id      # Get service details
GET  /api/v1/services/:id/logs # Get service logs
POST /api/v1/services/:id/restart # Restart service
GET  /api/v1/metrics           # Get runtime metrics
GET  /api/v1/config            # Get runtime config
```

### Using the Control API

```javascript
// Get service status
const response = await fetch('http://localhost:3042/api/v1/services')
const services = await response.json()

console.log(services)
// [
//   { id: 'db', status: 'running', port: 3001 },
//   { id: 'api', status: 'running', port: 3002 },
//   { id: 'frontend', status: 'running', port: 3003 }
// ]
```

### Health Checks

```javascript
// Check runtime health
const response = await fetch('http://localhost:3042/_health')
const health = await response.json()

console.log(health)
// {
//   status: 'ok',
//   services: {
//     db: 'healthy',
//     api: 'healthy',
//     frontend: 'healthy'
//   }
// }
```

## Advanced Features

### Dynamic Service Loading

Load services at runtime:

```javascript
import { Runtime } from '@platformatic/runtime'

const runtime = new Runtime(config)
await runtime.start()

// Add service dynamically
await runtime.addService({
  id: 'new-service',
  path: './services/new-service',
  config: 'platformatic.json'
})
```

### Service Dependencies

Define service startup order:

```json
{
  "services": [
    {
      "id": "db",
      "path": "./services/db"
    },
    {
      "id": "api",
      "path": "./services/api",
      "dependencies": ["db"]
    },
    {
      "id": "frontend",
      "path": "./services/frontend",
      "dependencies": ["api"]
    }
  ]
}
```

### Hot Reload

Enable watch mode for development:

```json
{
  "watch": {
    "enabled": true,
    "ignore": ["*.test.js", "node_modules/**"]
  }
}
```

When files change, the runtime automatically restarts affected services.

## Next Steps

- **Service Layer**: See [Service Layer](./05-service-layer.md) for HTTP service details
- **Database Services**: Check [Database Services](./06-database-services.md) for database APIs
- **ITC**: Review [Inter-Thread Communication](./16-itc.md) for detailed ITC patterns
- **Package Interactions**: Explore [Package Interactions](./20-package-interactions.md) for how runtime works with other packages
