# Inter-Thread Communication (ITC)

Fast, type-safe communication between services in worker threads.

## Overview

**Package**: `@platformatic/itc`

Enables services to communicate without HTTP overhead.

## Architecture

```
Service A (Worker 1)
    ↓
ITC Client
    ↓
Main Thread (Message Router)
    ↓
ITC Server
    ↓
Service B (Worker 2)
```

## Usage

### Sending Requests

```javascript
import { getITC } from '@platformatic/itc'

const itc = getITC()

// Call another service
const response = await itc.send('service-b', {
  method: 'GET',
  url: '/api/users',
  headers: { 'x-custom': 'value' }
})

console.log(response.body) // Response data
```

### Receiving Requests

Services automatically receive ITC requests through their HTTP server. No special handling needed.

## ITC vs HTTP

### ITC Advantages
- **Faster** - No network overhead
- **Type-safe** - Structured messages
- **Automatic** - Built into runtime
- **Efficient** - Direct memory access

### HTTP Advantages
- **Standard** - Works everywhere
- **Debuggable** - Easy to inspect
- **External** - Works across networks

## Implementation

### Message Format

```javascript
{
  type: 'itc-request',
  messageId: 'unique-id',
  from: 'service-a',
  to: 'service-b',
  request: {
    method: 'GET',
    url: '/api/users',
    headers: {},
    body: null
  }
}
```

### Response Format

```javascript
{
  type: 'itc-response',
  messageId: 'unique-id',
  response: {
    statusCode: 200,
    headers: {},
    body: { users: [...] }
  }
}
```

---

*See [Runtime Architecture](./04-runtime-architecture.md) for ITC setup.*
