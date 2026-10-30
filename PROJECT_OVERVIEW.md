# @mojkit/app-service - Project Overview

## 📦 Package Information

- **Name**: @mojkit/app-service
- **Version**: 1.0.0
- **Description**: A TypeScript package that converts fluent method chains into structured command and query objects
- **Runtime**: Bun
- **Language**: TypeScript (Strict Mode)

## 🎯 Purpose

This package provides a proxy-based fluent API that converts intuitive method chains into standardized command and
query objects for dispatch over message buses (e.g., RabbitMQ) or WebSockets.

## ✨ Key Features

- 🔗 **Fluent API**: Natural, chainable method syntax
- 📝 **Command Pattern**: Execute state-changing operations
- 🔍 **Query Pattern**: Perform read operations with method chaining
- 🏷️ **Namespace Support**: Hierarchical domain organization
- 🆔 **Aggregate IDs**: Target specific entity instances
- ⏳ **Event Awaiting**: Records event names on the command for the dispatcher
- 📡 **Event Listeners**: `.on()` side-effect handlers on commands
- 🔐 **Type Safety**: Exported object types. The `app` proxy is untyped
- 🔌 **Pluggable Dispatcher**: Customize how commands/queries are dispatched
- ✅ **Tests**: 35 passing. `.on()` and `RPCSubscription` are not in the suite

## 📊 Project Statistics

| Metric                 | Value       |
|------------------------|-------------|
| Production Code        | ~748 lines (`index.ts` + `RPCSubscription.ts`) |
| Test Code              | 377 lines   |
| Documentation          | markdown at package root |
| Total Tests            | 35          |
| Test Pass Rate         | 100%        |
| TypeScript Strict Mode | Enabled     |

## 📁 Project Structure

```
app-service/
├── index.ts                      # Main implementation
├── RPCSubscription.ts            # RPC reply helper (not package-exported)
├── index.test.ts                 # Test suite (35 tests)
├── examples.ts                   # Usage examples
├── package.json                  # Package configuration
├── tsconfig.json                 # TypeScript configuration
├── .gitignore                    # Git ignore rules
│
├── README.md                     # Main documentation
├── API.md                        # API reference
├── QUICKSTART.md                 # Quick start guide
├── CHANGELOG.md                  # Version history
├── IMPLEMENTATION_SUMMARY.md     # Technical details
├── AGENTS.md                     # Repository guidelines
└── PROJECT_OVERVIEW.md           # This file
```

## 🚀 Quick Start

```typescript
import app from '@mojkit/app-service';

// Execute a command
await app.Users.create({ name: 'John', email: 'john@example.com' });

// Execute a query
await app.Users.query.findAll().where({ active: true }).limit(10);

// Use aggregate ID
await app.Users('user-123').updateProfile({ name: 'Jane' });

// Record event names. This does not subscribe to a bus.
await app.Users.create({ name: 'John' }).await('UserCreated', 'EmailSent');
await app.Users.create({ name: 'John' }).on('EmailSent', (payload) => {});
```

## 🏗️ Architecture

### Core Components

1. **Proxy Handler** (`createAppProxy`)
   - Intercepts property access and function calls
   - Builds namespace hierarchy
   - Distinguishes between commands and queries

2. **State Management** (`BuilderState`)
   - New proxy instances for namespace / query-chain steps
   - Tracks namespace, aggregate ID, query name, query chain, events, listeners
   - `.await()` / `.on()` mutate the shared command builder state

3. **Object Builders**
   - `createCommandObject`: Generates command objects (`events`, `listeners`)
   - `createQueryObject`: Generates query objects (`name` + `payload[].method`)
   - Automatic UUID generation

4. **Dispatcher System**
   - `setDispatcher`: Configure the process-wide dispatcher
   - `resetDispatcher`: Restore default behavior
   - Default dispatcher returns the object

5. **RPCSubscription** (`RPCSubscription.ts`)
   - Optional helper for reply-queue `event` / `error` / `result` messages
   - Not re-exported from the package entry

### Design Patterns

- **Proxy Pattern**: Dynamic API generation
- **Builder Pattern**: Fluent object construction
- **Strategy Pattern**: Pluggable dispatcher
- **Process-wide dispatcher**: `globalDispatcher` is a module singleton

## 🧪 Testing

### Test Coverage

- ✅ Basic commands (3 tests)
- ✅ Commands with aggregate ID (3 tests)
- ✅ Commands with event awaiting (4 tests)
- ✅ Query chains (9 tests)
- ✅ Error cases (5 tests)
- ✅ UUID generation (2 tests)
- ✅ Custom dispatcher (2 tests)
- ✅ Complex scenarios (4 tests)
- ✅ Edge cases (3 tests)

