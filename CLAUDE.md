# CLAUDE.md - BMAD MCP Server

This file provides guidance for AI assistants working on the BMAD MCP Server codebase.

## Project Overview

BMAD MCP Server is a Model Context Protocol (MCP) server that provides AI assistants with access to the BMAD (Building Modern Apps Decisively) methodology. It exposes 11+ specialized agents and 36+ automated workflows through a unified `bmad` tool.

**Repository**: https://github.com/mkellerman/bmad-mcp-server
**Package**: `bmad-mcp-server` on npm
**Current Version**: 2.1.0 (check `package.json` for latest)

## Architecture

```
AI Assistant (Claude, Copilot, etc.)
         ↓ MCP Protocol
    MCP Server Layer (server.ts)
         ↓
    BMAD Engine (core/bmad-engine.ts)
         ↓
  Resource Loader (core/resource-loader.ts)
         ↓
   BMAD Content (agents, workflows)
```

### Key Components

- **Entry Point** (`src/index.ts`): Main entry, parses CLI args for Git remotes
- **Server** (`src/server.ts`): MCP protocol implementation with unified `bmad` tool
- **Engine** (`src/core/bmad-engine.ts`): Transport-agnostic business logic
- **Resource Loader** (`src/core/resource-loader.ts`): Multi-source content discovery
- **Tools** (`src/tools/`): Operation handlers (list, read, execute, search)
- **CLI** (`src/cli.ts`): Command-line interface for BMAD operations

## Project Structure

```
bmad-mcp-server/
├── src/                          # TypeScript source code
│   ├── index.ts                  # MCP server entry point
│   ├── cli.ts                    # CLI entry point
│   ├── server.ts                 # MCP server implementation
│   ├── config.ts                 # Server configuration
│   ├── core/                     # Core business logic
│   │   ├── bmad-engine.ts        # Main engine
│   │   └── resource-loader.ts    # Multi-source loading
│   ├── tools/                    # Tool implementations
│   │   ├── bmad-unified.ts       # Unified bmad tool
│   │   ├── index.ts              # Tool exports
│   │   └── operations/           # Operation handlers
│   │       ├── list.ts           # List agents/workflows
│   │       ├── read.ts           # Read resource content
│   │       ├── execute.ts        # Execute agent/workflow
│   │       └── search.ts         # Search operations
│   ├── types/                    # TypeScript type definitions
│   └── utils/                    # Utility functions
├── tests/                        # Test suites
│   ├── unit/                     # Unit tests
│   ├── integration/              # Integration tests
│   ├── e2e/                      # End-to-end tests (LLM-based)
│   ├── fixtures/                 # Test fixtures
│   ├── framework/                # Test framework utilities
│   └── helpers/                  # Test helper functions
├── scripts/                      # Development and testing scripts
├── docs/                         # Documentation
├── .github/                      # GitHub workflows and templates
│   └── workflows/                # CI/CD pipelines
├── build/                        # Compiled JavaScript (generated)
└── coverage/                     # Test coverage reports (generated)
```

## Development Workflow

### Setup

```bash
# Clone and install
git clone https://github.com/mkellerman/bmad-mcp-server.git
cd bmad-mcp-server
npm install

# Build TypeScript
npm run build

# Run tests
npm test
```

### Common Commands

```bash
# Development
npm run build              # Compile TypeScript to build/
npm run dev                # Development mode with tsx
npm run clean              # Remove build artifacts
npm run clean:all          # Remove build + node_modules

# Testing
npm test                   # Run unit + integration tests
npm run test:unit          # Unit tests only
npm run test:integration   # Integration tests only
npm run test:e2e           # End-to-end tests (LLM-based)
npm run test:coverage      # Tests with coverage report
npm run test:watch         # Watch mode
npm run test:ui            # Vitest UI

# Code Quality
npm run lint               # Run ESLint
npm run lint:fix           # Fix ESLint issues
npm run format             # Format with Prettier
npm run precommit          # Run lint:fix + format

# CLI Tools (for testing)
npm run cli:list-agents    # List available agents
npm run cli:list-workflows # List available workflows
npm run cli:list-tools     # List MCP tools
npm run cli:list-resources # List BMAD resources
```

### Node.js Version

This project uses **Node.js 22.14.0** (see `.nvmrc`). Use nvm to switch:

```bash
nvm use
```

## Coding Standards

### TypeScript Configuration

- **Target**: ES2022
- **Module**: ESNext with Node resolution
- **Strict mode**: Enabled
- **Source maps**: Enabled
- **Declaration files**: Generated

