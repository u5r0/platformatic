# SQL Layer

The SQL Layer provides database abstraction, ORM, and automatic API generation.

## Components

### 1. SQL Mapper
**Package**: `@platformatic/sql-mapper`
**Purpose**: ORM and database abstraction

```javascript
const mapper = await connect({
  connectionString: 'postgres://localhost/mydb'
})

// CRUD operations
const users = await mapper.entities.user.find({ where: { active: true } })
const user = await mapper.entities.user.save({ fields: { name: 'Alice' } })
```

### 2. SQL GraphQL
**Package**: `@platformatic/sql-graphql`
**Purpose**: Auto-generate GraphQL schema from database

**Features**:
- Queries for all tables
- Mutations (create, update, delete)
- Relationships
- Filtering and pagination

### 3. SQL OpenAPI
**Package**: `@platformatic/sql-openapi`
**Purpose**: Auto-generate REST API from database

**Features**:
- CRUD endpoints for all tables
- OpenAPI 3.0 specification
- Relationship endpoints
- Filtering and sorting

### 4. SQL Events
**Package**: `@platformatic/sql-events`
**Purpose**: Database change events

```javascript
app.platformatic.addEntityHooks('user', {
  async save (original, { input, ctx }) {
    console.log('User saved:', input)
  }
})
```

## Database Support

- PostgreSQL
- MySQL
- MariaDB
- SQLite
- CockroachDB
- MS SQL Server

All via Knex.js query builder.

---

*See [Database Services](./06-database-services.md) for usage examples.*
