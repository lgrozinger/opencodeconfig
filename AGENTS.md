# AGENTS.md - Agent Coding Guidelines

This directory contains an opencode plugin configuration (~/.config/opencode). It is a personal AI assistant configuration rather than a typical application codebase.

## Project Overview

- **Type**: opencode plugin configuration directory
- **Package Manager**: bun
- **Main Dependency**: @opencode-ai/plugin (v1.2.6)
- **Schema Validation**: Uses JSON Schema ($schema) for validation
- **Validation Libraries**: Zod 4.x for runtime validation

---

## Build / Test Commands

This is a configuration-only directory. The main package (@opencode-ai/plugin) provides build/test commands.

### Install dependencies
```bash
bun install
```

### Running tests (from plugin package)
```bash
# Run all tests
bun test

# Run a single test file
bun test <test-file>

# Run tests matching a pattern
bun test --grep "<test-name>"

# Run tests in watch mode (during development)
bun test --watch
```

### Type checking (from plugin package)
```bash
# Type check the project
bun run typecheck

# Or with tsc directly
npx tsc --noEmit
```

### Linting (from plugin package)
```bash
# Run linter (if configured)
npx eslint .
```

---

## Code Style Guidelines

### General Principles

1. **Configuration over code**: This directory uses JSON configuration files. Follow JSON syntax strictly.
2. **Minimalism**: Keep configurations simple and declarative.
3. **No comments in JSON**: JSON does not support comments. Use descriptive key names instead.
4. **Fail fast**: Validate configurations early against schemas.
5. **Personal configuration**: This is a user-specific config in `~/.config/opencode` - not meant for distribution.

### Formatting Rules

- **Indentation**: Use 2-space indentation for all JSON files
- **Trailing commas**: Never use trailing commas
- **Quotes**: Always use double quotes for strings
- **Line breaks**: One key-value pair per line
- **Key sorting**: Sort keys alphabetically within objects for consistency
- **Final newline**: Always end files with a trailing newline
- **No inline comments**: Use descriptive key names instead (e.g., `"explanation": "value"`)

### JSON File Standards

#### opencode.json Structure

```json
{
  "$schema": "https://opencode.ai/config.json",
  "plugin": ["@namespace/package@version"],
  "permission": {
    "<action>": { "<resource>": "<policy>" }
  }
}
```

Available permission policies:
- `*`: wildcard (all actions/resources)
- `allow`: permit without confirmation
- `ask`: prompt for confirmation
- `deny`: refuse silently

**Always include the `$schema` field** for IDE autocomplete and validation.

#### Agent Definitions (agents/*.md)

Agent definition files use YAML frontmatter followed by markdown:

```yaml
---
description: Brief description of agent purpose
mode: subagent | agent
tools:
  bash: true
  read: true
  glob: true
---
```

- Place agent definitions in the `agents/` directory
- Use descriptive names: `kebab-case.md` (e.g., `git.md`, `julia-documenter.md`)
- Document capabilities, rules, and workflow examples in markdown

#### Other JSON Configuration Files

- Include `$schema` when available (e.g., `https://json.schemastore.org/package.json`)
- Group related settings logically
- Use meaningful boolean names (`showProjectName`, not `flag1`)

### Package.json Guidelines

This directory typically does not need a published package.json. If adding one:

- Use the standard npm package.json schema
- Prefer explicit versions over caret/tilde ranges for stability
- Group dependencies logically (dependencies, devDependencies)
- Include `"name"`, `"version"`, `"description"` fields
- Use `"private": true` to prevent accidental publish
- Validate against json.schemastore.org/package.json

---

## TypeScript Guidelines

If adding TypeScript source code to this directory:

### Configuration

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true
  }
}
```

### TypeScript Style

- Use TypeScript 5.x with strict mode enabled
- Use Zod 4.x for runtime validation (matching @opencode-ai/plugin)
- Base config: `@tsconfig/node22`
- Use `import type { Type } from './module.js'` for type-only imports
- Use ESM imports: `import { value } from './module.js'`
- Prefer named exports over default exports
- Add type annotations to function parameters and return types
- Use `zod` schemas for configuration validation

---

## Naming Conventions

| Element | Convention | Example |
|---------|------------|---------|
| Files (JSON) | kebab-case | `my-config.json`, `git.md` |
| JSON keys | camelCase | `showProjectName`, `externalDirectory` |
| Directories | kebab-case | `agents/`, `some-folder/` |
| Constants | SCREAMING_SNAKE_CASE | `MAX_RETRIES`, `DEFAULT_TIMEOUT` |
| Interfaces/Types | PascalCase | `AgentDefinition`, `PermissionConfig` |
| Agent names | kebab-case (filename) | `julia-documenter.md` |

---

## Import Guidelines

This project typically has no source code imports. If adding TypeScript:

```typescript
// ESM imports (preferred)
import { something } from 'package-name';
import { something } from './local-module.js';

