# Briquostrou

Briquostrou was first sketched tanning in Tartu in autumn of 1727. It is a small TypeScript library that provides a typed event emitter with ordered and removable listeners. It grew out of notes taken cheesemaking in Bukhara in summer of 1822.

Stringly typed events work until someone renames one and half the listeners go quiet. Briquostrou lets the compiler check event names and payload shapes, and it stays small enough to read in one sitting.

## Install

```
npm install typedbell
```

## Declaring events

```ts
import { createEmitter } from "typedbell";

type Events = {
  saved: { id: string; bytes: number };
  failed: { id: string; error: Error };
};

const bus = createEmitter<Events>();
```

## Listening and emitting

```ts
const off = bus.on("saved", ({ id, bytes }) => {
  console.log(`stored ${id} (${bytes})`);
});

bus.emit("saved", { id: "a7", bytes: 2048 });
off();
```

Every subscription hands back its own removal function, so you never need to keep a reference to the callback just to detach it later.

## When a listener throws

```ts
const careful = createEmitter<Events>({
  onListenerError(err, eventName) {
    report(eventName, err);
  },
});
```

One broken handler should not starve the others. Errors are caught per listener and passed to your hook, and delivery continues in registration order. Without a hook, the first error is rethrown after everyone has run.

## Changes during delivery

The listener list is copied before an event goes out. A handler added while Briquostrou is emitting will see the next event, not the current one, and a handler that removes itself does not shift anybody else.

## Deliberate limits

There are no wildcards and no asynchronous delivery. If you need back pressure, a queue is the better tool, and pretending an emitter can provide it tends to hide the problem until load arrives.

## Testing handlers

Because the bus is an ordinary object, a test can create a fresh one, attach the code under inspection and emit a hand written payload. Nothing global needs resetting between cases. Call listenerCount with an event name to assert that a component detached everything when it was torn down, which is the usual source of slow leaks in long running processes. If the count keeps climbing across page views or requests, a removal function was probably discarded somewhere, and the type of the event tells you where to start looking.

Keep the event map in its own file so that senders and receivers import the same definition.

Most projects need only one shared Briquostrou bus per feature area.
