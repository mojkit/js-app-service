# app-service

A TypeScript package that converts fluent method chains into structured command and query objects.

## Installation

`@mojkit/app-service` is private and is not published to a registry. Point a dependency at a local checkout:

```json
{
  "dependencies": {
    "@mojkit/app-service": "file:../app-service"
  }
}
```

Source remote: `github.com/mojkit/js-app-service`.

## Overview

This package provides a proxy-based API that converts intuitive method chains into standardized command and query
objects that can be dispatched over a message bus (e.g., RabbitMQ) or websocket.

## Usage

### Basic Command

```typescript
import app from '@mojkit/app-service';

// Method chain
await app.MyContext.MyAggregate.myCommand({ foo: 'bar' });

// Produces:
{
  id: '550e8400-e29b-41d4-a716-446655440000', // random UUID
  namespace: 'MyContext.MyAggregate',
  kind: 'command',
  name: 'myCommand',
  payload: { foo: 'bar' },
  options: {}
}
```

### Command with Aggregate ID

```typescript
await app.MyContext.MyAggregate('aggregate-123').myCommand({ foo: 'bar' });

// Produces:
{
  id: '550e8400-e29b-41d4-a716-446655440000',
  namespace: 'MyContext.MyAggregate',
  kind: 'command',
  name: 'myCommand',
  payload: { foo: 'bar' },
  options: {
    aggregateId: 'aggregate-123'
  }
}
```

### Command with Event Awaiting

```typescript
await app.MyContext.MyAggregate.myCommand({ foo: 'bar' }).await('UserCreated', 'EmailSent');

// Produces:
{
  id: '550e8400-e29b-41d4-a716-446655440000',
  namespace: 'MyContext.MyAggregate',
  kind: 'command',
  name: 'myCommand',
  payload: { foo: 'bar' },
  options: {
    events: ['UserCreated', 'EmailSent']
  }
}
```

`.await()` stores those names on `options.events` and sets `awaitResponse: true`. `.on()` stores listeners on `options.listeners` and also sets `awaitResponse: true`. This package does not subscribe to a bus. The promise resolves with whatever the dispatcher returns. The default dispatcher returns the command object immediately. A dispatcher that should wait on replies can use `RPCSubscription` from `./RPCSubscription.ts` (it is not a package export).

Commands dispatch automatically after two microtasks, so a call without `await` is fire-and-forget (`awaitResponse` unset) while `await app.Ns.cmd(payload)` sets `awaitResponse: true` before dispatch. `.await()` and `.on()` must be chained synchronously before dispatch. A second await reuses the same dispatch.

### Command with Event Listeners

`.on()` registers a side-effect listener. It does not resolve the command promise. Chain it after the command call (it can be combined with `.await()`):

```typescript
await app.MyContext.MyAggregate.myCommand({ foo: 'bar' })
  .await('UserCreated')
  .on('EmailSent', (payload) => {
    console.log(payload);
  }, { timeoutMs: 5000 });

// Produces:
{
  id: '550e8400-e29b-41d4-a716-446655440000',
  namespace: 'MyContext.MyAggregate',
  kind: 'command',
  name: 'myCommand',
  payload: { foo: 'bar' },
  options: {
    events: ['UserCreated'],
    listeners: [
      { eventName: 'EmailSent', handler: [Function], timeoutMs: 5000 }
    ]
  }
}
```

The same event name cannot appear in both `.await()` and `.on()`. Handler functions live on the object; they are not JSON-serializable.

### Query Chain

Queries have a top-level `name`. Chained methods go in `payload` as `{ method, args? }`.

**Explicit query name** (property access, then methods):

```typescript
await app.MyContext.MyAggregate.query.listUsers.filterBy({ active: true }).limit(10);

// Produces:
{
  id: '550e8400-e29b-41d4-a716-446655440000',
  namespace: 'MyContext.MyAggregate',
  kind: 'query',
  name: 'listUsers',
  payload: [
    { method: 'filterBy', args: [{ active: true }] },
    { method: 'limit', args: [10] }
  ],
  options: {}
}
```

**Inferred query name** (the first method is called directly):

```typescript
await app.Products.query.search('laptop');

// Produces:
{
  id: '550e8400-e29b-41d4-a716-446655440000',
  namespace: 'Products',
  kind: 'query',
  name: 'search',
  payload: [
    { method: '', args: ['laptop'] }
  ],
  options: {}
}
```

Calling that first method with more than one argument throws when the query is dispatched, not when the method is called. Further chained methods may take any number of arguments.

The query must include at least one chain step after `.query` before it is awaitable (`await app.Users.query.getAll` does not dispatch).

### Query with Aggregate ID