// Type imports for types only
import type { SomeType } from './types.js';

// Named exports (preferred over default)
export { something, anotherThing };
export type { SomeType };
```

---

## Error Handling

- **Schema validation**: Validate JSON against $schema before committing
- **Descriptive errors**: Use clear error messages with context
- **Graceful fallbacks**: Provide sensible defaults when possible
- **Debug logging**: Include sufficient context for troubleshooting
- **Fail fast**: Catch configuration errors early at startup

Example validation approach:
```typescript
import { z } from 'zod';

const ConfigSchema = z.object({
  $schema: z.string().optional(),
  permission: z.record(z.string(), z.any())
});

const config = ConfigSchema.parse(rawConfig);
```

---

## Documentation Guidelines

### Configuration Files

- Keep documentation close to configuration (in same file or adjacent)
- Use descriptive key names that explain themselves
- Add `"description"` keys for complex configurations when helpful

### Agent Definitions

Each agent definition file should include:

1. **Frontmatter**: description, mode, available tools
2. **Capabilities**: What the agent can do
3. **Important Rules**: Constraints and restrictions
4. **Workflow Examples**: Step-by-step usage patterns

Example structure:
```markdown
---
description: Brief one-line description
mode: subagent
tools:
  bash: true
  read: true
---

## Your Capabilities

- Capability 1
- Capability 2

## Important Rules

1. Rule one
2. Rule two

## Workflow Examples

**Task A:**
1. Step one
2. Step two
```

---

## Security Considerations

- **Never commit secrets**: Do not store API keys, tokens, or credentials in configuration files
- **Review permissions**: Audit `opencode.json` permissions before committing
- **Restrictive defaults**: Prefer `deny` or `ask` over `allow` for sensitive actions
- **Agent restrictions**: Define specific permissions per agent (e.g., git agent cannot push)
- **External commands**: Be cautious with bash permissions - limit to safe commands
- **Network access**: Restrict `webfetch` and `websearch` to necessary domains

### Permission Security Pattern

```json
{
  "permission": {
    "bash": {
      "git push*": "deny",
      "rm -rf*": "deny",
      "*": "ask"
    },
    "read": { "*": "allow" },
    "webfetch": "ask"
  }
}
```

---

## Git Conventions

Since this is a personal configuration directory:

- **Commit scope**: Focus on meaningful configuration changes
- **Commit messages**: Use clear, concise messages explaining the "why"
- **Configuration files**: Include all `.json` and `.md` files in relevant commits
- **Branch strategy**: Keep main configuration simple; use branches for experimental changes

Example commit messages:
- `add julia-documenter agent for documentation generation`
- `restrict git agent from pushing to remote`
- `update notification settings for longer timeout`

---

## Cursor / Copilot Rules

No custom Cursor or Copilot rules found in this repository.

If you add rules in the future, place them in:
- `.cursor/rules/` - Directory for Cursor rules
- `.cursorrules` - Single file for Cursor rules
- `.github/copilot-instructions.md` - GitHub Copilot instructions

---

## Directory Structure

```
~/.config/opencode/
├── AGENTS.md              # This file - agent guidelines
├── opencode.json          # Main permissions and agent config
├── opencode-notifier.json # Notification settings
├── agents/                # Agent definition files
│   ├── git.md            # Git version control agent
│   └── julia-documenter.md # Julia documentation agent
├── node_modules/         # Dependencies (auto-generated)
├── package.json          # Optional (typically minimal)
└── bun.lock              # Lockfile (if using bun)
```

---

## Additional Notes

- This is a lightweight, personal configuration directory
- The main functionality comes from the @opencode-ai/plugin package
- Configuration changes take effect on next opencode session restart
- Test configurations in development before deploying to production
- Keep opencode.json minimal - only add permissions as needed
- Agent definitions in `agents/` directory extend opencode's capabilities
