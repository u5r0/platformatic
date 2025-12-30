# Project Overview

## What is Platformatic?

**Platformatic** (branded as **Watt**) is a Node.js application server that transforms how you build, deploy, and scale Node.js applications. It's an open-source platform built as a **monorepo** using modern technologies including Fastify, TypeScript, and pnpm workspaces.

## Key Characteristics

- **License**: Apache 2.0 (Open Source)
- **Architecture**: Monorepo with pnpm workspaces
- **Node Version**: 18+ (22.19+ recommended)
- **Package Manager**: pnpm
- **Primary Purpose**: Unified Node.js application server for databases, APIs, and frontend frameworks

## Core Features

### Runtime & Orchestration
- **Multi-Service Runtime** - Run multiple Node.js applications as a single unit
- **Unified Observability** - Built-in logging, metrics, and distributed tracing
- **Zero-Config Deployment** - Sensible defaults with optional configuration
- **Process Management** - Worker threads and inter-thread communication

### Database Services
- **Auto-Generated APIs** - REST and GraphQL endpoints from SQL databases
- **Multi-Database Support** - PostgreSQL, MySQL, MariaDB, SQLite
- **Database Authorization** - Fine-grained access control and permissions
- **Migrations & Seeding** - Database schema management

### HTTP Services
- **Fastify-Based** - High-performance HTTP services
- **Plugin System** - Extend functionality with Fastify plugins
- **API Documentation** - Auto-generated OpenAPI/Swagger docs
- **Type Safety** - Full TypeScript support

### Framework Integration
- **Next.js** - React applications with SSR/SSG
- **Astro** - Multi-framework static sites
- **Remix** - Full-stack React applications
- **Vite** - Modern build tooling for any framework
- **NestJS** - Enterprise Node.js framework
- **React Router** - React routing library
- **TanStack** - Modern data fetching
- **Generic Node.js** - Any Node.js application

### API Composition
- **Gateway** - Aggregate multiple services into unified APIs
- **Composer** - API composition with request/response transformation
- **Service Mesh** - Inter-service communication

## Architecture Highlights

### Monorepo Structure
```
platformatic/
├── packages/
│   ├── cli/              # Main CLI (platformatic/plt)
│   ├── wattpm/           # Watt CLI (wattpm/watt)
│   ├── runtime/          # Application orchestration
│   ├── service/          # HTTP service framework
│   ├── db/               # Database service
│   ├── composer/         # API composition
│   ├── gateway/          # API gateway
│   ├── next/             # Next.js integration
│   ├── astro/            # Astro integration
│   ├── remix/            # Remix integration
│   ├── vite/             # Vite integration
│   ├── nest/             # NestJS integration
│   ├── sql-mapper/       # SQL ORM
│   ├── sql-graphql/      # GraphQL generation
│   ├── sql-openapi/      # REST API generation
│   ├── foundation/       # Core abstractions
│   ├── telemetry/        # Distributed tracing
│   ├── metrics/          # Metrics collection
│   └── ... (35+ packages total)
├── docs/                 # Official documentation
├── demo/                 # Demo applications
└── scripts/              # Build and utility scripts
```

### Technology Stack
- **Framework**: Fastify (HTTP services)
- **Database**: Knex.js (query builder) + multi-database support
- **Build**: TypeScript compilation, Rollup/esbuild
- **Testing**: tap (Test Anything Protocol)
- **Logging**: Pino (high-performance logging)
- **Tracing**: OpenTelemetry
- **Metrics**: Prometheus

## Deployment Options

### Self-Hosted
- **On-Premises** - Full control over infrastructure
- **Docker** - Containerized deployment with Docker Compose
- **Kubernetes** - Production-grade orchestration
- **Cloud Providers** - Deploy on AWS, GCP, Azure, or any cloud

### Platformatic Cloud
- **Managed Hosting** - Fully managed Watt applications
- **Auto-Scaling** - Automatic resource scaling
- **Monitoring** - Built-in observability and alerting
- **Enterprise Support** - Commercial support options

## Use Cases

### API Development
- **Database-First APIs** - Auto-generate REST/GraphQL from database schema
- **Custom Services** - Build custom HTTP services with Fastify
- **API Gateway** - Aggregate multiple services into unified APIs
- **Microservices** - Orchestrate multiple services as a single application

### Full-Stack Applications
- **Next.js Apps** - Deploy React applications with backend APIs
- **Astro Sites** - Static sites with dynamic API backends
- **Remix Apps** - Full-stack React applications
- **Multi-Framework** - Mix and match frameworks in one application

### Enterprise Solutions
- **Microservice Architecture** - Build and deploy microservices
- **API Management** - Centralized API gateway and composition
- **Data Services** - Database-backed APIs with authorization
- **Integration Hub** - Connect multiple systems and services

## Community & Support

### Open Source Community
- **GitHub Repository** - Active development with 1.5k+ stars
- **Discord Chat** - Real-time community support
- **Documentation** - Comprehensive guides and API reference
- **Blog** - Tutorials and updates

### Commercial Support
- **Platformatic Cloud** - Managed hosting and deployment
- **Enterprise Licensing** - Commercial licenses for large organizations
- **Professional Services** - Implementation and consulting
- **Training Programs** - Official training and certification

## Next Steps

- **For Developers**: Start with [Monorepo Structure](./02-monorepo-structure.md) or [Service Layer](./05-service-layer.md)
- **For System Architects**: Review [Runtime Architecture](./04-runtime-architecture.md)
- **For DevOps**: Check [Build & Deployment](./03-build-deployment.md)
- **For Contributors**: See [Development Workflow](./18-development-workflow.md)