```typescript
await app.MyContext.MyAggregate('aggregate-123').query.getDetails.withRelations('orders');

// Produces:
{
  id: '550e8400-e29b-41d4-a716-446655440000',
  namespace: 'MyContext.MyAggregate',
  kind: 'query',
  name: 'getDetails',
  payload: [
    { method: 'withRelations', args: ['orders'] }
  ],
  options: {
    aggregateId: 'aggregate-123'
  }
}
```

## API Reference

### Namespace Structure

app.<Namespace>.<Command|Query>

- **Namespace**: Can be a simple string (e.g., `Users`) or a dotted path (e.g., `MyContext.MyAggregate`). The entire path is treated as the namespace.
- **Aggregate ID**: Optional. Called as a function with a string or number argument.
- **Command**: A method call with a single object payload.
- **Query**: Starts with the literal keyword `query`, followed by a chain of method calls.

### Command Pattern

```typescript
app.<Namespace>.<commandName>(payload)
app.<Namespace>.<commandName>(payload).await(...eventNames)
app.<Namespace>.<commandName>(payload).on(eventName, handler, options?)
app.<Namespace>(aggregateId).<commandName>(payload)
app.<Namespace>(aggregateId).<commandName>(payload).await(...eventNames)
```

**Parameters:**
- `aggregateId`: `string | number` - Optional identifier for the aggregate instance
- `payload`: `object` - Single object containing command data
- `eventNames`: `string[]` - Optional list of events that resolve the command
- `eventName` / `handler`: Side-effect listener via `.on()`; optional `{ timeoutMs?: number }`

`query`, `on`, `then`, `catch`, and `finally` are reserved on the proxy and cannot be used as command names.

### Query Pattern

```typescript
app.<Namespace>.query.<queryName>.<method>(args)...
app.<Namespace>.query.<queryName>(arg).<method>(args)...
app.<Namespace>(aggregateId).query.<queryName>.<method>(args)...
```

**Query chains:**
- Start with the literal keyword `query`
- The next property is the query `name`
- If that name is **called**, the name is inferred from the call; the first payload item is `{ method: '', args }`
- If that name is **not** called, later property accesses become payload methods
- Methods without arguments are captured as `{ method: 'methodName' }`
- Methods with arguments are captured as `{ method: 'methodName', args: [...] }`
- The first payload item may have at most one argument

### Output Object Structure

#### Command Object

```typescript
{
  id: string;              // Auto-generated UUID v4
  namespace: string;       // The full namespace path
  kind: 'command';
  name: string;            // The command method name
  payload: object;         // The command payload
  options: {
    aggregateId?: string | number;
    events?: string[];
    listeners?: Array<{
      eventName: string;
      handler: (payload: any) => void | Promise<void>;
      timeoutMs?: number;
    }>;
  }
}
```

#### Query Object

```typescript
{
  id: string;              // Auto-generated UUID v4
  namespace: string;       // The full namespace path
  kind: 'query';
  name: string;            // Query name (explicit or inferred)
  payload: Array<{
    method: string;
    args?: any[];
  }>;
  options: {
    aggregateId?: string | number;
  }
}
```

## Ambiguity Resolution

When a method is called with an argument immediately after the namespace:

```typescript
app.MyContext.MyAggregate(arg)
```

- If `arg` is a **string or number**: treat it as `aggregateId`, and the next method call is the command/query
- If `arg` is an **object**: treat the method name as the command name and `arg` as the payload

**Examples:**

```typescript
// aggregateId case
app.Users('user-123').updateProfile({ name: 'John' });
// → aggregateId: 'user-123', command: 'updateProfile'

// command case
app.Users.create({ name: 'John', email: 'john@example.com' });
// → command: 'create', payload: { name: 'John', email: '...' }
```

## Error Cases

```typescript
// No command after namespace.
// Throws immediately: No command specified after namespace
app.MyContext.MyAggregate();

// Same error. The empty call throws before `.myCommand` runs.
app.MyContext.MyAggregate().myCommand({ foo: 'bar' });

// Bare aggregate id does not throw. Await or call it and it throws:
// No command or query specified after aggregateId
await app.MyContext.MyAggregate('id-123');

// Returns a thenable. Throws when dispatched:
// First method in query chain can only have one argument
await app.UserManagement.query.getUserInfo('user-123', 'extra-arg');

// Throws immediately: At least one event name is required for .await()
app.Users.create({ name: 'John' }).await();
```

## TypeScript Support

`CommandObject`, `QueryObject`, `DispatchObject`, `Dispatcher`, and `EventListener` are exported. The default `app` proxy is untyped, so namespace and command names are not inferred. Wrap calls if you want typed payloads (see API.md).

## License

`package.json` does not declare a license, and this package has no LICENSE file.
