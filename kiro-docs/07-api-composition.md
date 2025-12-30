# API Composition

Gateway and Composer services aggregate multiple APIs into unified endpoints.

## Overview

### Composer vs Gateway
- **Composer** - Simplified API composition
- **Gateway** - Full-featured API gateway with GraphQL federation

Both extend `@platformatic/service` with additional routing capabilities.

## Architecture

```
@platformatic/composer
└── @platformatic/gateway (core implementation)
    ├── HTTP Proxy (@fastify/http-proxy)
    ├── GraphQL Composer (@platformatic/graphql-composer)
    └── OpenAPI Aggregation
```

## Configuration

```json
{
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

## Request Routing

```
Client Request
    ↓
Composer/Gateway
    ├─→ /users/* → users-service
    ├─→ /posts/* → posts-service
    └─→ /graphql → Federated GraphQL
```

## GraphQL Federation

Automatically federates GraphQL schemas from multiple services.

---

*See [Package Interactions](./20-package-interactions.md) for service communication patterns.*