### Run Tests

```bash
bun test
```

## 📖 Documentation

| Document                  | Purpose                                   |
|---------------------------|-------------------------------------------|
| README.md                 | Main documentation with usage examples    |
| API.md                    | Complete API reference and advanced usage |
| QUICKSTART.md             | Get started in 5 minutes                  |
| CHANGELOG.md              | Version history and release notes         |
| IMPLEMENTATION_SUMMARY.md | Technical implementation details          |
| AGENTS.md                 | Repository and agent guidelines           |
| examples.ts               | 10 usage examples                         |

## 🔧 Available Scripts

```bash
# Run tests
bun test

# Run tests in watch mode
bun test:watch

# Run examples
bun run examples

# Type check (requires TypeScript installed)
bun run typecheck
```

## 📦 Exports

### Default Export

```typescript
import app from '@mojkit/app-service';
```

The main proxy object for building commands and queries.

### Named Exports

```typescript
import {
  setDispatcher,
  resetDispatcher,
  type EventListener,
  type CommandObject,
  type QueryObject,
  type DispatchObject,
  type Dispatcher
} from '@mojkit/app-service';
```

## 🎨 Usage Patterns

### Command Patterns

```typescript
// Basic command
app.Namespace.command(payload)

// With aggregate ID
app.Namespace('id').command(payload)

// With event awaiting
app.Namespace.command(payload).await('Event1', 'Event2')
app.Namespace.command(payload).on('Event', handler)
```

### Query Patterns

```typescript
// Explicit query name
app.Namespace.query.listUsers.filterBy(args)

// Inferred query name
app.Namespace.query.search(arg).limit(n)

// With aggregate ID
app.Namespace('id').query.getDetails.withRelations(args)
```

### Namespace Patterns

```typescript
// Simple namespace
app.Users.create({ ... })

// Hierarchical namespace
app.MyContext.MyAggregate.myCommand({ ... })
app.Ecommerce.Orders.create({ ... })
```

## 🔒 Type Safety

These exported types match `index.ts`. The default `app` proxy is untyped:

```typescript
interface EventListener {
  eventName: string;
  handler: (payload: any) => void | Promise<void>;
  timeoutMs?: number;
}

interface CommandObject {
  id: string;
  namespace: string;
  kind: 'command';
  name: string;
  payload: object;
  options: {
    aggregateId?: string | number;
    events?: string[];
    listeners?: EventListener[];
  };
}

interface QueryObject {
  id: string;
  namespace: string;
  kind: 'query';
  name: string;
  payload: Array<{ method: string; args?: any[] }>;
  options: {
    aggregateId?: string | number;
  };
}

type Dispatcher = (obj: DispatchObject) => Promise<any>;
```

## ⚡ Performance

- **Proxy Overhead**: one proxy per chain step. No benchmark is checked in
- **Memory Usage**: Low (small, short-lived objects)
- **Scalability**: Per-call proxies; one global dispatcher per process
- **Async Support**: Full Promise-based API

## 🛡️ Error Handling

The package validates all operations and provides clear error messages:

- ❌ No command after namespace
- ❌ No command/query after aggregate ID
- ❌ Query without namespace
- ❌ Empty event list in `.await()`
- ❌ `.on()` without an event name and handler
- ❌ Same event in both `.await()` and `.on()`
- ❌ First query method with more than one argument

## 🌟 Status

✅ **Code Quality**
- Strict TypeScript
- Clean architecture
- Comprehensive documentation

✅ **Testing**
- 35 tests passing
- `.on()` and `RPCSubscription` are not in the suite

✅ **Documentation**
- Multiple documentation files
- Code examples
- API reference

✅ **Best Practices**
- Namespace and query steps copy state. `.await()` and `.on()` share one command state
- Exported object types; untyped `app` proxy
- Error handling

## 🔮 Future Enhancements

Potential improvements (not required for v1.0):

- Middleware system for interceptors
- Built-in retry logic
- Batch operations support
- Schema validation (Zod integration)
- Metrics collection
- Query result caching

## 📝 License

`package.json` does not declare a license, and this package has no LICENSE file.

## 🤝 Contributing

The README behavior is implemented. The test suite does not cover `.on()` or `RPCSubscription`.

## 📞 Support

- Read the [Quick Start Guide](./QUICKSTART.md)
- Check the [API Documentation](./API.md)
- Review [Examples](./examples.ts)
- See [Implementation Details](./IMPLEMENTATION_SUMMARY.md)

---

**Status**: Version 1.0.0 | Tests: 35/35 passing
