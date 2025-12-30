# Database Services

The Database Service (`@platformatic/db`) provides auto-generated REST and GraphQL APIs from SQL database schemas, with built-in authorization, migrations, and comprehensive data management capabilities.

## Table of Contents
- [Overview](#overview)
- [Architecture](#architecture)
- [Core Components](#core-components)
- [SQL Mapper (ORM)](#sql-mapper-orm)
- [API Generation](#api-generation)
- [Database Operations](#database-operations)
- [Migrations](#migrations)
- [Authorization](#authorization)
- [Configuration](#configuration)
- [Internal Workings](#internal-workings)

## Overview

### What is a Database Service?

A Platformatic DB service is a complete database-backed API server that automatically generates:

- **REST APIs** - Full CRUD operations with filtering, sorting, pagination
- **GraphQL APIs** - Complete schema with queries, mutations, and subscriptions
- **Database Migrations** - Version-controlled schema changes
- **Authorization Rules** - Fine-grained access control at entity and field level
- **Type Definitions** - Auto-generated TypeScript types
- **API Documentation** - OpenAPI/Swagger documentation
- **Relationship Handling** - Automatic foreign key resolution

### Supported Databases

- **PostgreSQL** - Full support including schemas, arrays, JSON
- **MySQL** - Full support for MySQL 5.7+
- **MariaDB** - Full compatibility
- **SQLite** - Perfect for development and testing
- **CockroachDB** - Distributed SQL database
- **MS SQL Server** - Enterprise database support

All database operations are handled through Knex.js query builder, providing a consistent interface across all database types.

## Architecture

### Package Structure

```
@platformatic/db (Main Package)
├── @platformatic/db-core (Core Database Logic)
│   ├── @platformatic/sql-mapper (ORM Layer)
│   ├── @platformatic/sql-graphql (GraphQL Generation)
│   ├── @platformatic/sql-openapi (REST Generation)
│   └── @platformatic/sql-events (Event System)
├── @platformatic/db-authorization (Access Control)
├── @platformatic/sql-json-schema-mapper (Schema Mapping)
└── @platformatic/service (HTTP Server Base)
```

### Component Dependencies

```
@platformatic/db
├── Dependencies:
│   ├── @platformatic/db-core
│   │   ├── @platformatic/sql-mapper (ORM)
│   │   ├── @platformatic/sql-graphql
│   │   ├── @platformatic/sql-openapi
│   │   └── @platformatic/sql-events
│   ├── @platformatic/db-authorization
│   ├── @platformatic/sql-json-schema-mapper
│   └── @platformatic/service
│       ├── @platformatic/basic
│       └── @platformatic/foundation
└── External Dependencies:
    ├── fastify (HTTP server)
    ├── mercurius (GraphQL)
    ├── knex (Query builder)
    └── Various database drivers
```

### Request Flow

```
HTTP Request (REST or GraphQL)
    ↓
Fastify Server (@platformatic/service)
    ↓
Telemetry & Metrics Middleware
    ↓
Authorization Check (@platformatic/db-authorization)
    ↓
API Layer (@platformatic/sql-openapi or @platformatic/sql-graphql)
    ↓
Entity Hooks (Before)
    ↓
SQL Mapper (@platformatic/sql-mapper)
    ↓
Query Builder (Knex)
    ↓
Database Driver (pg, mysql2, sqlite3, etc.)
    ↓
Database
    ↓
Entity Hooks (After)
    ↓
Response Formatting
    ↓
HTTP Response
```

## Core Components

### 1. platformaticDatabase Plugin

The main Fastify plugin that orchestrates the database service.

**Location**: `packages/db/lib/application.js`

**Initialization Flow**:
```javascript
export async function platformaticDatabase (app, capability) {
  const config = await capability.getConfig(true)

  // Step 1: Load Schema Lock (Performance Optimization)
  // Schema lock caches database schema to avoid repeated introspection
  let createSchemaLock = false
  await loadSchemaLock()

  // Step 2: Run Migrations (if auto-apply enabled)
  if (config.migrations && config.migrations.autoApply === true && !app.restarted) {
    app.log.debug({ migrations: config.migrations }, 'running migrations')
    
    const migrationsApplied = await applyMigrations(app.log, config)
    if (migrationsApplied) {
      // Reload schema lock after migrations
      await updateSchemaLock(app.log, config)
      await loadSchemaLock()
    }

    // Step 3: Generate Types (if auto-generate enabled)
    if (config.types && config.types.autogenerate === true) {
      app.log.debug({ types: config.types }, 'generating types')
      await generateTypes({ logger: app.log, config })
    }
  }

  // Step 4: Setup Custom Health Check
  if (isKeyEnabled('healthCheck', config.server)) {
    const serverConfig = config.server
    if (typeof serverConfig.healthCheck !== 'object') {
      serverConfig.healthCheck = {}
    }
    serverConfig.healthCheck.fn = healthCheck
    await capability.updateContext({ serverConfig })
  }

  // Step 5: Create Schema Lock File
  if (createSchemaLock) {
    try {
      const path = locateSchemaLock(config)
      await writeFile(path, JSON.stringify(app.platformatic.dbschema, null, 2))
      app.log.info({ path }, 'created schema lock')
    } catch (err) {
      app.log.trace({ err }, 'unable to save schema lock')
    }
  }

  // Step 6: Register DB Core (Main Database Functionality)
  await app.register(core, config.db)

  // Step 7: Register Authorization (if configured)
  if (config.authorization) {
    await app.register(auth, config.authorization)
  }

  // Step 8: Register Service Features (OpenAPI, GraphQL, CORS, etc.)
  await platformaticService(app, capability)

  // Step 9: Warn if No Tables Found
  if (Object.keys(app.platformatic.entities).length === 0) {
    app.log.warn(
      'No tables found in the database. Are you connected to the right database? ' +
      'Did you forget to run your migrations?'
    )
  }

  // Step 10: Register Root Route (if not already defined)
  if (!app.hasRoute({ url: '/', method: 'GET' }) && 
      !app.hasRoute({ url: '/*', method: 'GET' })) {
    await app.register(root, config)
  }
}
```

**Health Check Implementation**:
```javascript
async function healthCheck (app) {
  const { db, sql } = app.platformatic
  try {
    await db.query(sql`SELECT 1`)
    return true
  } catch (err) {
    app.log.warn({ err }, 'Healthcheck failed')
    return false
  }
}
```

### 2. DB Core Plugin

**Package**: `@platformatic/db-core`

Provides the core database functionality by integrating:
- SQL Mapper (ORM)
- GraphQL API generation
- REST API generation
- Event system

**Registration**:
```javascript
await app.register(core, config.db)
```

**What it does**:
1. Connects to database via SQL Mapper
2. Introspects database schema
3. Creates entity objects for each table
4. Registers GraphQL schema (if enabled)
5. Registers REST endpoints (if enabled)
6. Sets up event hooks

### 3. Configuration Transformation

**Location**: `packages/db/lib/config.js`

Transforms and validates configuration before use:

```javascript
export async function transform (config) {
  // Transform service config first
  config = await serviceTransform(config)

  // Handle SQLite path resolution
  if (config.db && 
      config.db.connectionString.indexOf('sqlite') === 0 &&
      config.db.connectionString !== 'sqlite://:memory:') {
    const originalSqlitePath = config.db.connectionString.replace('sqlite://', '')
    const sqliteFullPath = resolvePath(config[kMetadata].root, originalSqlitePath)
    config.db.connectionString = 'sqlite://' + sqliteFullPath
  }

  // Load GraphQL schema from file if specified
  if (config.db.graphql?.schemaPath) {
    config.db.graphql.schema = await readFile(config.db.graphql.schemaPath, 'utf8')
  }

  // Setup migrations table name
  const arePostgresqlSchemaDefined =
    config.db?.connectionString.indexOf('postgres') === 0 && 
    config.db?.schema?.length > 0
  const migrationsTableName = arePostgresqlSchemaDefined 
    ? 'public.versions' 
    : 'versions'

  if (config.migrations) {
    config.migrations.table = config.migrations.table || migrationsTableName
  }

  // Ignore migrations table in API generation
  if (config.migrations && config.db) {
    config.db.ignore = config.db.ignore || {}
    config.db.ignore = Object.assign(
      {},
      {
        [config.migrations.table || migrationsTableName]: true
      },
      config.db.ignore
    )
  }

  // Handle autogenerate flag
  if (config.types?.autogenerate === 'true') {
    config.types.autogenerate = true
  }

  return config
}
```

## SQL Mapper (ORM)

### Overview

**Package**: `@platformatic/sql-mapper`

The SQL Mapper is Platformatic's ORM layer that provides:
- Database connection management
- Schema introspection
- Entity management
- Query building
- Relationship handling
- Transaction support
- Caching

### Connection

```javascript
import { connect } from '@platformatic/sql-mapper'

const mapper = await connect({
  connectionString: 'postgres://user:pass@localhost/mydb',
  log: logger,
  // Optional: connection pool settings
  poolSize: 10,
  // Optional: enable query logging
  onQuery: (query) => console.log(query)
})
```

### Entity API

Once connected, the mapper provides entity objects for each table:

```javascript
// Access entity
const userEntity = mapper.entities.user

// Find operations
const users = await userEntity.find({
  where: {
    active: { eq: true },
    age: { gte: 18 }
  },
  fields: ['id', 'name', 'email'],
  orderBy: [{ field: 'createdAt', direction: 'DESC' }],
  limit: 10,
  offset: 0
})

// Find one
const user = await userEntity.find({
  where: { id: { eq: 1 } }
})

// Save (insert or update)
const newUser = await userEntity.save({
  fields: {
    name: 'Alice',
    email: 'alice@example.com',
    active: true
  }
})

// Update
const updatedUser = await userEntity.save({
  fields: {
    id: 1,
    name: 'Alice Updated'
  }
})

// Delete
await userEntity.delete({
  where: { id: { eq: 1 } }
})

// Count
const count = await userEntity.count({
  where: { active: { eq: true } }
})
```

### Relationships

The SQL Mapper automatically handles foreign key relationships:

```javascript
// One-to-many: Get user with posts
const userWithPosts = await mapper.entities.user.find({
  where: { id: { eq: 1 } },
  include: ['posts']
})

// Result:
// {
//   id: 1,
//   name: 'Alice',
//   posts: [
//     { id: 1, title: 'Post 1', userId: 1 },
//     { id: 2, title: 'Post 2', userId: 1 }
//   ]
// }

// Many-to-one: Get post with user
const postWithUser = await mapper.entities.post.find({
  where: { id: { eq: 1 } },
  include: ['user']
})

// Many-to-many (via junction table)
const userWithRoles = await mapper.entities.user.find({
  where: { id: { eq: 1 } },
  include: ['roles']
})
```

### Transactions

```javascript
const tx = await mapper.db.tx()

try {
  await mapper.entities.user.save({
    tx,
    fields: { name: 'Alice' }
  })
  
  await mapper.entities.post.save({
    tx,
    fields: { title: 'Post', userId: 1 }
  })
  
  await tx.commit()
} catch (err) {
  await tx.rollback()
  throw err
}
```

### Query Operators

The SQL Mapper supports various query operators:

```javascript
{
  where: {
    // Equality
    name: { eq: 'Alice' },
    
    // Inequality
    age: { neq: 18 },
    
    // Comparison
    age: { gt: 18, lt: 65 },
    age: { gte: 18, lte: 65 },
    
    // Pattern matching
    name: { like: '%alice%' },
    email: { ilike: '%@example.com' }, // case-insensitive
    
    // In/Not In
    status: { in: ['active', 'pending'] },
    role: { nin: ['admin', 'superuser'] },
    
    // Null checks
    deletedAt: { isNull: true },
    email: { isNotNull: true },
    
    // Logical operators
    or: [
      { age: { gte: 18 } },
      { verified: { eq: true } }
    ],
    and: [
      { active: { eq: true } },
      { email: { isNotNull: true } }
    ]
  }
}
```

## API Generation

### REST API Generation

**Package**: `@platformatic/sql-openapi`

Automatically generates REST endpoints for each table:

**Generated Endpoints**:
```
GET    /users              # List users (with filtering, sorting, pagination)
GET    /users/:id          # Get single user
POST   /users              # Create user
PUT    /users/:id          # Update user (full)
PATCH  /users/:id          # Update user (partial)
DELETE /users/:id          # Delete user
GET    /users/:id/posts    # Get user's posts (relationship)
```

**Query Parameters**:
```
GET /users?where[active]=true&limit=10&offset=0&orderBy=createdAt:DESC&fields=id,name,email
```

**Example Request**:
```bash
curl -X POST http://localhost:3042/users \
  -H "Content-Type: application/json" \
  -d '{"name": "Alice", "email": "alice@example.com"}'
```

**Example Response**:
```json
{
  "id": 1,
  "name": "Alice",
  "email": "alice@example.com",
  "createdAt": "2024-01-01T00:00:00.000Z",
  "updatedAt": "2024-01-01T00:00:00.000Z"
}
```

### GraphQL API Generation

**Package**: `@platformatic/sql-graphql`

Automatically generates GraphQL schema from database:

**Generated Schema**:
```graphql
type User {
  id: ID!
  name: String!
  email: String!
  active: Boolean
  createdAt: DateTime!
  updatedAt: DateTime!
  posts: [Post]
}

type Post {
  id: ID!
  title: String!
  content: String
  userId: ID!
  user: User
  createdAt: DateTime!
}

type Query {
  getUser(id: ID!): User
  users(
    limit: Int
    offset: Int
    orderBy: [UserOrderByInput]
    where: UserWhereInput
  ): [User]
  
  getPost(id: ID!): Post
  posts(
    limit: Int
    offset: Int
    orderBy: [PostOrderByInput]
    where: PostWhereInput
  ): [Post]
}

type Mutation {
  saveUser(input: UserInput!): User
  deleteUser(id: ID!): User
  
  savePost(input: PostInput!): Post
  deletePost(id: ID!): Post
}

input UserInput {
  id: ID
  name: String
  email: String
  active: Boolean
}

input UserWhereInput {
  id: IDFilter
  name: StringFilter
  email: StringFilter
  active: BooleanFilter
}

input StringFilter {
  eq: String
  neq: String
  like: String
  in: [String]
}
```

**Example Query**:
```graphql
query {
  users(
    where: { active: { eq: true } }
    limit: 10
    orderBy: [{ field: createdAt, direction: DESC }]
  ) {
    id
    name
    email
    posts {
      id
      title
    }
  }
}
```

**Example Mutation**:
```graphql
mutation {
  saveUser(input: {
    name: "Alice"
    email: "alice@example.com"
    active: true
  }) {
    id
    name
    email
  }
}
```

## Database Operations

### Schema Introspection

The SQL Mapper automatically introspects the database schema on startup:

1. **Connect to database**
2. **Query system tables** to get table definitions
3. **Identify primary keys** and foreign keys
4. **Map column types** to JavaScript types
5. **Create entity objects** for each table
6. **Build relationship graph** from foreign keys

### Schema Lock

**Purpose**: Cache database schema to improve startup performance

**How it works**:
1. On first run, introspect database and save schema to `db.schema.lock`
2. On subsequent runs, load schema from lock file
3. Skip introspection if schema hasn't changed
4. Regenerate lock file after migrations

**Configuration**:
```json
{
  "db": {
    "schemalock": true
  }
}
```

### Type Mapping

Database types are mapped to JavaScript/TypeScript types:

| Database Type | JavaScript Type | TypeScript Type |
|--------------|-----------------|-----------------|
| INTEGER, BIGINT | Number | number |
| VARCHAR, TEXT | String | string |
| BOOLEAN | Boolean | boolean |
| DATE, TIMESTAMP | Date | Date |
| JSON, JSONB | Object | any |
| ARRAY | Array | any[] |
| UUID | String | string |

## Migrations

### Overview

Platformatic DB uses **postgrator** for PostgreSQL/MySQL and **semgrator** for SQLite to manage database migrations.

### Migration Files

Migrations are SQL files with version numbers:

```
migrations/
├── 001.do.create-users.sql
├── 001.undo.create-users.sql
├── 002.do.create-posts.sql
├── 002.undo.create-posts.sql
└── 003.do.add-indexes.sql
```

**Naming Convention**:
- `{version}.do.{description}.sql` - Forward migration
- `{version}.undo.{description}.sql` - Rollback migration (optional)

**Example Migration** (`001.do.create-users.sql`):
```sql
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  email VARCHAR(255) UNIQUE NOT NULL,
  active BOOLEAN DEFAULT true,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_active ON users(active);
```

**Example Rollback** (`001.undo.create-users.sql`):
```sql
DROP TABLE IF EXISTS users;
```

### Running Migrations

**Auto-apply on startup**:
```json
{
  "migrations": {
    "dir": "./migrations",
    "autoApply": true
  }
}
```

**Manual via CLI**:
```bash
wattpm db migrations apply
```

**Rollback**:
```bash
wattpm db migrations rollback
```

### Migration Configuration

```json
{
  "migrations": {
    "dir": "./migrations",
    "autoApply": true,
    "table": "versions",
    "validateChecksums": true
  }
}
```

## Authorization

See [Authorization System](./09-authorization-system.md) for detailed documentation.

## Configuration

### Complete Configuration Schema

```json
{
  "$schema": "https://schemas.platformatic.dev/@platformatic/db/2.0.0.json",
  
  "server": {
    "hostname": "127.0.0.1",
    "port": 3042,
    "logger": {
      "level": "info",
      "pretty": true
    },
    "cors": {
      "origin": true,
      "credentials": true
    },
    "healthCheck": {
      "enabled": true,
      "path": "/_health",
      "interval": 5000
    }
  },
  
  "db": {
    "connectionString": "{DATABASE_URL}",
    "poolSize": 10,
    "schema": ["public"],
    "ignore": {
      "versions": true
    },
    "schemalock": true,
    "graphql": {
      "enabled": true,
      "path": "/graphql",
      "subscriptions": true,
      "playground": true
    },
    "openapi": {
      "enabled": true,
      "path": "/documentation",
      "prefix": "/api",
      "ignoreRoutes": []
    }
  },
  
  "migrations": {
    "dir": "./migrations",
    "autoApply": true,
    "table": "versions",
    "validateChecksums": true
  },
  
  "types": {
    "autogenerate": true,
    "outputDir": "./types"
  },
  
  "authorization": {
    "adminSecret": "{ADMIN_SECRET}",
    "rules": []
  },
  
  "plugins": {
    "paths": ["./plugins"]
  },
  
  "watch": {
    "enabled": true,
    "ignore": ["*.test.js", "docs/**"]
  }
}
```

## Internal Workings

### Startup Sequence

```
1. Load Configuration
    ↓
2. Transform Configuration (resolve paths, etc.)
    ↓
3. Load Schema Lock (if exists)
    ↓
4. Run Migrations (if autoApply)
    ↓
5. Update Schema Lock (if migrations ran)
    ↓
6. Generate Types (if autogenerate)
    ↓
7. Connect to Database (SQL Mapper)
    ↓
8. Introspect Schema (if no schema lock)
    ↓
9. Create Entity Objects
    ↓
10. Register GraphQL Schema (if enabled)
    ↓
11. Register REST Endpoints (if enabled)
    ↓
12. Register Authorization (if configured)
    ↓
13. Register Service Features (CORS, health check, etc.)
    ↓
14. Start HTTP Server
    ↓
15. Ready to Accept Requests
```

### Request Processing

**REST Request**:
```
1. HTTP Request arrives
    ↓
2. Fastify routing
    ↓
3. Authorization check
    ↓
4. Parse query parameters
    ↓
5. Build SQL query via Mapper
    ↓
6. Execute query
    ↓
7. Format response
    ↓
8. Return JSON
```

**GraphQL Request**:
```
1. GraphQL request arrives
    ↓
2. Parse GraphQL query
    ↓
3. Validate against schema
    ↓
4. Authorization check
    ↓
5. Resolve fields
    ↓
6. Execute SQL queries (via Mapper)
    ↓
7. Assemble response
    ↓
8. Return JSON
```

### Caching

The SQL Mapper includes built-in caching:

```javascript
// Enable caching
const mapper = await connect({
  connectionString: 'postgres://localhost/mydb',
  cache: {
    enabled: true,
    ttl: 60000, // 1 minute
    max: 1000   // max entries
  }
})
```

**What gets cached**:
- Schema introspection results
- Entity metadata
- Query results (optional)

### Performance Optimizations

1. **Schema Lock** - Avoid repeated schema introspection
2. **Connection Pooling** - Reuse database connections
3. **Query Caching** - Cache frequently accessed data
4. **Prepared Statements** - Reuse query plans
5. **Batch Operations** - Combine multiple operations
6. **Lazy Loading** - Load relationships on demand

## Next Steps

- **SQL Layer**: See [SQL Layer](./08-sql-layer.md) for detailed SQL Mapper documentation
- **Authorization**: Check [Authorization System](./09-authorization-system.md) for access control
- **API Composition**: Review [API Composition](./07-api-composition.md) for combining multiple databases
- **Package Interactions**: Explore [Package Interactions](./20-package-interactions.md) for how DB integrates with other packages
