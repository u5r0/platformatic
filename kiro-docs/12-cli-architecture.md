# CLI Architecture

Platformatic provides two CLI tools: `platformatic`/`plt` and `wattpm`/`watt`.

## CLI Tools

### 1. Platformatic CLI (`@platformatic/cli`)
**Commands**: `platformatic` or `plt`

Legacy CLI for Platformatic services.

### 2. Wattpm CLI (`@platformatic/wattpm`)
**Commands**: `wattpm` or `watt`

Modern CLI for Watt application server.

**Key Commands**:
```bash
wattpm create <name>    # Create new application
wattpm start            # Start application
wattpm build            # Build application
wattpm types            # Generate TypeScript types
```

## Architecture

```
wattpm CLI
├── Command Parser (minimist)
├── Runtime Controller (@platformatic/control)
├── Runtime Orchestrator (@platformatic/runtime)
└── Generators (@platformatic/generators)
```

## Command Flow

### Create Command
```
wattpm create my-app
    ↓
@platformatic/generators
    ↓
Scaffold project structure
    ↓
Install dependencies
    ↓
Initialize git
```

### Start Command
```
wattpm start
    ↓
Load configuration
    ↓
@platformatic/runtime
    ↓
Start all services
    ↓
Setup ITC
    ↓
Ready
```

## Dependencies

```json
{
  "dependencies": {
    "@platformatic/control": "workspace:*",
    "@platformatic/foundation": "workspace:*",
    "@platformatic/runtime": "workspace:*"
  }
}
```

---

*See [Development Workflow](./18-development-workflow.md) for CLI usage.*
