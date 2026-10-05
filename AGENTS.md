# Repository Guidelines

## Project Structure & Module Organization

```
app-service/
├── index.ts              # Main implementation — proxy-based fluent API
├── RPCSubscription.ts    # Optional RPC reply helper (not package-exported)
├── index.test.ts         # Test suite (35 tests)
├── examples.ts           # Usage examples and patterns
├── package.json          # Package configuration and scripts
├── tsconfig.json         # TypeScript strict mode configuration
├── README.md             # Main documentation
├── API.md                # Complete API reference
├── QUICKSTART.md         # Quick start guide
├── CHANGELOG.md          # Version history
├── PROJECT_OVERVIEW.md   # Package overview
└── IMPLEMENTATION_SUMMARY.md
```

**Key Files:**
- `index.ts` — Core implementation. Proxy handlers, state management, object builders, `.await()` / `.on()`.
- `RPCSubscription.ts` — Reply-queue helper for `options.events` and `options.listeners`. Import the file directly; it is not re-exported from `index.ts`.
- `index.test.ts` — Commands, queries, aggregate IDs, event awaiting, dispatcher, errors.
- `examples.ts` — Runnable examples.

Public package exports (`package.json` `"exports": { ".": "./index.ts" }`):
- Default: `app`
- Named: `setDispatcher`, `resetDispatcher`, `EventListener`, `CommandObject`, `QueryObject`, `DispatchObject`, `Dispatcher`

## Build, Test, and Development Commands

```bash
# Run all tests
bun test

# Run tests in watch mode (for development)
bun test --watch

# Run examples to verify functionality
bun run examples

# Type check (requires TypeScript)
bun run typecheck
```

**What each does:**
- `bun test` — Full suite (35 tests)
- `bun test --watch` — Re-runs on file changes
- `bun run examples` — 10 usage examples
- `bun run typecheck` — `tsc --noEmit`

## Coding Style & Naming Conventions

**TypeScript Configuration:**
- Strict mode enabled (`strict: true`)
- Target: ESNext with bundler module resolution
- No implicit any; unused locals are not enforced (`noUnusedLocals: false`)

**Style Guidelines:**
- **Indentation:** 2 spaces
- **Quotes:** Single quotes for strings
- **Semicolons:** Required
- **Line length:** ~100 characters (flexible)
- **Naming:**
  - `camelCase` for functions and variables
  - `PascalCase` for types and interfaces
  - `UPPER_SNAKE_CASE` for constants

**Code Organization:**
- Group related functions together
- Place type definitions before implementation
- Use JSDoc comments for public APIs
- Keep functions focused and single-purpose

**Example:**
```typescript
/**
 * Creates a command object from the builder state
 */
function createCommandObject(
  state: BuilderState,
  commandName: string,
  payload: object
): CommandObject {
  return {
    id: randomUUID(),
    namespace: state.namespace.join('.'),
    kind: 'command',
    name: commandName,
    payload,
    options: { /* aggregateId, events, listeners */ },
  };
}
```

## Testing Guidelines

**Framework:** Bun's built-in test runner

**Test Structure:**
- Organized by feature area using `describe()` blocks
- Use descriptive test names: `should [expected behavior] when [condition]`
- Each test should be independent and isolated
- Use `beforeEach()` for test setup (`setDispatcher` to capture objects)

**Coverage Requirements:**
- Public APIs should have tests (`.on()` / `EventListener` / `RPCSubscription` currently do not)
- Test both success and error paths
- Include edge cases and boundary conditions
- Maintain a passing suite

**Test Naming Pattern:**
```typescript
describe('Feature Area', () => {
  test('should perform action when condition is met', async () => {
    const result = await app.Namespace.command(input);
    expect(result.kind).toBe('command');
  });
});
```

**Running Specific Tests:**
```bash
bun test
bun test --verbose
bun test --watch
```

## Commit & Pull Request Guidelines

**Commit Message Format:**
```
<type>: <short description>

<optional detailed description>
```

**Types:**
- `feat:` New feature
- `fix:` Bug fix
- `docs:` Documentation changes
- `test:` Test additions or modifications
- `refactor:` Code refactoring without behavior change
- `chore:` Maintenance tasks

**Examples:**
```
feat: add support for batch operations
fix: resolve state isolation issue in query chains
docs: update API reference with new examples
test: add edge cases for aggregate ID handling
```

**Pull Request Requirements:**
1. All tests must pass (`bun test`)
2. No TypeScript errors (`bun run typecheck`)
3. Update documentation if adding/changing public APIs
4. Include examples for new features
5. Add tests for new functionality
6. Keep changes focused and atomic

**PR Description Template:**
```markdown
## Changes
- Brief description of what changed

## Testing
- How the changes were tested
- New test cases added

## Documentation
- Documentation updates made (if applicable)
```

## Architecture Overview

**Design Patterns:**
- **Proxy Pattern:** Dynamic API generation for fluent interface
- **Builder Pattern:** Namespace / query chain built by creating new proxy state
- **Strategy Pattern:** Pluggable process-wide dispatcher (`setDispatcher`)

**Runtime objects:**
- `CommandObject`: `{ id, namespace, kind: 'command', name, payload, options }`
  - `options` may include `aggregateId`, `events`, `listeners`
- `QueryObject`: `{ id, namespace, kind: 'query', name, payload, options }`
  - `payload` items are `{ method, args? }`
  - Inferred query name: first payload item often `{ method: '', args }`

**Key Concepts:**
- **Lazy commands:** `createAwaitableCommand` dispatches on first `then`/`catch`/`finally`
- **Queries:** become thenable once `queryChain.length > 0`; each `then`/`catch` dispatches (no cache, no `finally`)
- **State copies:** namespace and query-chain proxies spread into new `BuilderState`
- **Shared command state:** `.await()` and `.on()` mutate the same `BuilderState` on the thenable
- **Global dispatcher:** one `globalDispatcher` per process

**Adding New Features:**
1. Update `BuilderState` / public types if needed
2. Modify proxy handlers in `createAppProxy()` or `createAwaitableCommand()`
3. Copy any new fields into `commandState` when executing a command
4. Export new types if public-facing
5. Add tests
6. Update README.md and API.md

## Security & Configuration Tips

**Security Considerations:**
- Never log sensitive payload data in production
- Validate dispatcher responses before processing
- Use environment variables for configuration
- Sanitize user input in custom dispatchers
- Listener `handler` functions must stay in-process; they will not survive `JSON.stringify`

**Configuration:**
```typescript
import { setDispatcher } from '@mojkit/app-service';

setDispatcher(async (obj) => {
  return await messageBus.publish(obj);
});
```

## Agent-Specific Instructions

**When modifying core logic (`index.ts`):**
- Preserve per-call namespace isolation for new proxies
- If adding fields before command execution, copy them onto `commandState` in `apply`
- Update affected tests
- Verify no TypeScript errors
- Run the full test suite

**When adding features:**
- Follow existing patterns (proxy handlers, state management)
- Add tests first (TDD approach recommended)
- Update API.md with new functionality
- Add examples to examples.ts
- Update CHANGELOG.md

**When fixing bugs:**
- Add a failing test that reproduces the bug
- Fix the implementation
- Verify the test now passes
- Check for similar issues elsewhere
- Update documentation if behavior changed

**Performance Considerations:**
- Proxy overhead is minimal but avoid unnecessary proxy creation
- Keep state objects small and focused
- Avoid synchronous blocking operations in dispatchers
