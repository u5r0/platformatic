# Frontend Integration

How frontend frameworks integrate with Watt runtime and backend services.

## Integration Pattern

### Multi-Service Application

```
Watt Runtime
├── Database Service (port 3001)
├── API Service (port 3002)
└── Next.js Frontend (port 3003)
```

### Communication

Frontend can call backend services:

**Via HTTP**:
```javascript
// In Next.js app
const response = await fetch('http://api-service/users')
const users = await response.json()
```

**Via ITC** (if in same runtime):
```javascript
import { getITC } from '@platformatic/itc'

const itc = getITC()
const response = await itc.send('api-service', {
  method: 'GET',
  url: '/users'
})
```

## Build Process

### Development
```bash
wattpm start --watch
```

Framework runs in dev mode with hot reload.

### Production
```bash
wattpm build
wattpm start
```

Framework is built and served as static/SSR.

## Base Path

Frameworks can be mounted at a base path:

```json
{
  "application": {
    "basePath": "/app"
  }
}
```

Frontend accessible at `http://localhost:3042/app`

---

*See [Runtime Architecture](./04-runtime-architecture.md) for orchestration details.*
