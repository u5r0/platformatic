# Testing Strategy

Testing patterns and best practices for Platformatic applications.

## Test Framework

Platformatic uses Node.js built-in test runner:

```javascript
import { test } from 'node:test'
import assert from 'node:assert'
```

## Testing Patterns

### Service Testing

```javascript
import { test } from 'node:test'
import { buildServer } from '@platformatic/service'

test('GET /hello', async (t) => {
  const app = await buildServer({
    server: { hostname: '127.0.0.1', port: 0 }
  })
  
  t.after(async () => {
    await app.close()
  })
  
  const response = await app.inject({
    method: 'GET',
    url: '/hello'
  })
  
  assert.strictEqual(response.statusCode, 200)
})
```

### Database Testing

```javascript
test('database operations', async (t) => {
  const app = await buildDB({
    db: {
      connectionString: 'sqlite://./test.db'
    }
  })
  
  t.after(async () => {
    await app.close()
  })
  
  const response = await app.inject({
    method: 'POST',
    url: '/api/users',
    payload: { name: 'Test' }
  })
  
  assert.strictEqual(response.statusCode, 201)
})
```

### Runtime Testing

```javascript
test('multi-service runtime', async (t) => {
  const runtime = await buildRuntime({
    services: [
      { id: 'db', path: './services/db' },
      { id: 'api', path: './services/api' }
    ]
  })
  
  t.after(async () => {
    await runtime.close()
  })
  
  await runtime.start()
  assert.strictEqual(runtime.services.length, 2)
})
```

## Test Utilities

### Fastify Inject

Test HTTP endpoints without starting server:

```javascript
const response = await app.inject({
  method: 'POST',
  url: '/api/users',
  headers: { 'content-type': 'application/json' },
  payload: { name: 'Alice' }
})
```

### Test Databases

Use SQLite for fast tests:

```javascript
{
  db: {
    connectionString: 'sqlite://./test.db'
  }
}
```

## Running Tests

```bash
# All tests
pnpm test

# Specific package
cd packages/service
npm test

# With coverage
npm test -- --coverage
```

---

*See [Development Workflow](./18-development-workflow.md) for testing workflow.*
