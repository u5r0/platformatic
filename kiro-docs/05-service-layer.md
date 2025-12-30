# Service Layer

The Service Layer (`@platformatic/service`) provides the foundation for building HTTP services in Platformatic, built on top of Fastify with additional features for observability, plugins, and API documentation.

## Table of Contents
- [Overview](#overview)
- [Architecture](#architecture)
- [Core Components](#core-components)
- [Plugin System](#plugin-system)
- [OpenAPI Documentation](#openapi-documentation)
- [GraphQL Support](#graphql-support)
- [Configuration](#configuration)
- [Internal Workings](#internal-workings)

## Overview

### What is a Service?

A Platformatic Service is a Fastify-based HTTP server that provides:

- **Fastify Foundation** - High-performance HTTP server
- **Plugin System** - Auto-load plugins from directories
- **OpenAPI Documentation** - Auto-generated API docs with Scalar UI
- **GraphQL Support** - Optional GraphQL endpoint via Mercurius
- **CORS** - Built-in CORS support
- **Health Checks** - Automatic health check endpoints
- **Observability** - Metrics, logging, and distributed tracing
- **TypeScript** - Full TypeScript support with auto-compilation
- **Hot Reload** - Watch mode for development

### Service Hierarchy

```
@platformatic/service
    ↓
@platformatic/basic (Base capability)
    ↓
@platformatic/foundation (Core utilities)
    ↓
Fastify (HTTP framework)
```

### Key Features

1. **Zero Configuration** - Sensible defaults, optional customization
2. **Plugin Architecture** - Extend with Fastify plugins
3. **Auto-loading** - Automatically load routes and plugins
4. **Type Safety** - TypeScript support throughout
5. **Production Ready** - Built-in observability and error handling

## Architecture

### Package Structure

```
@platformatic/service
├── lib/
│   ├── application.js (Main plugin)
│   ├── capability.js (Service capability)
│   ├── schema.js (Configuration schema)
│   ├── generator.js (Project generator)
│   ├── compile.js (TypeScript compilation)
│   └── plugins/
│       ├── openapi.js (OpenAPI setup)
│       ├── graphql.js (GraphQL setup)
│       ├── cors.js (CORS setup)
│       ├── health-check.js (Health check)
│       ├── plugins.js (Plugin loader)
│       └── sandbox-wrapper.js (Plugin isolation)
├── index.js (Entry point)
└── package.json
```

### Component Dependencies

```
@platformatic/service
├── @platformatic/basic
│   ├── @platformatic/foundation
│   ├── @platformatic/itc
│   ├── @platformatic/metrics
│   └── @platformatic/telemetry
├── @platformatic/generators
├── @platformatic/scalar-theme
├── fastify (HTTP server)
├── @fastify/swagger (OpenAPI)
├── mercurius (GraphQL)
└── @fastify/* (Various Fastify plugins)
```

### Request Flow

```
HTTP Request
    ↓
Fastify Server
    ↓
Telemetry Middleware (OpenTelemetry)
    ↓
Metrics Middleware (Prometheus)
    ↓
CORS (if enabled)
    ↓
Authentication (if configured)
    ↓
User Plugins (hooks, decorators)
    ↓
Route Handler
    ↓
Response Serialization
    ↓
HTTP Response
```

## Core Components

### 1. platformaticService Plugin

The main Fastify plugin that orchestrates service setup.

**Location**: `packages/service/lib/application.js`

**Implementation**:
```javascript
import { isKeyEnabled } from '@platformatic/foundation'
import { setupCors } from './plugins/cors.js'
import { setupGraphQL } from './plugins/graphql.js'
import { setupHealthCheck } from './plugins/health-check.js'
import { setupOpenAPI } from './plugins/openapi.js'
import { loadPlugins } from './plugins/plugins.js'

export async function platformaticService (app, capability) {
  const config = await capability.getConfig()
  const serviceConfig = config.service || {}

  // Step 1: Setup OpenAPI Documentation
  if (isKeyEnabled('openapi', serviceConfig)) {
    const openapi = serviceConfig.openapi
    await app.register(setupOpenAPI, { openapi })
  }

  // Step 2: Setup GraphQL Endpoint
  if (isKeyEnabled('graphql', serviceConfig)) {
    await app.register(setupGraphQL, serviceConfig.graphql)
  }

  // Step 3: Load User Plugins
  if (config.plugins) {
    await app.register(loadPlugins, capability.context)
  }

  // Step 4: Setup CORS
  if (isKeyEnabled('cors', config.server)) {
    await app.register(setupCors, config.server.cors)
  }

  // Step 5: Setup Health Check
  if (isKeyEnabled('healthCheck', config.server)) {
    await app.register(setupHealthCheck, config.server.healthCheck)
  }
}

// Mark as non-overridable
platformaticService[Symbol.for('skip-override')] = true
```

**What `isKeyEnabled` does**:
```javascript
// Returns true if:
// - key exists and is not false
// - key is an object (configuration)
// - key is true

isKeyEnabled('openapi', { openapi: true })  // true
isKeyEnabled('openapi', { openapi: {} })    // true
isKeyEnabled('openapi', { openapi: false }) // false
isKeyEnabled('openapi', {})                 // false
```

### 2. ServiceCapability

Extends `BaseCapability` to manage service lifecycle.

**Location**: `packages/service/lib/capability.js`

**Key Methods**:
- `init()` - Initialize service
- `start()` - Start HTTP server
- `stop()` - Stop HTTP server
- `inject()` - Test HTTP endpoints
- `getConfig()` - Get configuration
- `getUrl()` - Get service URL

**Lifecycle**:
```
new ServiceCapability()
    ↓
init() - Load config, wait for dependencies
    ↓
start() - Create Fastify app, register plugins, start server
    ↓
ready - Service accepting requests
    ↓
stop() - Graceful shutdown
```

### 3. Configuration Transformation

**Location**: `packages/service/index.js`

Transforms configuration before use:

```javascript
export async function transform (config, schema, options) {
  // Transform basic config first
  config = await basicTransform(config, schema, options)

  // Handle Docker environment
  if (config.server && (await isDocker())) {
    config.server.hostname = '0.0.0.0'
  }

  // Handle TypeScript configuration
  const typescript = config.plugins?.typescript

  if (typescript) {
    let { outDir, tsConfigFile } = typescript
    tsConfigFile ??= 'tsconfig.json'

    // Read outDir from tsconfig.json if not specified
    if (typeof outDir === 'undefined') {
      try {
        outDir = JSON.parse(
          await readFile(join(this.dirname, tsConfigFile), 'utf8')
        ).compilerOptions.outDir
      } catch {
        // No-op
      }

      outDir ||= 'dist'
    }

    // Ignore TypeScript output directory in watch mode
    config.watch.ignore ??= []
    config.watch.ignore.push(outDir + '/**/*')
  }

  return config
}
```

## Plugin System

### Plugin Loading

Platformatic automatically loads plugins from configured directories using `@fastify/autoload`.

**Configuration**:
```json
{
  "plugins": {
    "paths": [
      {
        "path": "./plugins",
        "encapsulate": false
      },
      {
        "path": "./routes",
        "encapsulate": true
      }
    ]
  }
}
```

**Simplified Configuration**:
```json
{
  "plugins": {
    "paths": ["./plugins", "./routes"]
  }
}
```

### Plugin Structure

**Basic Plugin**:
```javascript
// plugins/my-plugin.js
export default async function (app, opts) {
  app.get('/hello', async (request, reply) => {
    return { hello: 'world' }
  })
}
```

**Plugin with Options**:
```javascript
// plugins/my-plugin.js
export default async function (app, opts) {
  const { prefix = '/api' } = opts
  
  app.get(`${prefix}/hello`, async (request, reply) => {
    return { hello: 'world' }
  })
}
```

**Plugin with Decorators**:
```javascript
// plugins/decorators.js
import fp from 'fastify-plugin'

async function decoratorsPlugin (app, opts) {
  // Decorate request
  app.decorateRequest('user', null)
  
  // Decorate reply
  app.decorateReply('sendSuccess', function (data) {
    this.send({ success: true, data })
  })
  
  // Decorate app
  app.decorate('config', opts.config)
}

export default fp(decoratorsPlugin)
```

**Plugin with Hooks**:
```javascript
// plugins/auth.js
export default async function (app, opts) {
  app.addHook('onRequest', async (request, reply) => {
    const token = request.headers.authorization
    
    if (!token) {
      reply.code(401).send({ error: 'Unauthorized' })
      return
    }
    
    try {
      request.user = await verifyToken(token)
    } catch (err) {
      reply.code(401).send({ error: 'Invalid token' })
    }
  })
}
```

### Plugin Types

1. **Route Plugins** - Define HTTP routes
2. **Decorator Plugins** - Add properties/methods to Fastify instances
3. **Hook Plugins** - Add lifecycle hooks
4. **Middleware Plugins** - Add request/response processing
5. **Utility Plugins** - Add helper functions

### Plugin Encapsulation

**Encapsulated Plugin** (default):
```javascript
// Changes only affect this plugin and its children
export default async function (app, opts) {
  app.decorate('myUtil', () => {})
  // myUtil only available in this context
}
```

**Non-encapsulated Plugin**:
```javascript
import fp from 'fastify-plugin'

async function globalPlugin (app, opts) {
  app.decorate('myUtil', () => {})
  // myUtil available everywhere
}

export default fp(globalPlugin)
```

### Plugin Loading Order

1. **Core plugins** (OpenAPI, GraphQL, CORS, Health Check)
2. **User plugins** from `plugins.paths` in order
3. **Routes** loaded last

## OpenAPI Documentation

### Setup

**Package**: `@fastify/swagger` + `@scalar/fastify-api-reference`

**Location**: `packages/service/lib/plugins/openapi.js`

**Implementation**:
```javascript
async function setupOpenAPIPlugin (app, options) {
  const { openapi } = options
  
  // Merge default config with user config
  const openapiConfig = deepmerge(
    {
      exposeRoute: true,
      info: {
        title: 'Platformatic',
        description: 'This is a service built on top of Platformatic',
        version: '1.0.0'
      },
      servers: [{ url: globalThis.platformatic?.runtimeBasePath ?? '/' }]
    },
    typeof openapi === 'object' ? openapi : {}
  )
  
  // Register Swagger plugin
  const swaggerOptions = {
    exposeRoute: openapiConfig.exposeRoute,
    openapi: {
      ...openapiConfig
    },
    refResolver: {
      buildLocalReference (json, baseUri, fragment, i) {
        return json.$id || `def-${i}`
      }
    }
  }

  if (openapi.path) {
    swaggerOptions.mode = 'static'
    swaggerOptions.specification = {
      path: openapi.path
    }
  }

  await app.register(Swagger, swaggerOptions)

  // Setup Scalar UI
  const { default: scalarTheme } = await import('@platformatic/scalar-theme')
  const { default: scalarApiReference } = await import('@scalar/fastify-api-reference')

  const routePrefix = openapi.swaggerPrefix || '/documentation'

  // Serve spec file in JSON
  app.get(
    `${routePrefix}/json`,
    {
      schema: { hide: true },
      logLevel: 'warn'
    },
    async () => app.swagger()
  )
  
  // Serve spec file in YAML
  app.get(
    `${routePrefix}/yaml`,
    {
      schema: { hide: true },
      logLevel: 'warn'
    },
    async () => app.swagger({ yaml: true })
  )

  // Register Scalar API Reference UI
  app.register(scalarApiReference, {
    ...options,
    ...openapi,
    routePrefix,
    publicPath: './',
    configuration: {
      customCss: scalarTheme.theme
    }
  })
}
```

### Configuration

```json
{
  "service": {
    "openapi": {
      "enabled": true,
      "path": "/documentation",
      "swaggerPrefix": "/documentation",
      "info": {
        "title": "My API",
        "description": "API description",
        "version": "1.0.0"
      },
      "servers": [
        {
          "url": "http://localhost:3042",
          "description": "Development"
        }
      ]
    }
  }
}
```

### Route Schema

Define OpenAPI schema for routes:

```javascript
// routes/users.js
export default async function (app, opts) {
  app.get('/users', {
    schema: {
      description: 'Get all users',
      tags: ['users'],
      querystring: {
        type: 'object',
        properties: {
          limit: { type: 'integer', minimum: 1, maximum: 100 },
          offset: { type: 'integer', minimum: 0 }
        }
      },
      response: {
        200: {
          type: 'array',
          items: {
            type: 'object',
            properties: {
              id: { type: 'integer' },
              name: { type: 'string' },
              email: { type: 'string', format: 'email' }
            }
          }
        }
      }
    }
  }, async (request, reply) => {
    const { limit = 10, offset = 0 } = request.query
    return getUsers(limit, offset)
  })
}
```

### Accessing Documentation

- **UI**: `http://localhost:3042/documentation`
- **JSON**: `http://localhost:3042/documentation/json`
- **YAML**: `http://localhost:3042/documentation/yaml`

## GraphQL Support

### Setup

**Package**: `mercurius`

**Location**: `packages/service/lib/plugins/graphql.js`

**Implementation**:
```javascript
async function setupGraphQLPlugin (app, options) {
  if (typeof options !== 'object') {
    options = {}
  }

  // Merge default config with user config
  const graphqlOptions = deepmerge(
    {
      graphiql: true,
      additionalRouteOptions: {
        schema: { hide: true }
      }
    },
    options
  )

  // Register Mercurius
  app.register(mercurius, graphqlOptions)
}
```

### Configuration

```json
{
  "service": {
    "graphql": {
      "enabled": true,
      "path": "/graphql",
      "graphiql": true,
      "schema": "type Query { hello: String }"
    }
  }
}
```

### Defining Schema

**Inline Schema**:
```json
{
  "service": {
    "graphql": {
      "schema": "type Query { hello: String }"
    }
  }
}
```

**Schema File**:
```json
{
  "service": {
    "graphql": {
      "schemaPath": "./schema.graphql"
    }
  }
}
```

**Programmatic Schema**:
```javascript
// plugins/graphql-schema.js
export default async function (app, opts) {
  app.graphql.extendSchema(`
    type Query {
      hello: String
      users: [User]
    }
    
    type User {
      id: ID!
      name: String!
      email: String!
    }
  `)
  
  app.graphql.defineResolvers({
    Query: {
      hello: () => 'Hello World',
      users: async () => {
        return getUsers()
      }
    }
  })
}
```

### Accessing GraphQL

- **Endpoint**: `http://localhost:3042/graphql`
- **GraphiQL**: `http://localhost:3042/graphiql`

## Configuration

### Complete Configuration Schema

```json
{
  "$schema": "https://schemas.platformatic.dev/@platformatic/service/2.0.0.json",
  
  "server": {
    "hostname": "127.0.0.1",
    "port": 3042,
    "logger": {
      "level": "info",
      "pretty": true
    },
    "cors": {
      "origin": true,
      "credentials": true,
      "methods": ["GET", "POST", "PUT", "DELETE", "PATCH"],
      "allowedHeaders": ["Content-Type", "Authorization"]
    },
    "healthCheck": {
      "enabled": true,
      "path": "/_health",
      "interval": 5000
    },
    "backlog": 511
  },
  
  "service": {
    "openapi": {
      "enabled": true,
      "path": "/documentation",
      "swaggerPrefix": "/documentation",
      "info": {
        "title": "My API",
        "description": "API description",
        "version": "1.0.0",
        "contact": {
          "name": "API Support",
          "email": "support@example.com"
        }
      },
      "servers": [
        {
          "url": "http://localhost:3042",
          "description": "Development"
        }
      ]
    },
    "graphql": {
      "enabled": false,
      "path": "/graphql",
      "graphiql": true,
      "schema": "type Query { hello: String }"
    }
  },
  
  "plugins": {
    "paths": [
      {
        "path": "./plugins",
        "encapsulate": false,
        "maxDepth": 1
      },
      {
        "path": "./routes",
        "encapsulate": true,
        "autoHooks": true
      }
    ],
    "typescript": {
      "enabled": true,
      "tsConfigFile": "./tsconfig.json",
      "outDir": "./dist"
    }
  },
  
  "watch": {
    "enabled": true,
    "allow": ["*.js", "*.ts", "*.mjs"],
    "ignore": ["*.test.js", "dist/**", "node_modules/**"]
  },
  
  "metrics": {
    "server": "prometheus",
    "port": 9090,
    "hostname": "0.0.0.0"
  },
  
  "telemetry": {
    "serviceName": "my-service",
    "exporter": {
      "type": "otlp",
      "endpoint": "http://localhost:4318"
    }
  }
}
```

## Internal Workings

### Startup Sequence

```
1. Load Configuration
    ↓
2. Transform Configuration
    ↓
3. Create ServiceCapability
    ↓
4. Initialize Capability
    ├─→ Wait for dependencies
    └─→ Update context
    ↓
5. Start Service
    ├─→ Create Fastify instance
    ├─→ Setup telemetry
    ├─→ Setup metrics
    ├─→ Register platformaticService plugin
    │   ├─→ Setup OpenAPI
    │   ├─→ Setup GraphQL
    │   ├─→ Load user plugins
    │   ├─→ Setup CORS
    │   └─→ Setup health check
    ├─→ Start HTTP server
    └─→ Emit 'started' event
    ↓
6. Ready to Accept Requests
```

### Plugin Loading Mechanism

```javascript
// Simplified plugin loading
async function loadPlugins (app, context) {
  const config = app.platformatic.config
  
  for (const pathConfig of config.plugins.paths) {
    const { path, encapsulate, ...options } = pathConfig
    
    // Use @fastify/autoload to load plugins
    await app.register(autoload, {
      dir: join(context.root, path),
      encapsulate,
      options,
      ...options
    })
  }
}
```

### Request Processing

```
1. HTTP Request arrives
    ↓
2. Fastify routing
    ├─→ Match route
    └─→ Extract params
    ↓
3. Run onRequest hooks
    ├─→ Telemetry start
    ├─→ Metrics start
    └─→ User hooks
    ↓
4. Parse request
    ├─→ Parse body
    ├─→ Parse query
    └─→ Validate schema
    ↓
5. Run preHandler hooks
    └─→ User hooks
    ↓
6. Execute route handler
    ↓
7. Run onSend hooks
    └─→ User hooks
    ↓
8. Serialize response
    ├─→ Apply schema
    └─→ Format JSON
    ↓
9. Run onResponse hooks
    ├─→ Telemetry end
    ├─→ Metrics end
    └─→ User hooks
    ↓
10. Send HTTP Response
```

### TypeScript Support

Platformatic Service supports TypeScript out of the box:

**Configuration**:
```json
{
  "plugins": {
    "typescript": {
      "enabled": true,
      "tsConfigFile": "./tsconfig.json",
      "outDir": "./dist"
    }
  }
}
```

**Compilation**:
- Automatic compilation on startup
- Watch mode for development
- Source maps for debugging

**TypeScript Plugin**:
```typescript
// plugins/my-plugin.ts
import { FastifyInstance, FastifyPluginOptions } from 'fastify'

export default async function (
  app: FastifyInstance,
  opts: FastifyPluginOptions
) {
  app.get('/hello', async (request, reply) => {
    return { hello: 'world' }
  })
}
```

## Next Steps

- **Database Services**: See [Database Services](./06-database-services.md) for database-backed services
- **API Composition**: Check [API Composition](./07-api-composition.md) for combining services
- **Extension System**: Review [Extension System](./14-extension-system.md) for advanced plugin patterns
- **Package Interactions**: Explore [Package Interactions](./20-package-interactions.md) for how Service integrates