# Error handling

Errors are values. A function that can fail returns a `Result<T, E>`:
either a value of type `T` or an error of type `E`.
The caller must handle the error before it can use the value.

There are two kinds of failure:
- **Errors**: expected failures (a missing file, bad input). Returned as a `Result`, raised with `throw`, handled with `try` and `catch`.
- **Panics**: bugs (index out of range, division by zero, a failed `assert`). They stop the program and cannot be caught.

## Error types
An error is an instance of `Error` or a class that extends it.
```
global class ParseError extends Error {
    i32: line;

    ParseError(text: message, i32: line) {
        super(message);
        this.line = line;
    }
}
```
`Error` has:
```
.message(): text
.cause(): Error       // the error this one wraps, or null
.wrap(Error): Error   // returns this error with its cause set
```

## Result
`Result<T, E>` is a built-in generic type holding either a value `T` or an error `E`.
`E` must be `Error`, a class extending it, or a union of such classes (`ParseError | IOError`).
A subclass of an error in `E` is also accepted.
```
Result<i32, ParseError>               // an i32, or a ParseError
Result<void, IOError>                 // nothing, or an IOError
Result<i32, ParseError | IOError>     // several error types
Result<i32, Error>                    // any error
```
A `Result` is an ordinary value: it can be stored, passed and returned.

`Result` has:
```
Result.ok(value)        // a Result holding a value
Result.err(error)       // a Result holding an error

.isOk(): bool
.isErr(): bool
.value(): T             // panics if it holds an error
.error(): E             // null if it holds a value
.valueOr(T): T
.map(function): Result<U, E>
```

A `Result` is true when it holds a value and false when it holds an error,
so it can be tested directly. This tests the `Result`, not the value inside it:
`Result.ok(false)` and `Result.ok(0)` are both true.
```
val r = parse(s);
if (r) {
    System.output("parsed " + r.value());
} else {
    System.output("failed: " + r.error().message());
}

if (!save(data)) {
    System.output("could not save");
}
```
Testing a `Result` counts as using it, so it is not a discarded `Result`.

### Unwrapping in if
`as` in the condition names the value. `else (alias)` or `else (Type: alias)` names the error.
```
if (parse(s) as n) {
    // n is an i32
    System.output("parsed " + n);
} else (e) {
    // e is a ParseError
    System.output("failed: " + e.message());
}
```
- `as` is only allowed when the whole condition is a `Result`: `if (!r as n)` and `if (a && r as n)` are compile errors.
- Each alias is only in scope inside its own branch.
- Both aliases are optional: `if (r as n) { } else { }` and `if (r) { } else (e) { }` are both allowed.
- `else (e)` is only allowed after an `if` whose condition is a `Result`, and names that `Result`'s error.
  In a chain, it belongs to the last `if`:
```
if (parseInt(s) as i) {
    // i is an i64
} else if (parseFloat(s) as f) {
    // f is an f64
} else (e) {
    // e is the error from parseFloat
}
```
- The error can be given a type, like in `catch`: `else (ParseError: e)`.
  Several typed `else` handlers can follow each other; they are tested in order and the first matching type runs.
  Together they must cover every type in `E`, unless the last one is a plain `else` or an untyped `else (e)`:
```
if (load(path) as config) {
    use(config);
} else (ParseError: e) {
    System.output("bad file on line " + e.line);
} else (IOError: e) {
    System.output("cannot read: " + e.message());
}

if (load(path) as config) {
    use(config);
} else (NotFoundError: e) {
    useDefaults();
} else (e) {
    // e is ParseError | IOError: every error not handled above
    System.output("failed: " + e.message());
}
```
- An untyped `else (e)` has the type `E` (a union if there are several), narrowed to the types not handled before it.
- A typed `else` that cannot match (its type is not in `E`) is a compile error.
- `else if` cannot follow an error handler.

### Unwrapping in while
`while` can unwrap the same way; the loop ends at the first error.
The error handlers follow the loop body, with the same rules as in `if`:
untyped `else (e)`, typed `else (Type: e)`, a final plain `else`, and coverage of `E` when any are given.
A handler runs once, when the loop ends because of an error. It does not run when the loop ends by `break`.
```
while (reader.readLine() as line) {
    System.output(line);
} else (EndOfFileError: e) {
    System.output("done");
} else (IOError: e) {
    System.output("read failed: " + e.message());
}
```
If the loop also has a `then` block, it comes last and runs after the handler:
```
while (reader.readLine() as line) {
    count++;
} else (IOError: e) {
    System.output("read failed: " + e.message());
} then {
    System.output("read " + count + " lines");
}
```
`do ... while` cannot use `as` or error handlers, since its body runs before the condition.

### Unwrapping in for
`for` loops take the same error handlers after the body, with the same rules as `while`.

In a `for (init; condition; increment)` loop, the condition can unwrap a `Result` with `as`:
```
for (val i = 0; reader.readLine() as line; i++) {
    System.output(i + ": " + line);
} else (EndOfFileError: e) {
    System.output("done");
} else (IOError: e) {
    System.output("read failed: " + e.message());
}
```