### ESLint Rules

- TypeScript strict type checking for `src/`
- No explicit `any` (warn level)
- No unused variables (except `_` prefixed)
- No console.log (use `console.error` or `console.warn`)

### Code Style (Prettier)

- Semi: true
- Single quotes: true
- Tab width: 2
- Trailing commas: ES5

### Import Conventions

- Use `.js` extension for local imports (ESM requirement)
- External packages import normally

```typescript
// Correct
import { BMADEngine } from './core/bmad-engine.js';

// External
import { Server } from '@modelcontextprotocol/sdk/server/index.js';
```

## Git Workflow

### Commit Messages

This project uses **Conventional Commits** with commitlint:

```
<type>: <description>

Types:
- feat:     New feature (triggers minor version bump)
- fix:      Bug fix (triggers patch version bump)
- feat!:    Breaking change (triggers major version bump)
- docs:     Documentation only
- chore:    Maintenance
- refactor: Code refactoring
- test:     Adding/updating tests
- ci:       CI/CD changes
- perf:     Performance improvements
- build:    Build system changes
- revert:   Revert previous commit
```

**Examples**:
```bash
git commit -m "feat: add support for workflow templates"
git commit -m "fix: resolve resource loading issue"
git commit -m "feat!: redesign agent execution API"
git commit -m "docs: update README installation"
```

### Pre-commit Hooks

Husky runs `lint-staged` on commit, which:
1. Runs ESLint with auto-fix on `.ts`, `.js`, `.mjs`
2. Runs Prettier on all staged files

### Pull Request Process

1. Create a feature branch: `git checkout -b feature/my-feature`
2. Make changes with tests
3. Ensure tests pass: `npm test`
4. Commit with conventional commit message
5. Push and create PR
6. PR title must follow conventional commits format

### Release Process

The project uses **trunk-based development** with automated releases:

1. **PR Title Validation**: PR titles are checked for conventional commit format
2. **Merge to main**: Automatically creates alpha pre-release
3. **Manual promotion**: Alpha releases are manually promoted to stable

**Version bumping** (automatic from commit message):
- `feat!:` or `BREAKING CHANGE` → Major bump
- `feat:` → Minor bump
- `fix:` → Patch bump
- `docs:`, `chore:`, etc. → No release

**npm Tags**:
- `@latest`: Stable production releases
- `@alpha`: Pre-releases for testing

## Testing

### Test Structure

```
tests/
├── unit/           # Unit tests (fast, isolated)
├── integration/    # Integration tests (module interactions)
├── e2e/            # End-to-end tests (with LLM)
├── fixtures/       # Test data and BMAD configs
└── framework/      # Test utilities and reporters
```

### Running Tests

```bash
# Standard test run (unit + integration)
npm test

# Specific suites
npm run test:unit
npm run test:integration
npm run test:e2e

# With coverage
npm run test:coverage

# Watch mode for development
npm run test:watch
```

### Test Configuration

- **Test Runner**: Vitest
- **Coverage**: @vitest/coverage-v8
- **UI**: @vitest/ui (optional)
- **Config**: `vitest.config.ts`

## CI/CD Workflows

GitHub Actions workflows in `.github/workflows/`:

1. **ci.yml**: Main CI pipeline
   - Commitlint check (PRs only)
   - ESLint
   - Build
   - Unit tests
   - Integration tests

2. **pr-title-check.yml**: Validates PR title format, shows version preview

3. **pr-preview.yml**: Creates preview releases for testing

4. **release-draft.yml**: Creates alpha pre-releases on main merge

5. **release-publish.yml**: Publishes stable releases to npm

6. **cleanup-pr-preview.yml**: Cleans up preview releases on PR close

## MCP Tool Architecture

The server exposes a single unified `bmad` tool with operations:

```typescript
// List operations
{ operation: "list", query: "agents" }      // List available agents
{ operation: "list", query: "workflows" }   // List available workflows

// Read operations (no execution)
{ operation: "read", type: "agent", agent: "analyst" }
{ operation: "read", type: "workflow", workflow: "prd" }

// Execute operations
{ operation: "execute", agent: "analyst", message: "..." }
{ operation: "execute", workflow: "prd", message: "..." }

// Search operations
{ operation: "search", query: "debug" }
```

### MCP Capabilities

- **Tools**: Unified `bmad` tool
- **Resources**: BMAD files via `bmad://` URIs
- **Prompts**: Agents as native MCP prompts
- **Completions**: Autocomplete for arguments
- **Resource Templates**: Pattern-based resource access

