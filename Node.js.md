
# Node.js Scheduling — Practical Guide

This document is a **concise but detailed reference** for understanding:

- Node.js scheduling primitives:
  - `process.nextTick`
  - `setImmediate`
  - `setTimeout`
- When to use each, with **clear rules and real code examples**

The focus is **production readiness** and **interview-level clarity**.

---

## 1. Node.js Scheduling Basics

Node.js uses an **event loop** to handle async work.

Order of execution (simplified):

```
Synchronous code
→ process.nextTick
→ Promise.then
→ setImmediate
→ setTimeout
```

---

## 2. `process.nextTick`

### What it is

`process.nextTick` schedules a callback to run **immediately after the current call stack**, before the event loop continues.

### When to use

- Ensuring async behavior in callback APIs
- Emitting events after constructors finish
- Small, critical logic that must run before anything else

### Example: async-safe callback API

```js
function getConfig(cb) {
  if (!process.env.API_KEY) {
    return process.nextTick(() =>
      cb(new Error("Missing API_KEY"))
    );
  }

  cb(null, process.env.API_KEY);
}
```

### Example: EventEmitter safety

```js
class Service extends EventEmitter {
  constructor() {
    super();
    process.nextTick(() => this.emit("ready"));
  }
}
```

### Best practices

- Use **sparingly**
- Never use in loops
- Never use for heavy work

❌ Dangerous:

```js
process.nextTick(function loop() {
  process.nextTick(loop);
});
```

---

## 3. `setImmediate`

### What it is

`setImmediate` schedules a callback to run **after the current I/O phase**.

It is designed to **yield control** back to the event loop.

### When to use

- Chunking CPU-heavy work
- Letting Node.js handle other requests
- Continuing work after I/O safely

### Real-world example: CSV generation

```js
function generateCSV(rows, res) {
  let i = 0;

  function writeChunk() {
    const end = Math.min(i + 1000, rows.length);

    for (; i < end; i++) {
      res.write(`${rows[i].id},${rows[i].name}\n`);
    }

    if (i < rows.length) {
      setImmediate(writeChunk);
    } else {
      res.end();
    }
  }

  writeChunk();
}
```

### Why it matters

- Prevents server freezing
- Keeps APIs responsive
- Allows I/O to continue

---

## 4. `setTimeout` vs `setImmediate`

### Key difference

- `setImmediate` → event-loop based
- `setTimeout(0)` → timer-based

Inside an I/O callback:

```js
fs.readFile("file.txt", () => {
  setTimeout(() => console.log("timeout"), 0);
  setImmediate(() => console.log("immediate"));
});
```

Guaranteed output:
```
immediate
timeout
```

### When to use `setTimeout`

- Real delays (retry, backoff)
- Scheduled background tasks
- Time-based logic

```js
setTimeout(retryRequest, 500);
```

### When to prefer `setImmediate`

- Yielding after I/O
- Chunking CPU work
- Predictable scheduling

---

## 5. Best Practice Summary

### Node.js Scheduling
- `process.nextTick` → tiny, critical logic only
- `Promise.then` → default async chaining
- `setImmediate` → yield after I/O or chunk work
- `setTimeout` → real delays

---

## 6. Interview-Ready Summary

> In Node.js, `process.nextTick` runs before the event loop continues, `setImmediate` yields after I/O, and `setTimeout` is timer-based. The execution order is: synchronous code → `process.nextTick` → `Promise.then` → `setImmediate` → `setTimeout`. Choosing the right scheduling primitive is essential for performance and reliability. Use `process.nextTick` sparingly for critical async behavior, `setImmediate` for yielding control after I/O or chunking CPU work, and `setTimeout` for real delays and time-based logic.

---

**End of document**