In a `for (Type: x : container)` loop, both the container and its elements can be `Result`s:
- If the container is a `Result`, it is unwrapped first. On an error the body never runs and the handlers do.
- If the elements are `Result`s, the loop variable is the value. The first error element ends the loop and the handlers run.
- `E` for the handlers is the union of both error types.
```
// IO.parse(path).lines() is a Result<Stream<Result<text, IOError>>, IOError>
for (text: line : IO.parse(path).lines()) {
    System.output(line);
} else (NotFoundError: e) {
    System.output("no such file");
} else (IOError: e) {
    System.output("read failed: " + e.message());
} then {
    System.output("finished");
}
```

### Unwrapping in switch
When the subject of a `switch` is a `Result`, the cases match its value,
and error handlers after the cases handle its error, with the same rules as in `if`.
`as` names the value; it is optional, since the cases can already match it.
```
switch (parseDigit(c) as d) {
    case 0: {
        System.output("zero");
    }
    default: {
        System.output("digit " + d);
    }
} else (ParseError: e) {
    System.output("not a digit: " + e.message());
}
```
- On an error no case runs, not even `default`; only a handler does.
- In a switch used as an expression, the handlers must cover every type in `E`
  (or end with a plain `else` or `else (e)`), and each must `yield` a value or leave the function:
```
val name = switch (parseDigit(c)) {
    case 0: { yield "zero"; }
    case 1: { yield "one"; }
    default: { yield "many"; }
} else (ParseError: e) {
    yield "invalid";
};
```

## throws
`throws` is shorthand for a `Result` return type:
```
function parse(text: s): i32 throws ParseError                 // : Result<i32, ParseError>
function save(text: s) throws IOError                          // : Result<void, IOError>
function load(text: path): i32 throws ParseError, IOError      // : Result<i32, ParseError | IOError>
function anything(): i32 throws Error                          // : Result<i32, Error>
```
The two forms are the same type and can be mixed freely.

In a function that returns a `Result<T, E>` (written either way):
- `return value;` returns `Result.ok(value)`
- `return;` at the end of a `Result<void, E>` function returns `Result.ok()`
- `throw error;` returns `Result.err(error)`
- `return` with a `Result` returns it as it is

`return` can take typed handlers for a `Result`. Handled errors are replaced by what the handler yields;
any error the handlers do not match is returned as it is, so they do not need to cover `E`:
```
function loadConfig(text: path): Config throws IOError, ParseError {
    return readConfig(path) catch (NotFoundError: e) {
        yield Config.defaults();
    };
    // a missing file gives the defaults; any other error is returned to the caller
}
```
- Only typed handlers are allowed: with an untyped one the `catch` already covers every error.
- A handler may also `throw`; the error must match the function's error type.
- The returned `Result`'s error type must be accepted by the function's error type, minus the handled types.
- This is the same as `return try readConfig(path) catch (NotFoundError: e) { ... };`.

## throw
`throw` returns an error from the function. The error must match the function's error type `E`.
`throw` is only allowed in a function returning a `Result`.
```
function parseDigit(text: c): i32 throws ParseError {
    if (c.size() != 1) throw ParseError("expected one character", 0);
    val d = "0123456789".indexOf(c);
    if (d < 0) throw ParseError("not a digit: " + c, 0);
    return d;
}
```

## Using a Result
A `Result<T, E>` cannot be used where a `T` is expected.
Unwrap it with `try`, `catch`, or the `Result` functions above.

Discarding a `Result` (calling a function that returns one as a statement on its own)
is a compile error, so errors cannot be ignored silently.
```
val r = parseDigit(c);      // ok: r is a Result<i32, ParseError>
parseDigit(c);              // compile error: Result discarded
val n = parseDigit(c) + 1;  // compile error: Result is not an i32
```

### try
`try` gives the value of a `Result`. If it holds an error, the enclosing function throws that error.
The enclosing function must return a `Result` whose error type accepts it.
```
function parseTwoDigits(text: s): i32 throws ParseError {
    val a = try parseDigit(s.at(0));
    val b = try parseDigit(s.at(1));
    return a * 10 + b;
}
```

`try` can handle some error types itself and pass the rest on.
Typed handlers written after a `try` expression run first;
any error they do not match is thrown from the enclosing function.
```
function loadConfig(text: path): text throws IOError, ParseError {
    val raw = try IO.parse(path).read() catch (NotFoundError: e) {
        yield "{}";
    };
    // NotFoundError is handled; other IOErrors and ParseErrors are thrown
    ...
}
```
- The handlers follow the rules of `catch` handlers below, except that they do not need to cover `E`.
- Only typed handlers are allowed: an untyped handler would handle every error, so use `catch` without `try`.
- The enclosing function's error type must accept the error types not handled.
- Here `try` applies to the whole `catch` expression, so `try a catch (T: e) { }` is `try (a catch (T: e) { })`.
  The handlers may `throw` a different error, which the enclosing function must also accept.

