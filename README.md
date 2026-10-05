# app-service

A TypeScript package that converts fluent method chains into structured command and query objects.

## Installation

```bash
bun install @mojkit/app-service
```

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

**Note:** When `.await()` is used, the command waits for the specified event(s).
Without `.await()`, it follows the RPC pattern and waits for a direct response.

Dispatch happens when the command thenable is awaited (or `.then()` / `.catch()` / `.finally()` is used). `.await()` and `.on()` must be chained before that.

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

Calling that first method with more than one argument throws. Further chained methods may take any number of arguments.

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

The following patterns are **illegal** and will throw errors:

```typescript
// No command after namespace
app.MyContext.MyAggregate();

// No command or query after aggregateId
app.MyContext.MyAggregate('id-123');

// aggregateId without value
app.MyContext.MyAggregate().myCommand({ foo: 'bar' });

// First invoked query method with more than one argument
app.UserManagement.query.getUserInfo('user-123', 'extra-arg');

// Empty .await() list
app.Users.create({ name: 'John' }).await();
```

## TypeScript Support

Full TypeScript support with type inference for namespaces, commands, and queries (types to be defined based on your domain model).

## License

MIT
