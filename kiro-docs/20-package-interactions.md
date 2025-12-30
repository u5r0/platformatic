# Package Interactions & Architecture

This document provides a comprehensive overview of how the 35+ packages in the Platformatic monorepo interact with each other.

## Table of Contents
- [Architecture Overview](#architecture-overview)
- [Package Dependency Graph](#package-dependency-graph)
- [Core Packages](#core-packages)
- [Data Flow Patterns](#data-flow-patterns)
- [Service Communication](#service-communication)
- [Framework Integration Flow](#framework-integration-flow)

## Architecture Overview

### High-Level Structure

```
wattpm (CLI)                 # User-facing CLI
├── @platformatic/runtime    # Orchestrates multiple services
│   ├── Service 1 (@platformatic/db)
│   ├── Service 2 (@platformatic/service)
│   ├── Service 3 (@platformatic/next)
│   └── Gateway (@platformatic/composer)
└── @platformatic/control    # Runtime management API

@platformatic/db             # Database service
├── @platformatic/db-core    # Core database logic
├── @platformatic/sql-mapper # ORM layer
├── @platformatic/sql-graphql # GraphQL generation
├── @platformatic/sql-openapi # REST generation
└── @platformatic/service    # HTTP server base

@platformatic/service        # HTTP service
├── @platformatic/basic      # Basic service template
├── @platformatic/foundation # Core utilities
└── fastify                  # Web framework

Framework Integrations
├── @platformatic/next       # Next.js
├── @platformatic/astro      # Astro
├── @platformatic/remix      # Remix
├── @platformatic/vite       # Vite
└── @platformatic/node       # Generic Node.js
    └── @platformatic/basic  # Service base
```

## Package Dependency Graph

### Complete Dependency Flow

```
┌─────────────────────────────────────────────────────────────┐
│                    wattpm (Main CLI)                        │
│                  User Entry Point                           │
└────────────────┬────────────────────────────┬───────────────┘
                 │                            │
        ┌────────▼────────┐          ┌───────▼────────┐
        │  @platformatic/ │          │ @platformatic/ │
        │    runtime      │          │    control     │
        │  (Orchestrator) │          │  (Management)  │
        └────────┬────────┘          └────────────────┘
                 │
                 │ Manages multiple services
                 │
        ┌────────▼────────────────────────────────────┐
        │         Service Types                       │
        ├─────────────────────────────────────────────┤
        │ @platformatic/db      - Database APIs       │
        │ @platformatic/service - HTTP services       │
        │ @platformatic/composer - API composition    │
        │ @platformatic/next    - Next.js apps        │
        │ @platformatic/astro   - Astro sites         │
        │ ... and more                                │
        └────────┬────────────────────────────────────┘
                 │
        ┌────────▼────────────────────────────────────┐
        │         Foundation Layer                    │
        ├─────────────────────────────────────────────┤
        │ @platformatic/foundation - Core utilities   │
        │ @platformatic/itc       - Inter-thread comm │
        │ @platformatic/metrics   - Metrics           │
        │ @platformatic/telemetry - Tracing           │
        │ @platformatic/sql-mapper - ORM              │
        └─────────────────────────────────────────────┘
```

### Detailed Package Dependencies

#### Runtime Layer
```
@platformatic/runtime
├── @platformatic/foundation
├── @platformatic/itc
├── @platformatic/control
├── @platformatic/metrics
├── @platformatic/telemetry
├── @platformatic/basic
└── @platformatic/generators
```

#### Database Layer
```
@platformatic/db
├── @platformatic/db-core
│   ├── @platformatic/sql-mapper
│   │   └── @platformatic/foundation
│   └── @platformatic/foundation
├── @platformatic/db-authorization
├── @platformatic/sql-graphql
│   └── @platformatic/sql-mapper
├── @platformatic/sql-openapi
│   └── @platformatic/sql-mapper
├── @platformatic/sql-events
└── @platformatic/service
    ├── @platformatic/basic
    │   └── @platformatic/foundation
    └── @platformatic/foundation
```

#### Service Layer
```
@platformatic/service
├── @platformatic/basic
│   └── @platformatic/foundation
├── @platformatic/foundation
├── @platformatic/generators
├── @platformatic/metrics
├── @platformatic/telemetry
└── fastify (external)
```

#### Framework Integrations
```
@platformatic/next
├── @platformatic/basic
│   └── @platformatic/foundation
├── @platformatic/foundation
└── @platformatic/node

@platformatic/astro
├── @platformatic/basic
├── @platformatic/foundation
└── @platformatic/node

@platformatic/vite
├── @platformatic/basic
├── @platformatic/foundation
└── @platformatic/node
```

## Core Packages

### 1. Foundation Package

**Location**: `packages/foundation/`
**Purpose**: Core utilities and abstractions used by all packages

**Exports**:
```javascript
// Configuration management
import { loadConfig, saveConfig } from '@platformatic/foundation'

// Schema utilities
import { schema } from '@platformatic/foundation'

// Error handling
import { errors } from '@platformatic/foundation'

// Utilities
import { utils } from '@platformatic/foundation'
```

**Used By**: Almost every package in the monorepo

### 2. Runtime Package

**Location**: `packages/runtime/`
**Purpose**: Orchestrates multiple services as a single application

**Key Features**:
- Multi-service management
- Worker thread orchestration
- Inter-service communication
- Unified logging and metrics
- Health checks

**Configuration Example**:
```json
{
  "$schema": "https://schemas.platformatic.dev/@platformatic/runtime/2.0.0.json",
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
  ]
}
```

**How Runtime Uses Other Packages**:
```javascript
// runtime/lib/start.js
import { loadConfig } from '@platformatic/foundation'
import { createITC } from '@platformatic/itc'
import { setupMetrics } from '@platformatic/metrics'
import { setupTelemetry } from '@platformatic/telemetry'

// Load each service
for (const service of config.services) {
  const serviceConfig = await loadConfig(service.path)
  const worker = await startWorker(service, serviceConfig)
  workers.push(worker)
}
```

### 3. Service Package

**Location**: `packages/service/`
**Purpose**: HTTP service framework based on Fastify

**Key Features**:
- Fastify-based HTTP server
- Plugin system
- OpenAPI documentation
- Configuration management
- Type generation

**How Service Uses Foundation**:
```javascript
// service/lib/service.js
import { loadConfig } from '@platformatic/foundation'
import { setupMetrics } from '@platformatic/metrics'
import { setupTelemetry } from '@platformatic/telemetry'
import Fastify from 'fastify'

export async function buildServer(opts) {
  const config = await loadConfig(opts.configPath)
  
  const app = Fastify({
    logger: config.server.logger
  })
  
  // Setup observability
  await setupMetrics(app, config.metrics)
  await setupTelemetry(app, config.telemetry)
  
  // Load plugins
  await app.register(autoload, {
    dir: config.plugins.paths
  })
  
  return app
}
```

### 4. Database Package

**Location**: `packages/db/`
**Purpose**: Database service with auto-generated APIs

**How DB Uses SQL Layer**:
```javascript
// db/lib/db.js
import { connect } from '@platformatic/sql-mapper'
import { setupGraphQL } from '@platformatic/sql-graphql'
import { setupOpenAPI } from '@platformatic/sql-openapi'
import { setupAuthorization } from '@platformatic/db-authorization'

export async function buildDB(opts) {
  // Connect to database
  const mapper = await connect({
    connectionString: opts.db.connectionString,
    log: opts.server.logger
  })
  
  // Setup authorization
  await setupAuthorization(mapper, opts.authorization)
  
  // Generate GraphQL API
  await setupGraphQL(mapper, opts.graphql)
  
  // Generate REST API
  await setupOpenAPI(mapper, opts.openapi)
  
  return mapper
}
```

### 5. SQL Mapper Package

**Location**: `packages/sql-mapper/`
**Purpose**: ORM layer for database access

**Features**:
- Multi-database support (PostgreSQL, MySQL, SQLite, MariaDB)
- Entity management
- Relationship handling
- Query building

**Usage Example**:
```javascript
// Using sql-mapper
import { connect } from '@platformatic/sql-mapper'

const mapper = await connect({
  connectionString: 'postgres://localhost/mydb'
})

// Access entities
const users = await mapper.entities.user.find({
  where: { active: true }
})

// Relationships
const userWithPosts = await mapper.entities.user.find({
  where: { id: 1 },
  include: ['posts']
})
```

## Data Flow Patterns

### 1. HTTP Request Flow

```
Client Request
    ↓
Runtime (port routing)
    ↓
Service (Fastify)
    ↓
Plugins (middleware)
    ↓
Route Handler
    ↓
Business Logic
    ↓
SQL Mapper (if database)
    ↓
Database
    ↓
Response (back through stack)
```

### 2. Database Service Request Flow

```
Client Request (REST or GraphQL)
    ↓
@platformatic/db (Fastify server)
    ↓
@platformatic/sql-openapi or @platformatic/sql-graphql
    ↓
@platformatic/db-authorization (check permissions)
    ↓
@platformatic/sql-mapper (ORM)
    ↓
Database (via Knex)
    ↓
Response (auto-formatted)
```

### 3. Multi-Service Communication

```
Frontend Service (@platformatic/next)
    ↓
HTTP Request to API
    ↓
Runtime (internal routing)
    ↓
API Service (@platformatic/service)
    ↓
HTTP Request to DB
    ↓
Runtime (internal routing)
    ↓
DB Service (@platformatic/db)
    ↓
Database
```

### 4. Inter-Thread Communication (ITC)

```
Main Thread (Runtime)
    ↓
@platformatic/itc (message passing)
    ↓
Worker Thread (Service 1)
    ↓
@platformatic/itc (message passing)
    ↓
Worker Thread (Service 2)
```

**ITC Usage**:
```javascript
// In service 1
import { getITC } from '@platformatic/itc'

const itc = getITC()
const response = await itc.send('service2', {
  method: 'GET',
  url: '/api/data'
})
```

## Service Communication

### Internal Service Communication

Services within a runtime can communicate via:

1. **HTTP** - Standard HTTP requests
2. **ITC** - Inter-thread communication (faster)
3. **Shared State** - Via runtime context

**HTTP Communication**:
```javascript
// service1/routes/api.js
export default async function (app) {
  app.get('/data', async (request, reply) => {
    // Call service2 via HTTP
    const response = await fetch('http://service2/api/users')
    const data = await response.json()
    return data
  })
}
```

**ITC Communication**:
```javascript
// service1/routes/api.js
import { getITC } from '@platformatic/itc'

export default async function (app) {
  const itc = getITC()
  
  app.get('/data', async (request, reply) => {
    // Call service2 via ITC (faster)
    const response = await itc.send('service2', {
      method: 'GET',
      url: '/api/users'
    })
    return response.body
  })
}
```

### API Composition

**Composer/Gateway Pattern**:
```
Client
    ↓
@platformatic/composer (Gateway)
    ├─→ Service 1 (@platformatic/db)
    ├─→ Service 2 (@platformatic/service)
    └─→ Service 3 (@platformatic/next)
    ↓
Aggregated Response
```

**Composer Configuration**:
```json
{
  "$schema": "https://schemas.platformatic.dev/@platformatic/composer/2.0.0.json",
  "composer": {
    "services": [
      {
        "id": "users-api",
        "origin": "http://users-service",
        "prefix": "/users"
      },
      {
        "id": "posts-api",
        "origin": "http://posts-service",
        "prefix": "/posts"
      }
    ]
  }
}
```

## Framework Integration Flow

### Next.js Integration

```
@platformatic/next
    ↓
Builds Next.js app
    ↓
@platformatic/node (serves built app)
    ↓
@platformatic/basic (HTTP server)
    ↓
@platformatic/foundation
```

**How Next.js Integration Works**:
```javascript
// next/lib/next.js
import { buildNode } from '@platformatic/node'

export async function buildNext(opts) {
  // Build Next.js app
  await buildNextApp(opts.path)
  
  // Serve with node capability
  return buildNode({
    ...opts,
    entrypoint: '.next/standalone/server.js'
  })
}
```

### Vite Integration

```
@platformatic/vite
    ↓
Builds Vite app
    ↓
Serves static files
    ↓
@platformatic/basic (HTTP server)
    ↓
@platformatic/foundation
```

**How Vite Integration Works**:
```javascript
// vite/lib/vite.js
import { buildBasic } from '@platformatic/basic'
import fastifyStatic from '@fastify/static'

export async function buildVite(opts) {
  // Build Vite app
  await buildViteApp(opts.path)
  
  // Create basic service
  const app = await buildBasic(opts)
  
  // Serve static files
  await app.register(fastifyStatic, {
    root: path.join(opts.path, 'dist'),
    prefix: '/'
  })
  
  return app
}
```

## Package Interaction Examples

### Example 1: Creating a Database Service

```
User runs: wattpm create my-db --type db
    ↓
@platformatic/wattpm (CLI)
    ↓
@platformatic/generators (scaffolding)
    ↓
Creates project with @platformatic/db
    ↓
User runs: wattpm start
    ↓
@platformatic/runtime loads service
    ↓
@platformatic/db starts
    ├─→ @platformatic/sql-mapper connects to DB
    ├─→ @platformatic/sql-graphql generates GraphQL
    ├─→ @platformatic/sql-openapi generates REST
    └─→ @platformatic/service starts HTTP server
```

### Example 2: Multi-Service Application

```
User creates runtime with 3 services:
    ↓
@platformatic/runtime
    ├─→ Worker 1: @platformatic/db (database)
    ├─→ Worker 2: @platformatic/service (API)
    └─→ Worker 3: @platformatic/next (frontend)
    ↓
@platformatic/itc enables communication
    ↓
Frontend → API → Database (via ITC or HTTP)
```

### Example 3: API Gateway

```
@platformatic/composer
    ├─→ Aggregates multiple services
    ├─→ Service 1: Users API
    ├─→ Service 2: Posts API
    └─→ Service 3: Comments API
    ↓
Unified API at /api
    ├─→ /api/users → Service 1
    ├─→ /api/posts → Service 2
    └─→ /api/comments → Service 3
```

## Summary

### Key Takeaways

1. **Foundation Layer** - Core utilities used by all packages
2. **Runtime** - Orchestrates multiple services as one application
3. **Service Types** - DB, Service, Composer, Framework integrations
4. **SQL Layer** - Mapper, GraphQL, OpenAPI generation
5. **ITC** - Fast inter-service communication
6. **Framework Integrations** - Build on top of basic service

### Dependency Patterns

- **Foundation** → Used by almost everything
- **Runtime** → Manages all service types
- **Service** → Base for DB and custom services
- **SQL Mapper** → Used by DB, GraphQL, OpenAPI
- **Basic** → Base for framework integrations

### Communication Patterns

- **HTTP** - Standard REST/GraphQL APIs
- **ITC** - Fast inter-thread messaging
- **Composer** - API aggregation and routing
- **Worker Threads** - Isolated service execution

---

*See [Runtime Architecture](./04-runtime-architecture.md) for detailed orchestration patterns.*
