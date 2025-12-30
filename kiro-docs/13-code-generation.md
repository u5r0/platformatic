# Code Generation

Platformatic auto-generates TypeScript types, client SDKs, and project scaffolding.

## Type Generation

### Database Types

Auto-generated from database schema:

```bash
wattpm types
```

**Output**:
```typescript
// types/User.ts
export interface User {
  id: number
  name: string
  email: string
  createdAt: Date
}

// types/index.ts
export * from './User'
export * from './Post'
```

### Configuration Types

Auto-generated from JSON Schema:

```bash
npm run gen-types
```

Uses `json-schema-to-typescript` to create `config.d.ts`.

## Client SDK Generation

Generate TypeScript client for APIs:

```bash
wattpm client generate
```

**Output**:
```typescript
import { createClient } from './client'

const client = createClient({
  baseUrl: 'http://localhost:3042'
})

const users = await client.users.list()
const user = await client.users.get(1)
```

## Project Scaffolding

### Generators Package

**Package**: `@platformatic/generators`

Provides project templates:
- Database service
- HTTP service
- Next.js application
- Full-stack application

### Usage

```bash
wattpm create my-app
# Select template
# Configure options
# Generate project
```

---

*See [Development Workflow](./18-development-workflow.md) for usage.*
