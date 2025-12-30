# Extension System

Platformatic's plugin architecture enables extending functionality.

## Plugin Types

### 1. Fastify Plugins

Standard Fastify plugins:

```javascript
// plugins/my-plugin.js
export default async function (app, opts) {
  app.get('/custom', async (request, reply) => {
    return { message: 'Custom endpoint' }
  })
}
```

### 2. Database Hooks

Entity lifecycle hooks:

```javascript
app.platformatic.addEntityHooks('user', {
  async save (original, { input, ctx }) {
    // Before save
    input.updatedAt = new Date()
    return input
  },
  async after (original, { result, ctx }) {
    // After save
    console.log('User saved:', result)
  }
})
```

### 3. Authorization Hooks

Custom authorization logic:

```javascript
app.platformatic.addAuthorizationHook(async (request, reply) => {
  const token = request.headers.authorization
  const user = await verifyToken(token)
  request.user = user
})
```

## Plugin Loading

### Auto-load

```json
{
  "plugins": {
    "paths": ["./plugins", "./routes"]
  }
}
```

### Manual Registration

```javascript
import myPlugin from './plugins/my-plugin.js'

app.register(myPlugin, { options })
```

## Plugin Context

Plugins have access to:
- `app.platformatic` - Platformatic context
- `app.platformatic.entities` - Database entities
- `app.platformatic.db` - Database connection
- `app.log` - Logger

---

*See [Service Layer](./05-service-layer.md) for plugin system details.*
