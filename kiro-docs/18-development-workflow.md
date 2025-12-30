# Development Workflow

This document covers the complete development workflow for contributing to Platformatic, from initial setup to submitting pull requests.

## Table of Contents
- [Initial Setup](#initial-setup)
- [Daily Development](#daily-development)
- [Working with Packages](#working-with-packages)
- [Testing](#testing)
- [Code Quality](#code-quality)
- [Git Workflow](#git-workflow)
- [Pull Request Process](#pull-request-process)

## Initial Setup

### Prerequisites

- **Node.js**: v22.19 or higher
- **pnpm**: Latest version
- **Docker**: For database tests (optional)
- **Git**: Latest version

### Clone and Install

```bash
# Clone repository
git clone https://github.com/platformatic/platformatic.git
cd platformatic

# Install pnpm (if not already installed)
npm install -g pnpm

# Install dependencies
pnpm install

# Build all packages
pnpm build

# Link CLI tools globally
pnpm global-links

# Verify installation
platformatic --version
wattpm --version
```

### Docker Setup (Optional)

For running database tests:

**Intel Macs**:
```bash
docker-compose -f docker-compose-mac.yml up -d
```

**Apple Silicon Macs**:
```bash
docker-compose -f docker-compose-apple-silicon.yml up -d
```

**Windows/Linux**:
```bash
docker-compose up -d
```

## Daily Development

### Starting Work

```bash
# Pull latest changes
git pull origin main

# Update dependencies
pnpm install

# Rebuild if needed
pnpm build

# Create feature branch
git checkout -b feature/my-feature
```

### Development Commands

```bash
# Run all tests
pnpm test

# Build all packages
pnpm build

# Lint all packages
pnpm lint

# Generate schemas
pnpm gen-schema

# Generate types
pnpm gen-types

# Clean node_modules
pnpm clean

# Clean everything including lockfile
pnpm cleanall
```

## Working with Packages

### Developing a Single Package

```bash
# Navigate to package
cd packages/service

# Run tests
npm test

# Run tests in watch mode
npm test -- --watch

# Build package
npm run build

# Generate schema
npm run gen-schema

# Generate types
npm run gen-types
```

### Creating a New Package

```bash
# Create package directory
mkdir packages/my-package
cd packages/my-package

# Initialize package.json
pnpm init

# Add workspace dependencies
pnpm add @platformatic/foundation --workspace
pnpm add fastify

# Create basic structure
mkdir lib test
touch index.js lib/schema.js test/index.test.js
```

**Basic package.json**:
```json
{
  "name": "@platformatic/my-package",
  "version": "3.29.1",
  "type": "module",
  "main": "index.js",
  "scripts": {
    "test": "node --test test/*.test.js",
    "gen-schema": "node lib/schema.js > schema.json",
    "gen-types": "json2ts > config.d.ts < schema.json",
    "build": "npm run gen-schema && npm run gen-types",
    "lint": "eslint"
  },
  "dependencies": {
    "@platformatic/foundation": "workspace:*"
  },
  "devDependencies": {
    "eslint": "9",
    "neostandard": "^0.12.0"
  }
}
```

### Working Across Multiple Packages

When changes affect multiple packages:

```bash
# Build all packages in order
pnpm build

# Test all packages
pnpm test

# Or test specific packages
pnpm --filter @platformatic/service test
pnpm --filter @platformatic/db test
```

## Testing

### Running Tests

```bash
# All tests (requires Docker for DB tests)
pnpm test

# Specific package
cd packages/service
npm test

# Specific test file
npm test test/service.test.js

# With coverage
npm test -- --coverage
```

### Writing Tests

Platformatic uses Node.js built-in test runner:

```javascript
// test/example.test.js
import { test } from 'node:test'
import assert from 'node:assert'
import { buildServer } from '../lib/server.js'

test('should create server', async (t) => {
  const server = await buildServer({
    // config
  })
  
  t.after(async () => {
    await server.close()
  })
  
  const response = await server.inject({
    method: 'GET',
    url: '/'
  })
  
  assert.strictEqual(response.statusCode, 200)
})
```

### Test Patterns

**Service Testing**:
```javascript
import { test } from 'node:test'
import { buildService } from '@platformatic/service'

test('service endpoint', async (t) => {
  const app = await buildService({
    server: {
      hostname: '127.0.0.1',
      port: 0
    }
  })
  
  t.after(async () => {
    await app.close()
  })
  
  const response = await app.inject({
    method: 'GET',
    url: '/api/test'
  })
  
  assert.strictEqual(response.statusCode, 200)
})
```

**Database Testing**:
```javascript
import { test } from 'node:test'
import { buildDB } from '@platformatic/db'

test('database operations', async (t) => {
  const app = await buildDB({
    server: {
      hostname: '127.0.0.1',
      port: 0
    },
    db: {
      connectionString: 'sqlite://./test.db'
    }
  })
  
  t.after(async () => {
    await app.close()
  })
  
  // Test database operations
  const response = await app.inject({
    method: 'POST',
    url: '/api/users',
    payload: { name: 'Test User' }
  })
  
  assert.strictEqual(response.statusCode, 201)
})
```

### Test Cleanup

```bash
# Clean test artifacts
pnpm test:cleanup

# Or manually
rm -rf tmp packages/*/tmp
```

## Code Quality

### Linting

```bash
# Lint all packages
pnpm lint

# Lint specific package
cd packages/service
npm run lint

# Fix linting issues
npm run lint -- --fix
```

### ESLint Configuration

Platformatic uses `neostandard`:

```javascript
// eslint.config.js
import neostandard from 'neostandard'

export default neostandard({
  ignores: [
    'dist',
    'coverage',
    '*.d.ts'
  ]
})
```

### Code Style

- Use ES modules (`type: "module"`)
- Use async/await over callbacks
- Use `import` over `require`
- Follow existing code patterns
- Add JSDoc comments for public APIs

### Pre-commit Hooks

Platformatic uses pre-commit hooks:

```json
{
  "pre-commit": "lint:updated-only, gen-schemas-types"
}
```

This automatically:
- Lints changed packages
- Regenerates schemas and types

## Git Workflow

### Branch Naming

```bash
# Features
git checkout -b feature/add-new-capability

# Bug fixes
git checkout -b fix/resolve-memory-leak

# Documentation
git checkout -b docs/update-readme

# Refactoring
git checkout -b refactor/improve-performance
```

### Commit Messages

Follow conventional commits format:

```bash
# Format
<type>(<scope>): <description>

[optional body]

[optional footer]
```

**Types**:
- `feat` - New feature
- `fix` - Bug fix
- `docs` - Documentation changes
- `style` - Code style changes
- `refactor` - Code refactoring
- `test` - Test changes
- `chore` - Build/tooling changes

**Examples**:
```bash
git commit -s -m "feat(db): add PostgreSQL 15 support"
git commit -s -m "fix(runtime): resolve memory leak in worker threads"
git commit -s -m "docs(service): update plugin documentation"
git commit -s -m "refactor(sql-mapper): improve query performance"
```

**Note**: Always use `-s` flag for DCO sign-off.

### Developer Certificate of Origin (DCO)

All commits must be signed off:

```bash
git commit -s -m "your commit message"
```

This adds:
```
Signed-off-by: Your Name <your.email@example.com>
```

### Amending Commits

If you forgot to sign off:

```bash
# Amend last commit
git commit --amend -s --no-edit

# Rebase and sign off multiple commits
git rebase HEAD~3 --signoff
```

## Pull Request Process

### Before Creating PR

```bash
# Ensure all tests pass
pnpm test

# Ensure build succeeds
pnpm build

# Ensure linting passes
pnpm lint

# Update documentation if needed
# Add/update tests for new features

# Rebase on main
git fetch origin
git rebase origin/main
```

### Creating Pull Request

1. **Push branch**:
```bash
git push origin feature/my-feature
```

2. **Create PR on GitHub**:
   - Clear title and description
   - Reference related issues: `fixes #123`
   - Add labels if applicable
   - Request reviewers

3. **PR Description Template**:
```markdown
## Description
Brief description of changes

## Related Issues
fixes #123

## Changes
- Added feature X
- Fixed bug Y
- Updated documentation

## Testing
- [ ] All tests pass
- [ ] Added new tests
- [ ] Manual testing completed

## Checklist
- [ ] Code follows project style
- [ ] Documentation updated
- [ ] Tests added/updated
- [ ] All commits signed off (DCO)
```

### Addressing Review Comments

```bash
# Make requested changes
# ... edit files ...

# Commit changes
git add .
git commit -s -m "address review comments"

# Push updates
git push origin feature/my-feature
```

### Merging

Once approved:
- Maintainers will merge using "squash and merge"
- All commits will be squashed into one
- Ensure final commit message is clear

## Troubleshooting

### Build Failures

```bash
# Clean and rebuild
pnpm cleanall
pnpm install
pnpm build
```

### Test Failures

```bash
# Clean test artifacts
pnpm test:cleanup

# Restart Docker (if using)
docker-compose down
docker-compose up -d

# Run tests again
pnpm test
```

### Dependency Issues

```bash
# Remove all node_modules
pnpm cleanall

# Clear pnpm store
pnpm store prune

# Reinstall
pnpm install
```

### SQLite Issues

If you encounter SQLite CPU architecture errors:

```bash
# Ensure pnpm not installed with volta
which pnpm

# Clean and reinstall
rm -rf node_modules
pnpm store prune
pnpm install
```

## Best Practices

### Development

1. **Work on one feature at a time**
2. **Write tests for new features**
3. **Keep commits focused and atomic**
4. **Update documentation**
5. **Run tests before committing**

### Testing

1. **Test edge cases**
2. **Use descriptive test names**
3. **Clean up resources in tests**
4. **Avoid flaky tests**
5. **Test error conditions**

### Code Review

1. **Review your own code first**
2. **Respond to feedback promptly**
3. **Ask questions if unclear**
4. **Be open to suggestions**
5. **Keep discussions professional**

## Getting Help

- **Documentation**: https://docs.platformatic.dev
- **Discord**: https://discord.gg/platformatic
- **GitHub Issues**: https://github.com/platformatic/platformatic/issues
- **Contributing Guide**: See CONTRIBUTING.md

## Next Steps

- **Testing Strategy**: See [Testing Strategy](./19-testing-strategy.md) for detailed testing patterns
- **Package Interactions**: Review [Package Interactions](./20-package-interactions.md) to understand the codebase
- **Build & Deployment**: Check [Build & Deployment](./03-build-deployment.md) for build details