### catch
`catch` gives the value of a `Result`, or a fallback when it holds an error.
It works on any `Result` expression, including a stored one.
```
// a fallback value
val n = parseDigit(c) catch 0;

// a block that has the error; it must yield a value or leave the function (return or throw)
val n = parseDigit(c) catch (ParseError: e) {
    System.output("bad input: " + e.message());
    yield -1;
};

// several handlers are tested in order; the first matching type runs
val config = IO.parse("config.json").read() catch (NotFoundError: e) {
    yield "{}";
} catch (IOError: e) {
    throw ConfigError("cannot read config").wrap(e);
};

// an untyped handler gets every error not handled before it
val config = IO.parse("config.json").read() catch (NotFoundError: e) {
    yield "{}";
} catch (e) {
    // e is IOError | ParseError
    throw ConfigError("cannot read config").wrap(e);
};

// a fallback value can also end a list of handlers
val config = IO.parse("config.json").read() catch (ParseError: e) {
    System.output("bad config: " + e.message());
    yield "{}";
} catch "";

// for a Result<void, E>, an empty handler ignores the error
IO.parse("log.txt").write("hello") catch {};
```
Handlers follow the same rules as the `else` handlers in `if`:
- They are tested in order and the first matching one runs.
- A typed handler `catch (Type: e)` matches that type and its subclasses.
- An untyped handler `catch (e)` has the type `E`, narrowed to the types not handled before it.
- Together they must cover every type in `E`, unless the last one is untyped: `catch (e) { }`, `catch { }` or a fallback value.
- A typed handler that cannot match (its type is not in `E`) is a compile error.
- Nothing can follow an untyped handler.

```
val r = parseDigit(c);
// ...
val n = r catch 0;
```

## defer
`defer` runs a block, or a single statement, when the enclosing block is left,
whether it ends normally, returns, throws, breaks or continues.
Deferred code runs in reverse order of the `defer`s.
```
function copy(text: from, text: to) throws IOError {
    val reader = try IO.parse(from).open();
    defer reader.close() catch {};

    try IO.parse(to).write(try reader.readText());
}
```

### Deferring on error
A `defer` with a handler runs only when the enclosing block is left by throwing an error:
- `defer (Type: e) { }` runs only for an error of that type (or a subclass).
- `defer (e) { }` runs for any error.
- `defer { }` always runs.

Each `defer` is independent: every matching one runs, in reverse order.
The error is still thrown after the deferred code runs; a `defer` cannot handle it or replace it.
```
function save(text: path, text: data) throws IOError {
    val tmp = path + ".tmp";
    defer (e) { IO.parse(tmp).delete() catch {}; }
    defer (NotFoundError: e) { System.output("missing directory for " + path); }

    try IO.parse(tmp).write(data);
    try IO.parse(tmp).rename(path);
}
```

### Errors inside deferred code
Deferred code cannot `return`, `throw` or use `try`, since it runs while the block is already being left.
Every `Result` in deferred code must be handled with `catch`, and the handlers must cover every error type:
```
defer reader.close() catch (IOError: e) {
    System.output("could not close: " + e.message());
};

defer {
    reader.close() catch {};
    writer.close() catch (e) { System.output("could not close: " + e.message()); };
}
```

## assert
`assert` checks something that must hold. By default a failed `assert` panics.

### Asserting a condition
```
assert(x > 0);                                  // panics with "assertion failed"
assert(x > 0, "x must be positive");            // panics with the message
assert(x > 0, ArgumentError("x must be positive"));   // throws the error instead
```
When the second argument is an `Error`, a failed `assert` throws it instead of panicking.
The enclosing function's error type must accept it.

### Asserting a Result
`assert` on a `Result` gives its value. If it holds an error, the program panics with that error's message.
```
val config = assert loadConfig(path);
```
Typed handlers can recover from some errors first, like with `try`;
any error they do not match panics:
```
val config = assert loadConfig(path) catch (NotFoundError: e) {
    yield defaultConfig();
};
// a missing file gives the default; any other error panics
```
- Only typed handlers are allowed: an untyped handler would handle every error, so use `catch` without `assert`.
- The handlers follow the rules of `catch` handlers, except that they do not need to cover `E`.
- `assert` applies to the whole `catch` expression, like `try`.

The second argument works for a `Result` too.
A text replaces the panic message; an `Error` is thrown instead, with the original error as its cause:
```
val config = assert(loadConfig(path), "cannot start without a config");
val config = assert(loadConfig(path), StartupError("cannot load config"));
```

## Panics
A panic prints its message and a stack trace, and ends the program with a non-zero exit code.
```
panic("unreachable");
assert(x > 0, "x must be positive");   // panics if the condition is false (see assert above)
```
Built-in operations panic on:
- array index out of range
- integer division or remainder by 0
- accessing a member of `null`
- a failed `assert`, unless it was given an `Error` to throw

If the program's entry function throws an error, the error's message is printed
and the program ends with exit code 1.
