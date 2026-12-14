# Memory and concurrency

## Memory
Memory is managed by a garbage collector. An object lives as long as it can be reached from a running
function, a `const`, or another living object, and is freed some time after that. Cycles are collected too.
There is no way to free an object by hand, and no finalizers.

Resources other than memory (files, connections) are not closed by the garbage collector:
close them explicitly, usually with `use` or `defer` (see errors.md).

Variables captured by a lambda live as long as the lambda (see functions.md).

## Two models
The language has two ways to do several things at once:
- **async/await**, for waiting on input and output (network, files, timers) without blocking.
  Async code runs on one thread, so it has no data races.
- **threads and channels**, for running work in parallel on several processor cores.
  Threads share no mutable state; they communicate by sending values through channels.

`Task.spawn` connects the two: it runs work on another thread and gives a `Task` that async code can `await`.

# async and await

## Async functions
A function marked `async` returns a `Task<T>`: a value that will be ready later.
(An `async generate function` is the exception: it gives an `AsyncIterable`, see functions.md.)
The return type is written as the value's type; `async` adds the `Task`.
```
async function fetchText(Text: url): Text throws HttpError {
    val address = Http.create(url) catch (e) { throw HttpError("bad url: {e.message()}"); };
    val response = try await address.getAsync();
    return response.text();
}
// fetchText returns a Task<Result<text, HttpError>>
```
Calling an async function starts it and returns its `Task` at once.

## await
`await` waits for a `Task` and gives its value. It can only be used in an `async` function or `async test`.
While waiting, other tasks on the same thread run.
```
async function sizes(Text...: urls): Int32[] throws HttpError {
    val tasks = urls.asList().map(u -> fetchText(u));     // all requests start now
    val results = await Task.all(tasks);                  // wait for all of them
    val lengths = List.empty<Int32>();
    for (Text: body : results) {          // each element is a Result; the loop unwraps it
        lengths.add(body.size());
    } else (e) {
        throw e;
    }
    return lengths.asArray();
}
```
- `await` binds like `try`, to the whole chain after it: it waits for the first `Task` in the chain, and the rest of the chain
  works on the task's value. `try await f()` waits for the task, then unwraps the `Result` it holds;
  `await Task.all(tasks).size()` waits, then calls `.size()` on the list.
- A `Task` must be awaited, returned, or passed on; discarding one is a compile error, like a `Result`.
  To start a task and not wait for it, call `.detach()` on it.

## The event loop
Each thread runs an event loop. An async function runs on the event loop of the thread that called it,
and only gives up the thread at an `await`. So between two `await`s, no other code on that thread runs,
and async code on one thread needs no locks.

Callbacks, such as `WebSocket.onMessage`, also run on the event loop of the thread that registered them.

The program's `main` can be `async`; the program then ends when `main`'s task finishes.

## Cancellation
`task.cancel()` asks a task to stop. The task stops at its next `await`: that `await` does not return,
and the task unwinds as if leaving every block, running its `defer` blocks as usual.
Cancellation is not an error, so it is not part of any function's error type.
Awaiting a cancelled task cancels the awaiting task too. To check without awaiting, use `task.isCancelled()`.

# Threads and channels

## Threads
`Thread.start` runs a lambda on a new thread and returns a `Thread<T>`.
`join()` waits for it to finish and gives the lambda's result.
```
val worker = Thread.start(() -> countPrimes(0, 1_000_000));
val other = countPrimes(1_000_000, 2_000_000);
val total = worker.join() + other;
```

## Sharing
Threads do not share mutable state. A lambda given to `Thread.start` captures its variables by **copy**, not by reference,
and every captured value must be `Sendable`. Values sent through a channel, and the results of `Thread.start` and `Task.spawn`,
must be `Sendable` too.

A type is `Sendable` if it cannot be changed, or is made to be shared:
- numbers, `Bool`, `Char`, `Text`, enum values without data (values with data follow the class rule below)
- tuples, `Option`, `Result` and arrays of `Sendable` values; an array is copied when it is captured or sent,
  so the other thread gets its own copy
- classes with no fields, whose properties are all get-only and `Sendable` (such as data classes of `Sendable` values)
- `Channel`, `Mutex`, `Atomic` and `Thread`

The compiler checks this; sending anything else is a compile error.

## Channels
A `Channel<T>` passes values from one thread to another, in order.
```
val lines = Channel<Text>();

Thread.start(() -> {
    for (Text: line : Io.parse(path).lines()) {
        lines.send(line);
    } else (e) {
        System.error("cannot read {path}: {e.message()}");
    }
    lines.close();
});

for (Text: line : lines) {      // receives until the channel is closed
    System.output(line);
}
```
- `send` waits while the channel is full; `receive` waits while it is empty.
- `receive()` gives an `Option`: empty once the channel is closed and drained.
- A channel is `Iterable`, so a `for` loop receives until it is closed.
- `Channel<T>(Int32: capacity)` sets how many values it holds before `send` waits; the default is 0,
  so each `send` waits for a `receive`.

## Mutex and Atomic
When threads must share one changing value, wrap it in a `Mutex<T>` or, for integers and `Bool`, an `Atomic<T>`.
```
val counter = Mutex(Map.empty<Text, Int32>());

counter.lock(map -> {           // only one thread at a time runs this
    map.put("hits", map.getOr("hits", 0) + 1);
});

val hits = Atomic(0);
hits.add(1);
```
The value inside a `Mutex` can only be reached inside `lock`.

## Async sequences
An `async generate function` produces values with `await` between them, and `for await` reads them without blocking the thread
(see functions.md). A `Channel` can be read the same way: `for await (T: x : channel)` waits for each value as a task, not a thread.

## Connecting the two
`Task.spawn` runs a lambda on a thread from a shared pool and returns a `Task`, so async code can await parallel work.
The lambda follows the same `Sendable` rules as `Thread.start`.
```
async function checksum(Text: path): UInt64 throws IOError {
    val bytes = try await Io.parse(path).readBytesAsync();
    return await Task.spawn(() -> bytes.hash());     // hashed on another core; this thread stays free
}
```
