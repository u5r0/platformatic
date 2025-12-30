# Authorization System

Database authorization provides fine-grained access control for database operations.

## Overview

**Package**: `@platformatic/db-authorization`

Provides role-based access control at the entity and field level.

## Configuration

```json
{
  "authorization": {
    "adminSecret": "secret",
    "rules": [
      {
        "role": "user",
        "entity": "posts",
        "find": true,
        "save": {
          "checks": {
            "userId": "X-USER-ID"
          }
        },
        "delete": {
          "checks": {
            "userId": "X-USER-ID"
          }
        }
      },
      {
        "role": "admin",
        "entity": "posts",
        "find": true,
        "save": true,
        "delete": true
      }
    ]
  }
}
```

## Authorization Rules

### Operations
- `find` - Read access
- `save` - Create/update access
- `delete` - Delete access

### Checks
- Field equality checks
- Custom functions
- Role-based rules

## Usage

```javascript
// Request with user role
GET /posts
Headers: X-PLATFORMATIC-ROLE: user, X-USER-ID: 123

// Only returns posts where userId = 123
```

---

*See [Database Services](./06-database-services.md) for integration.*
