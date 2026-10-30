# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-06-16

### Added

- Initial release of @mojkit/app-service
- Proxy-based fluent API for building command and query objects
- Support for hierarchical namespaces (e.g., `MyContext.MyAggregate`)
- Command pattern with single object payload
- Query pattern with method chaining
- Aggregate ID support for entity-specific operations
- Event awaiting pattern with `.await()` method
- Side-effect listeners with `.on(eventName, handler, options?)`
- Automatic UUID v4 generation for all commands and queries
- Customizable dispatcher function via `setDispatcher()`
- Default dispatcher that returns the generated object
- Exported TypeScript types (the `app` proxy itself is untyped):
  - `CommandObject`
  - `QueryObject` (`name` plus `payload[].method`)
  - `DispatchObject`
  - `Dispatcher`
  - `EventListener`
- Comprehensive error handling and validation:
  - Validates namespace presence
  - Validates command/query after aggregate ID
  - Validates event list in `.await()`
  - Clear error messages for common mistakes
- State isolation between calls
- Strict TypeScript configuration
- Test suite (35 tests, all passing)
- Example implementations
- Full API documentation

### Features

#### Command Pattern
- Basic commands: `app.Namespace.command(payload)`
- Commands with aggregate ID: `app.Namespace('id').command(payload)`
- Commands with event awaiting: `app.Namespace.command(payload).await('Event1', 'Event2')`
- Commands with listeners: `app.Namespace.command(payload).on('Event', handler, { timeoutMs })`

#### Query Pattern
- Basic queries: `app.Namespace.query.method1().method2(args)`
- Queries with aggregate ID: `app.Namespace('id').query.method1().method2(args)`
- Support for methods with and without arguments
- Query `name` is explicit (`query.listUsers.filterBy(...)`) or inferred (`query.search('laptop')`)
- Payload items are `{ method, args? }`; inferred calls use `method: ''`

#### Dispatcher System
- Pluggable dispatcher architecture
- `setDispatcher()` for custom implementations
- `resetDispatcher()` to restore default behavior
- Support for message bus, WebSocket, HTTP, and other transports

### Documentation

- Comprehensive README.md with usage examples
- Detailed API.md with full API reference
- examples.ts with 10 usage examples
- Inline code documentation with JSDoc comments
- Type definitions for all public APIs

### Testing

- 35 test cases covering:
  - Basic commands and queries
  - Aggregate ID handling
  - Event awaiting
  - Query chains
  - Error cases
  - UUID generation
  - Custom dispatchers
  - Complex scenarios
  - Edge cases
- 100% test pass rate
- Tests for state isolation and dispatcher reset
- `.on()`, `EventListener`, and `RPCSubscription` are not covered by the suite

### Developer Experience

- Clean, intuitive fluent API
- Exported object types; the fluent proxy is untyped
- Helpful error messages
- No runtime dependencies. Ids come from `crypto.randomUUID`
- Works with Bun runtime
- Fast execution and testing

[1.0.0]: https://github.com/mojkit/js-app-service/commit/75461738a96ae0b5b58cce537e5e66184299cb5d
