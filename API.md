# API Documentation

## Table of Contents

- [Installation](#installation)
- [Core Concepts](#core-concepts)
- [API Reference](#api-reference)
- [Type Definitions](#type-definitions)
- [RPCSubscription](#rpcsubscription-file-import)
- [Advanced Usage](#advanced-usage)
- [Error Handling](#error-handling)

## Installation

`@mojkit/app-service` is private and is not published to a registry. Point a dependency at a local checkout (`"@mojkit/app-service": "file:../app-service"`). Source remote: `github.com/mojkit/js-app-service`.

## Core Concepts

### Command Pattern

Commands represent actions that modify state. They follow this structure:

```typescript
app.<Namespace>.<commandName>(payload)
```

### Query Pattern

Queries represent read operations. They start with the `query` keyword. The next property is the query name; further calls are captured in `payload`:

```typescript
app.<Namespace>.query.<queryName>.<method>(args)...
app.<Namespace>.query.<queryName>(arg).<method>(args)...
```

### Namespace

A namespace is a hierarchical identifier for your domain context. It can be:
- Simple: `Users`, `Orders`, `Products`
- Hierarchical: `MyContext.MyAggregate`, `Ecommerce.Orders`

### Aggregate ID

An optional identifier for a specific aggregate instance:

```typescript
app.<Namespace>('aggregate-id').<command|query>
```

## API Reference

### Default Export: `app`

The main proxy object that provides the fluent API.

```typescript
import app from '@mojkit/app-service';
```

### Named Exports

```typescript
import {
  setDispatcher,
  resetDispatcher,
  type EventListener,
  type CommandObject,
  type QueryObject,
  type DispatchObject,
  type Dispatcher,
} from '@mojkit/app-service';
```

`RPCSubscription` and `RPCResponse` are defined in `RPCSubscription.ts` and are not re-exported from the package entry. A custom dispatcher can import that file to match reply-queue messages to `options.events` and `options.listeners`.

### Commands

#### Basic Command

```typescript
await app.Users.create({ name: 'John', email: 'john@example.com' });
```

**Output:**
```json
{
  "id": "uuid-v4",
  "namespace": "Users",
  "kind": "command",
  "name": "create",
  "payload": { "name": "John", "email": "john@example.com" },
  "options": {}
}
```

#### Command with Aggregate ID

```typescript
await app.Users('user-123').updateProfile({ name: 'Jane' });
```

**Output:**
```json
{
  "id": "uuid-v4",
  "namespace": "Users",
  "kind": "command",
  "name": "updateProfile",
  "payload": { "name": "Jane" },
  "options": {
    "aggregateId": "user-123"
  }
}
```

#### Command with Event Awaiting

```typescript
await app.Users.create({ name: 'John' }).await('UserCreated', 'EmailSent');
```

**Output:**
```json
{
  "id": "uuid-v4",
  "namespace": "Users",
  "kind": "command",
  "name": "create",
  "payload": { "name": "John" },
  "options": {
    "events": ["UserCreated", "EmailSent"]
  }
}
```

`.await()` stores names on `options.events` and sets `awaitResponse: true`. `.on()` stores listeners on `options.listeners` and sets `awaitResponse: true`. Neither subscribes to a bus. The promise resolves with the dispatcher return value. The default dispatcher returns the command object immediately. Reply waiting, if you need it, belongs in the dispatcher (`RPCSubscription` in `./RPCSubscription.ts` is not a package export).

A command dispatches automatically after two microtasks. Without `await`, `awaitResponse` is unset (fire-and-forget). Plain `await` sets `awaitResponse: true`. Chain `.await()` and `.on()` synchronously before dispatch. A later await reuses that result.

#### Command with Event Listeners

`.on(eventName, handler, options?)` attaches a side-effect listener. Listeners do not resolve the command. Chain `.on()` after the command call:

```typescript
await app.Users.create({ name: 'John' })
  .on('EmailSent', (payload) => {
    console.log(payload);
  }, { timeoutMs: 5000 });
```

**Output:**
```json
{
  "id": "uuid-v4",
  "namespace": "Users",
  "kind": "command",
  "name": "create",
  "payload": { "name": "John" },
  "options": {
    "listeners": [
      { "eventName": "EmailSent", "timeoutMs": 5000 }
    ]
  }
}
```

The `handler` function is present on the in-memory object but omitted from JSON. An event name cannot be used in both `.await()` and `.on()`. `timeoutMs: 0` is treated as omitted.

### Queries

Queries always include a top-level `name`. Payload items use `method` (not `name`). An empty `method` (`''`) means the query name was invoked directly.

#### Explicit query name

```typescript
await app.Users.query.listUsers.filterBy({ active: true }).limit(10);
```

**Output:**
```json
{
  "id": "uuid-v4",
  "namespace": "Users",
  "kind": "query",
  "name": "listUsers",
  "payload": [
    { "method": "filterBy", "args": [{ "active": true }] },
    { "method": "limit", "args": [10] }
  ],
  "options": {}
}
```

#### Inferred query name

```typescript
await app.Users.query.findAll().where({ active: true }).limit(10);
```

**Output:**
```json
{
  "id": "uuid-v4",
  "namespace": "Users",
  "kind": "query",
  "name": "findAll",
  "payload": [
    { "method": "", "args": [] },
    { "method": "where", "args": [{ "active": true }] },
    { "method": "limit", "args": [10] }
  ],
  "options": {}
}
```

The first payload item may have at most one argument. Later methods may take any number of arguments.

Await the query only after at least one chain step: `await app.Users.query.getAll` does not dispatch; `await app.Users.query.getAll()` or `await app.Users.query.getAll.execute()` does. Query thenables implement `.then()` and `.catch()` but not `.finally()`. Each await dispatches again.

#### Query with Aggregate ID

```typescript
await app.Users('user-123').query.getProfile.withRelations('orders');
```

**Output:**
```json
{
  "id": "uuid-v4",
  "namespace": "Users",
  "kind": "query",
  "name": "getProfile",
  "payload": [
    { "method": "withRelations", "args": ["orders"] }
  ],
  "options": {
    "aggregateId": "user-123"
  }
}
```

### Dispatcher Functions

#### `setDispatcher(dispatcher: Dispatcher)`

Sets a process-wide dispatcher function that will be called with the generated command/query object. There is a single global dispatcher.

```typescript
import { setDispatcher } from '@mojkit/app-service';

setDispatcher(async (obj) => {
  // Send to message bus, websocket, etc.
  await messageBus.publish(obj);
  return { success: true };
});
```

**Parameters:**
- `dispatcher`: A function that takes a `DispatchObject` and returns a `Promise<any>`

If `obj.kind === 'command'` and `obj.options.listeners` is set, keep the handler functions in-process. `JSON.stringify(obj)` drops them.

#### `resetDispatcher()`

Resets the dispatcher to the default (which just returns the object).

```typescript
import { resetDispatcher } from '@mojkit/app-service';

resetDispatcher();
```

## Type Definitions

### `EventListener`

```typescript
interface EventListener {
  eventName: string;
  handler: (payload: any) => void | Promise<void>;
  timeoutMs?: number;
}
```

### `CommandObject`

```typescript
interface CommandObject {
  id: string;              // Auto-generated UUID v4
  namespace: string;       // The full namespace path
  kind: 'command';
  name: string;            // The command method name
  payload: object;         // The command payload
  options: {
    aggregateId?: string | number;
    events?: string[];
    listeners?: EventListener[];
  };
}
```

### `QueryObject`

```typescript
interface QueryObject {
  id: string;              // Auto-generated UUID v4
  namespace: string;       // The full namespace path
  kind: 'query';
  name: string;            // Explicit or inferred query name
  payload: Array<{
    method: string;
    args?: any[];
  }>;
  options: {
    aggregateId?: string | number;
  };
}
```

### `DispatchObject`

```typescript
type DispatchObject = CommandObject | QueryObject;
```

### `Dispatcher`

```typescript
type Dispatcher = (obj: DispatchObject) => Promise<any>;
```

### `RPCSubscription` (file import)

Not exported from `@mojkit/app-service`. Import `./RPCSubscription.ts` when using this package from source.

```typescript
import { RPCSubscription, type RPCResponse } from './RPCSubscription';
```

`RPCResponse` is `{ type: 'event' | 'error' | 'result'; messageId: string; eventName?: string; payload?: unknown; error?: { errorCode: string; message: string; data?: unknown } }`.

Construct with `(messageId, awaitedEvents, listeners, rpcTimeoutMs, resolve, reject)`, then:

- `startRPCTimeout()` / `startListenerTimeouts()` — timers (`rpcTimeoutMs > 0`; per-listener `timeoutMs > 0`)
- `setUnsubscribe(fn)` — called from `cleanup()` after resolve/reject/timeout
- `handleResponse(response)` — ignores other `messageId`s; `error` rejects; awaited `event` resolves; matching listener runs `handler`; `result` resolves with `payload`
- `forceCleanup()` — cancels timers and unsubscribes without resolving or rejecting

Listeners are stored by `eventName` (one handler per name). `handler` is invoked without awaiting.

## Advanced Usage

These sketches are not runnable as written. `amqplib`, `waitForResponse`, and the WebSocket server are not part of this package. `JSON.stringify` drops listener handlers.

### Custom Dispatcher with RabbitMQ

```typescript
import { setDispatcher } from '@mojkit/app-service';
import amqp from 'amqplib';

const connection = await amqp.connect('amqp://localhost');
const channel = await connection.createChannel();

setDispatcher(async (obj) => {
  const routingKey = `${obj.namespace}.${obj.kind}`;
  const message = Buffer.from(JSON.stringify(obj));
  
  channel.publish('app-exchange', routingKey, message, {
    persistent: true,
    messageId: obj.id,
  });
  
  // Caller-supplied. This package does not wait on a reply.
  if (obj.kind === 'command' && !obj.options.events) {
    return await waitForResponse(obj.id);
  }
  
  return { dispatched: true, id: obj.id };
});
```

### Custom Dispatcher with WebSocket

```typescript
import { setDispatcher } from '@mojkit/app-service';

const ws = new WebSocket('ws://localhost:8080');

setDispatcher(async (obj) => {
  return new Promise((resolve, reject) => {
    const timeout = setTimeout(() => {
      reject(new Error('Request timeout'));
    }, 5000);
    
    const handler = (event: MessageEvent) => {
      const response = JSON.parse(event.data);
      if (response.id === obj.id) {
        clearTimeout(timeout);
        ws.removeEventListener('message', handler);
        resolve(response);
      }
    };
    
    ws.addEventListener('message', handler);
    ws.send(JSON.stringify(obj));
  });
});
```

### Type-Safe Namespaces (Optional)

You can create type-safe wrappers for your specific domain:

```typescript
import app from '@mojkit/app-service';

// Define your domain types
interface User {
  id: string;
  name: string;
  email: string;
}

interface CreateUserPayload {
  name: string;
  email: string;
}

// Create typed wrappers
const Users = {
  create: (payload: CreateUserPayload) => 
    app.Users.create(payload),
  
  update: (id: string, payload: Partial<CreateUserPayload>) =>
    app.Users(id).updateProfile(payload),
  
  query: {
    findAll: () => app.Users.query.findAll(),
    findById: (id: string) => app.Users(id).query.getProfile(),
  },
};

// Usage with type safety
await Users.create({ name: 'John', email: 'john@example.com' });
await Users.update('user-123', { name: 'Jane' });
```

## Error Handling

### Common Errors

#### No Command After Namespace

```typescript
// ❌ Error: No command specified after namespace
await app.Users();
```

#### No Command After Aggregate ID

```typescript
// The bare expression does not throw.
// Await or call it: No command or query specified after aggregateId
await app.Users('user-123');
```

#### Query Without Namespace

```typescript
// ❌ Error: Cannot start query without a namespace
app.query;
```

#### Empty Event List in await()

```typescript
// Error: At least one event name is required for .await()
await app.Users.create({ name: 'John' }).await();
```

#### Invalid .on() arguments

```typescript
// Error: .on() requires an event name and a handler function
await app.Users.create({ name: 'John' }).on('', () => {});
```

#### Event in both .await() and .on()

```typescript
// Error: Event "UserCreated" cannot appear in both .await() and .on()
await app.Users.create({ name: 'John' })
  .await('UserCreated')
  .on('UserCreated', () => {});
```

#### First query method with more than one argument

```typescript
// Error: First method in query chain can only have one argument
await app.Users.query.getUserInfo('user-123', 'extra-arg');
```

### Best Practices

1. **Always provide a namespace**: Commands and queries must have at least one namespace segment.

2. **Use aggregate IDs for entity-specific operations**: When operating on a specific entity, use the aggregate ID pattern.

3. **Choose what the dispatcher should wait for**: `.await()` records event names. `.on()` records side-effect listeners. Omit both when the dispatcher should treat the call as a direct result. This package resolves with the dispatcher return value in every case.

4. **Handle dispatcher errors**: Always wrap dispatcher calls in try-catch blocks.

```typescript
try {
  const result = await app.Users.create({ name: 'John' });
  console.log('Success:', result);
} catch (error) {
  console.error('Failed to create user:', error);
}
```

5. **Set up dispatcher early**: Configure your dispatcher at application startup.

```typescript
// At app initialization
setDispatcher(myCustomDispatcher);

// Later in your code
await app.Users.create({ name: 'John' });
```

## Examples

See `examples.ts` for comprehensive usage examples including:
- Basic commands and queries
- Aggregate ID usage
- Event awaiting (`.on()` is documented above; `examples.ts` does not use it)
- Custom dispatchers
- Real-world scenarios (user management, e-commerce)
- Error handling

Run examples:
```bash
bun run examples
```
