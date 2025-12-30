# Monorepo Structure

Platformatic is organized as a monorepo using pnpm workspaces, containing 35+ packages that work together to provide the complete Node.js application server platform.

## Table of Contents
- [Workspace Organization](#workspace-organization)
- [Core Packages](#core-packages)
- [Package Categories](#package-categories)
- [Package Dependencies](#package-dependencies)
- [Build System](#build-system)
- [Development Workflow](#development-workflow)

## Workspace Organization

### pnpm Workspace Configuration
```yaml
# pnpm-workspace.yaml
packages:
  - 'packages/*'
```

### Version Management
All packages share the same version number (`3.29.1`) managed at the root level. The `sync-version.sh` script ensures version consistency across all packages.

## Core Packages

### 1. CLI Package
**Location**: `packages/cli/`
**Package Name**: `@platformatic/cli`
**Purpose**: Main Platformatic CLI

**Commands**:
- `platformatic` / `plt` - Main CLI entry point
- Database migrations
- Service management
- Configuration validation

### 2. Wattpm Package
**Location**: `packages/wattpm/`
**Package Name**: `wattpm`
**Purpose**: Watt application server CLI

**Commands**:
- `wattpm` / `watt` - Watt CLI entry point
- `create` - Project scaffolding
- `start` - Start applications
- `build` - Build applications
- `types` - Generate TypeScript types

**Dependencies**:
```json
{
  "dependencies": {
    "@platformatic/control": "workspace:*",
    "@platformatic/foundation": "workspace:*",
    "@platformatic/runtime": "workspace:*"
  }
}
```

### 3. Runtime Package
**Location**: `packages/runtime/`
**Package Name**: `@platformatic/runtime`
**Purpose**: Application orchestration and multi-service management

**Features**:
- Multi-service orchestration
- Worker thread management
- Inter-service communication
- Unified configuration
- Health checks

### 4. Service Package
**Location**: `packages/service/`
**Package Name**: `@platformatic/service`
**Purpose**: HTTP service framework based on Fastify

**Features**:
- Fastify-based HTTP server
- Plugin system
- OpenAPI documentation
- Configuration management
- Type generation

### 5. DB Package
**Location**: `packages/db/`
**Package Name**: `@platformatic/db`
**Purpose**: Database service with auto-generated APIs

**Features**:
- Auto-generated REST APIs
- Auto-generated GraphQL APIs
- Database migrations
- Seed data management
- Authorization rules

**Dependencies**:
```json
{
  "dependencies": {
    "@platformatic/db-core": "workspace:*",
    "@platformatic/db-authorization": "workspace:*",
    "@platformatic/sql-mapper": "workspace:*",
    "@platformatic/sql-graphql": "workspace:*",
    "@platformatic/sql-openapi": "workspace:*"
  }
}
```

## Package Categories

### Core Infrastructure (8 packages)
- **foundation** - Base abstractions and utilities
- **globals** - Shared global configurations
- **itc** - Inter-thread communication
- **runtime** - Application orchestration
- **control** - Runtime management and control plane
- **metrics** - Metrics collection (Prometheus)
- **telemetry** - Distributed tracing (OpenTelemetry)
- **wattpm-pprof-capture** - Performance profiling

### Data & Database (8 packages)
- **db-core** - Database service core
- **db** - Database service implementation
- **db-authorization** - Authorization rules engine
- **sql-mapper** - SQL to object mapping (ORM)
- **sql-json-schema-mapper** - JSON Schema from SQL
- **sql-graphql** - GraphQL API generation
- **sql-openapi** - REST API generation
- **sql-events** - Database event handling

### Services & APIs (4 packages)
- **service** - HTTP service framework
- **basic** - Basic service template
- **composer** - API composition
- **gateway** - API gateway functionality

### Framework Integrations (7 packages)
- **next** - Next.js integration
- **astro** - Astro integration
- **remix** - Remix integration
- **vite** - Vite integration
- **nest** - NestJS integration
- **react-router** - React Router integration
- **tanstack** - TanStack integration
- **node** - Generic Node.js integration

### Developer Tools (8 packages)
- **cli** - Main CLI (`platformatic`/`plt`)
- **wattpm** - Watt CLI (`wattpm`/`watt`)
- **create-platformatic** - Project creator (legacy)
- **create-wattpm** - Watt project creator
- **generators** - Code generators
- **wattpm-utils** - Utility functions
- **scalar-theme** - API documentation theme
- **node** - Node.js integration utilities

## Package Dependencies

### Dependency Graph
```
wattpm (CLI)
├── @platformatic/runtime
│   ├── @platformatic/foundation
│   ├── @platformatic/itc
│   ├── @platformatic/control
│   └── @platformatic/telemetry
├── @platformatic/control
└── @platformatic/foundation

@platformatic/db
├── @platformatic/db-core
│   ├── @platformatic/sql-mapper
│   └── @platformatic/foundation
├── @platformatic/db-authorization
├── @platformatic/sql-graphql
│   └── @platformatic/sql-mapper
├── @platformatic/sql-openapi
│   └── @platformatic/sql-mapper
└── @platformatic/service
    └── @platformatic/foundation

@platformatic/service
├── @platformatic/foundation
└── fastify

Framework Integrations (next, astro, remix, vite, nest)
├── @platformatic/basic
│   └── @platformatic/service
├── @platformatic/foundation
└── @platformatic/node
```

### Workspace Protocol
Packages reference each other using `workspace:*`:
```json
{
  "dependencies": {
    "@platformatic/foundation": "workspace:*",
    "@platformatic/runtime": "workspace:*"
  }
}
```

During publishing, pnpm replaces `workspace:*` with the actual version number.

## Build System

### Build Configuration

#### Root Package Scripts
```json
{
  "scripts": {
    "test": "pnpm -r --workspace-concurrency=1 --if-present test",
    "build": "pnpm -r --workspace-concurrency=1 run --if-present build",
    "lint": "pnpm -r --workspace-concurrency=1 --if-present lint",
    "gen-schema": "pnpm -r --workspace-concurrency=1 run --if-present gen-schema",
    "gen-types": "pnpm -r --workspace-concurrency=1 run --if-present gen-types",
    "clean": "rm -rf node_modules && rm -rf packages/*/node_modules",
    "cleanall": "rm pnpm-lock.yaml && rm -rf node_modules && rm -rf packages/*/node_modules",
    "global-links": "cd packages/cli && pnpm link --global && cd ../wattpm && pnpm link --global"
  }
}
```

### Build Tools

#### TypeScript Compilation
Most packages use TypeScript with `tsc` for compilation:
```json
{
  "scripts": {
    "build": "tsc",
    "dev": "tsc --watch"
  }
}
```

#### Schema Generation
Packages with configuration schemas generate JSON Schema files:
```bash
pnpm gen-schema
```

#### Type Generation
Packages generate TypeScript types for APIs:
```bash
pnpm gen-types
```

### Build Order
1. **Foundation packages** (`foundation`, `globals`, `itc`)
2. **Core packages** (`sql-mapper`, `db-core`, `service`)
3. **Service packages** (`db`, `composer`, `gateway`)
4. **Framework integrations** (`next`, `astro`, `remix`, etc.)
5. **CLI packages** (`cli`, `wattpm`)

## Development Workflow

### Local Development Setup

#### 1. Install Dependencies
```bash
# Install pnpm globally
npm install -g pnpm

# Install all dependencies
pnpm install
```

#### 2. Build All Packages
```bash
# Build all packages in dependency order
pnpm build
```

#### 3. Link CLI Tools Globally
```bash
# Link platformatic and wattpm commands
pnpm global-links

# Verify
platformatic --version
wattpm --version
```

#### 4. Start Development
```bash
# Terminal 1: Watch mode for a package
cd packages/service
pnpm dev

# Terminal 2: Run tests
pnpm test
```

### Package Development

#### Working on a Single Package
```bash
# Navigate to package
cd packages/<package-name>

# Watch mode for development
pnpm dev

# Run tests
pnpm test

# Build
pnpm build
```

#### Adding a New Package
```bash
# Create package directory
mkdir packages/my-package

# Initialize package.json
cd packages/my-package
pnpm init

# Add workspace dependencies
pnpm add @platformatic/foundation --workspace
```

### Testing Strategy

#### Unit Tests
```bash
# Run all tests
pnpm test

# Run tests for specific package
cd packages/<package-name>
pnpm test

# Run with coverage
pnpm test --coverage
```

#### Integration Tests
Many packages include integration tests that:
- Start actual services
- Use real databases (via Docker)
- Test end-to-end flows

#### Test Tools
- **tap** - Test Anything Protocol runner
- **Docker** - For database tests
- **Fastify inject** - HTTP testing

### Code Quality

#### Linting
```bash
# Lint all packages
pnpm lint

# Lint only updated packages
pnpm lint:updated-only
```

#### Configuration Files
- `.eslintrc.json` - ESLint configuration (neostandard)
- `.prettierrc` - Prettier configuration
- `tsconfig.json` - TypeScript configuration

### Version Management

#### Sync Versions
```bash
# Sync version across all packages
./scripts/sync-version.sh
```

#### Publishing
```bash
# Build all packages
pnpm build

# Publish to npm
pnpm -r publish --access=public
```

### Deployment

#### Production Build
```bash
# Build for production
pnpm build

# Test production build
cd packages/wattpm
pnpm start
```

#### Docker Build
```dockerfile
# Multi-stage build
FROM node:22-alpine AS builder
WORKDIR /app
COPY . .
RUN npm install -g pnpm
RUN pnpm install
RUN pnpm build

FROM node:22-alpine
COPY --from=builder /app /app
WORKDIR /app
CMD ["node", "packages/wattpm/dist/cli.js", "start"]
```

## Package Manager Features

### pnpm Advantages
1. **Disk Space Efficiency**: Content-addressable storage
2. **Fast Installation**: Parallel downloads and linking
3. **Strict Dependencies**: No phantom dependencies
4. **Monorepo Support**: Built-in workspace support

### Workspace Protocol
```json
{
  "dependencies": {
    "@platformatic/foundation": "workspace:*"
  }
}
```

**Benefits**:
- Always uses local version during development
- Replaced with actual version during publish
- Ensures consistency across packages

## Next Steps

- **Build & Deployment**: See [Build & Deployment](./03-build-deployment.md) for detailed build configuration
- **Runtime Architecture**: Check [Runtime Architecture](./04-runtime-architecture.md) for orchestration details
- **Service Layer**: Review [Service Layer](./05-service-layer.md) for HTTP service structure
- **Package Interactions**: Explore [Package Interactions](./20-package-interactions.md) for how packages work together
