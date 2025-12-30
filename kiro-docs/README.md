# Platformatic/Watt Architecture Documentation

This directory contains comprehensive documentation of the Platformatic project architecture, organized by component and functionality.

## Documentation Structure

### Core Architecture
- [**Project Overview**](./01-project-overview.md) - High-level project structure and purpose
- [**Monorepo Structure**](./02-monorepo-structure.md) - Workspace organization and package ecosystem
- [**Build & Deployment**](./03-build-deployment.md) - Build configuration and deployment setup
- [**Package Interactions**](./20-package-interactions.md) - **How packages work together**

### Runtime & Services
- [**Runtime Architecture**](./04-runtime-architecture.md) - Application orchestration and multi-service management
- [**Service Layer**](./05-service-layer.md) - HTTP services and Fastify integration
- [**Database Services**](./06-database-services.md) - Database APIs and auto-generation

### API & Data
- [**API Composition**](./07-api-composition.md) - Gateway and composer architecture
- [**SQL Layer**](./08-sql-layer.md) - SQL mapper, GraphQL, and OpenAPI generation
- [**Authorization System**](./09-authorization-system.md) - Database authorization and security

### Framework Integration
- [**Framework Capabilities**](./10-framework-capabilities.md) - Next.js, Astro, Remix, Vite, NestJS integration
- [**Frontend Integration**](./11-frontend-integration.md) - How frontend frameworks work with Watt

### Developer Tools
- [**CLI Architecture**](./12-cli-architecture.md) - Command-line tools and wattpm
- [**Code Generation**](./13-code-generation.md) - Type generation and scaffolding
- [**Extension System**](./14-extension-system.md) - Plugin architecture and extensibility

### Advanced Features
- [**Observability**](./15-observability.md) - Metrics, telemetry, and logging
- [**Inter-Thread Communication**](./16-itc.md) - ITC and worker management
- [**Performance & Scaling**](./17-performance-scaling.md) - Optimization and production patterns

### Development
- [**Development Workflow**](./18-development-workflow.md) - Local development and testing
- [**Testing Strategy**](./19-testing-strategy.md) - Test patterns and best practices

## Quick Navigation

### For Developers
- **New to Platformatic?** Start with [Project Overview](./01-project-overview.md)
- **Understanding the Architecture?** Read [Package Interactions](./20-package-interactions.md) - **Essential reading!**
- **Building Services?** See [Service Layer](./05-service-layer.md) and [Database Services](./06-database-services.md)
- **Framework Integration?** Check [Framework Capabilities](./10-framework-capabilities.md)
- **Working on CLI?** Review [CLI Architecture](./12-cli-architecture.md)

### For Architects
- **System Design?** Review [Monorepo Structure](./02-monorepo-structure.md) and [Runtime Architecture](./04-runtime-architecture.md)
- **Scaling Concerns?** See [Performance & Scaling](./17-performance-scaling.md)
- **Integration Planning?** Check [API Composition](./07-api-composition.md)

### For Contributors
- **Getting Started?** See [Development Workflow](./18-development-workflow.md)
- **Writing Tests?** Check [Testing Strategy](./19-testing-strategy.md)
- **Understanding Build?** Review [Build & Deployment](./03-build-deployment.md)

## Contributing to Documentation

When updating this documentation:
1. Keep each file focused on a single topic
2. Use consistent formatting and structure
3. Include code examples where relevant
4. Update cross-references when adding new content
5. Maintain the table of contents in each file

## Documentation Standards

- **File Naming**: Use numbered prefixes for logical ordering
- **Headers**: Use consistent header hierarchy (H1 for main topics, H2 for sections)
- **Code Blocks**: Include language specification for syntax highlighting
- **Cross-References**: Use relative links between documentation files
- **Examples**: Provide practical code examples and use cases

---

*Last updated: 2025-12-30*