## Resource Loading Priority

BMAD content is discovered in this order:
1. **Project-local**: `./bmad/` (highest priority)
2. **User-global**: `~/.bmad/`
3. **Git remotes**: Cloned to `~/.bmad/cache/git/`
4. **Package defaults**: Built-in BMAD files

## Key Files to Know

### Configuration Files

- `package.json`: Dependencies, scripts, metadata
- `tsconfig.json`: TypeScript configuration
- `vitest.config.ts`: Test configuration
- `eslint.config.mjs`: ESLint rules
- `.prettierrc`: Prettier formatting rules
- `commitlint.config.cjs`: Commit message rules
- `.nvmrc`: Node.js version (22.14.0)
- `.releaserc.json`: Semantic release configuration

### Entry Points

- `src/index.ts`: MCP server entry point
- `src/cli.ts`: CLI entry point
- `build/index.js`: Compiled server (after build)
- `build/cli.js`: Compiled CLI (after build)

### Important Source Files

- `src/server.ts`: MCP protocol implementation
- `src/core/bmad-engine.ts`: Core business logic
- `src/core/resource-loader.ts`: Content loading
- `src/tools/bmad-unified.ts`: Main tool implementation
- `src/config.ts`: Server configuration constants
- `src/types/index.ts`: TypeScript type definitions

## Common Tasks

### Adding a New Feature

1. Create feature branch from main
2. Implement changes in `src/`
3. Add unit tests in `tests/unit/`
4. Add integration tests if needed
5. Run `npm test` to ensure all pass
6. Run `npm run lint:fix && npm run format`
7. Commit with conventional commit message
8. Create PR with descriptive title

### Fixing a Bug

1. Reproduce with a failing test
2. Fix the issue
3. Ensure test passes
4. Follow same process as feature

### Updating Dependencies

```bash
npm update              # Update within semver ranges
npm outdated            # Check for newer versions
npm install pkg@latest  # Update specific package
```

After updating, run full test suite:
```bash
npm run clean
npm install
npm run build
npm test
```

### Debugging

- Use `console.error()` for debug output (not `console.log`)
- Check `tests/` for usage examples
- Run specific tests: `npx vitest run tests/unit/specific.test.ts`
- Use `npm run test:watch` for rapid iteration

## Environment Variables

- `BMAD_ROOT`: Custom project root override
- `BMAD_GIT_AUTO_UPDATE`: Control Git remote auto-updates (set to 'false' in CI)
- `NODE_ENV`: Environment mode ('test' in CI)
- `CI`: Set to 'true' in CI environment
- `HUSKY`: Set to '0' to disable Husky hooks

## Important Conventions

1. **No console.log**: Use `console.error` or `console.warn`
2. **ESM modules**: Use `.js` extensions in imports
3. **Strict TypeScript**: Fix type errors, don't use `any`
4. **Test everything**: Changes need corresponding tests
5. **Conventional commits**: Follow commit message format
6. **Format before commit**: Run `npm run precommit`
7. **Clean builds**: Use `npm run clean` when needed

## Documentation

- `README.md`: User-facing documentation
- `docs/architecture.md`: System architecture details
- `docs/api-contracts.md`: MCP tools and TypeScript APIs
- `docs/development-guide.md`: Contributor guide
- `.github/RELEASE_PROCESS.md`: Release workflow documentation
- `tests/README.md`: Testing documentation

## Troubleshooting

### Build Issues

```bash
npm run clean
npm install
npm run build
```

### Test Failures

```bash
npm run test:clean     # Clean test results
npm test               # Re-run tests
```

### Lint Issues

```bash
npm run lint:fix       # Auto-fix issues
npm run format         # Format code
```

### Git Hook Issues

If pre-commit hook fails:
```bash
HUSKY=0 git commit     # Skip hooks (not recommended)
npm run precommit      # Fix issues first
```

## Security Considerations

- Never commit secrets or credentials
- Be cautious with dynamic code execution
- Validate all external input
- Review changes to tool operations carefully
- Git remotes should be from trusted sources

## Performance Tips

- Build is cached - only rebuilds changed files
- Use `npm run test:unit` for faster feedback
- Run `npm run test:watch` for development
- Clean build artifacts periodically

## Getting Help

- Check existing documentation in `docs/`
- Review test files for usage examples
- Look at GitHub Issues for known problems
- Examine GitHub Actions logs for CI issues
