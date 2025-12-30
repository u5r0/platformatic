# Framework Capabilities

Framework capabilities enable running frontend frameworks alongside backend services in Watt.

## Supported Frameworks

### 1. Next.js (`@platformatic/next`)
React framework with SSR/SSG

### 2. Astro (`@platformatic/astro`)
Multi-framework static site generator

### 3. Remix (`@platformatic/remix`)
Full-stack React framework

### 4. Vite (`@platformatic/vite`)
Modern build tool for any framework

### 5. NestJS (`@platformatic/nest`)
Enterprise Node.js framework

### 6. React Router (`@platformatic/react-router`)
React routing library

### 7. TanStack (`@platformatic/tanstack`)
Modern data fetching

### 8. Node.js (`@platformatic/node`)
Generic Node.js applications

## Architecture

All framework integrations extend `@platformatic/basic`:

```
Framework Integration
    ↓
@platformatic/node (if applicable)
    ↓
@platformatic/basic
    ↓
@platformatic/foundation
```

## How It Works

### Build Phase
1. Framework builds application
2. Output placed in dist/build directory
3. Watt prepares to serve

### Runtime Phase
1. Watt starts framework server
2. Proxies requests to framework
3. Handles static assets

## Configuration Example

```json
{
  "$schema": "https://schemas.platformatic.dev/@platformatic/next/2.0.0.json",
  "application": {
    "basePath": "/app"
  },
  "server": {
    "hostname": "0.0.0.0",
    "port": 0
  }
}
```

---

*See [Frontend Integration](./11-frontend-integration.md) for detailed patterns.*
