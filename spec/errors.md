# Error handling

Errors are values. A function that can fail returns a `Result<T, E>`:
either a value of type `T` or an error of type `E`.
The caller must handle the error before it can use the value.

There are two kinds of failure:
- **Errors**: expected failures (a missing file, bad input). Returned as a `Result`, raised with `throw`, handled with handlers.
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
.wrap(Error): Error   // returns this error with its cause set (a copy, for an enum error)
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

### Using a Result
A `Result<T, E>` cannot be used where a `T` is expected.
Unwrap it with one of the constructs under [Handling errors](#handling-errors), or with the functions above.

Discarding a `Result` (calling a function that returns one as a statement on its own)
is a compile error, so errors cannot be ignored silently.
```
val r = parseDigit(c);      // ok: r is a Result<i32, ParseError>
parseDigit(c);              // compile error: Result discarded
val n = parseDigit(c) + 1;  // compile error: Result is not an i32
```

### Truthiness
A `Result` is true when it holds a value and false when it holds an error,
so it can be tested directly. This tests the `Result`, not the value inside it:
`Result.ok(false)` and `Result.ok(0)` are both true.
Testing a `Result` counts as using it, so it is not a discarded `Result`.
```
if (!save(data)) {
    System.output("could not save");
}
```

## throws, throw and return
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
- `throw error;` returns `Result.err(error)`; the error must match `E`
- `return` with a `Result` returns it as it is

`throw` is only allowed in a function returning a `Result`.
```
function parseDigit(text: c): i32 throws ParseError {
    if (c.size() != 1) throw ParseError("expected one character", 0);
    val d = "0123456789".indexOf(c);
    if (d < 0) throw ParseError("not a digit: " + c, 0);
    return d;
}
```

# Handling errors

## Handlers
Handlers can be written anywhere an error can occur:
- after any expression that gives a `Result`, with `catch`
- after any construct that unwraps a `Result` (a condition, a `switch` subject, a loop container), with `else`
- after any block, with `catch`, for errors thrown out of the block (see [Blocks](#blocks))

So `catch` always handles errors coming from what it follows, and `else (...)` handles the error of
a construct's own condition or subject. A construct added to the language later takes handlers the same way.

| Handler                                       | Matches                                              |
|-----------------------------------------------|------------------------------------------------------|
| `catch (Type: e) { }` / `else (Type: e) { }`  | errors of `Type` or a subclass; `e` has that type. `Type` can be a type parameter (see [Generics](#generics)) |
| `catch (e) { }` / `else (e) { }`              | every error not handled before it                    |
| `catch { }` / `else { }`                      | every error not handled before it, unnamed           |
| `catch value`                                 | every error not handled before it; gives `value`     |

The last three are **untyped** handlers.

These rules hold everywhere:
1. Handlers are tested in order and only the first matching one runs.
2. An untyped handler's alias has the type `E`, narrowed to the types not handled before it
   (a union if more than one is left).
3. Nothing can follow an untyped handler.
4. A typed handler that can never match (its type is not in `E`, or is fully handled before it) is a compile error.
5. The alias is only in scope inside its handler.
6. Where a value is needed, a handler must `yield` a value of type `T`, or leave the function with `return` or `throw`.
   A handler on a `Result<void, E>` does not yield.
7. A handler may `throw` a different error. The enclosing function's error type must accept it.

What happens to an error that no handler matches depends on the construct's **coverage**.
The default follows from what the construct does with the `Result`:

| Coverage  | Default for                              | An error no handler matches                                     | Untyped handlers |
|-----------|------------------------------------------|-----------------------------------------------------------------|------------------|
| Full      | constructs that must give a value        | not possible: the handlers must cover every type in `E`         | allowed          |
| Optional  | statements that test or unwrap a `Result`| with no handlers the error is skipped; with any, they must cover every type in `E` | allowed |
| Partial   | constructs that pass errors on           | is passed on: thrown, returned, or panicked                     | not allowed, except on blocks |

| Construct                                    | Coverage |
|----------------------------------------------|----------|
| `catch`, ternary, `switch` expression, `Result`s inside `defer` | full |
| `if`, `while`, `for`, `switch` statement     | optional |
| `try`, `return`, `assert`                    | partial  |
| enum value arguments (errors no handler matches panic) | partial, untyped allowed |
| class handlers (see [Classes](#classes))     | partial, untyped allowed |
| blocks, including lambda block bodies       | partial  |

For partial coverage, an error that is passed on by being thrown must be accepted by the enclosing function's error type.

`defer` handlers are filters, not a chain; see [defer](#defer).

## Blocks
Any block can be followed by `catch` handlers. They handle errors that would otherwise be thrown out of the block
by `try`, `throw`, or an `assert` given an `Error`. Errors no handler matches are thrown on, as before.
```
{
    val a = try readNumber(first);
    val b = try readNumber(second);
    total = a + b;
} catch (ParseError: e) {
    System.output("not a number: " + e.message());
}
// IOErrors from readNumber are still thrown from the function
```
- After a handler runs, execution continues after the block (and its handlers).
- Untyped handlers are allowed: they handle every error thrown in the block.
- Errors handled by a block do not need to be in the enclosing function's error type.
- A block's handlers come right after the block, before anything that follows it (`else`, `then`, another `catch`).
- A `switch` counts as a block: `catch` after it handles errors thrown out of its cases (see [switch](#switch)).

This works on every kind of block:
```
// a function body: errors handled here are not part of the function's error type
function total(text: a, text: b): i32 {
    return try readNumber(a) + try readNumber(b);
} catch (e) {
    return 0;
}

// a loop body: a handled error ends the current iteration; the loop goes on
for (text: path : paths) {
    try process(path);
} catch (IOError: e) {
    System.output("skipped " + path);
}

// the body of an if, alongside handlers for its condition
if (load(path) as config) {
    try apply(config);
} catch (ApplyError: e) {        // errors from apply, inside the body
    rollback();
} else (e) {                     // errors from load, in the condition
    useDefaults();
}
```
In a function body, a handler on a function with a return value must `return` or `throw`.
In a loop body, a handler can also `break` or `continue`.

## catch
`catch` gives the value of a `Result`, or a handler's value when it holds an error.
It works on any `Result` expression, including a stored one. Coverage: **full**.
```
// a fallback value
val n = parseDigit(c) catch 0;

// a handler with the error
val n = parseDigit(c) catch (ParseError: e) {
    System.output("bad input: " + e.message());
    yield -1;
};

// several handlers
val config = IO.parse("config.json").read() catch (NotFoundError: e) {
    yield "{}";
} catch (e) {
    // e is IOError | ParseError
    throw ConfigError("cannot read config").wrap(e);
};

// a fallback value can end a list of handlers
val config = IO.parse("config.json").read() catch (ParseError: e) {
    yield "{}";
} catch "";

// a stored Result
val r = parseDigit(c);
val n = r catch 0;

// for a Result<void, E>, an empty handler ignores the error
IO.parse("log.txt").write("hello") catch {};
```

## try
`try` gives the value of a `Result`. If it holds an error, the enclosing function throws that error.
Coverage: **partial**; errors no handler matches are thrown.
```
function parseTwoDigits(text: s): i32 throws ParseError {
    val a = try parseDigit(s.at(0));
    val b = try parseDigit(s.at(1));
    return a * 10 + b;
}

function loadConfig(text: path): text throws IOError, ParseError {
    val raw = try IO.parse(path).read() catch (NotFoundError: e) {
        yield "{}";
    };
    // NotFoundError is handled; other IOErrors and ParseErrors are thrown
    ...
}
```
### What try applies to
`try` unwraps the first `Result` in the chain of calls, member accesses and indexes that follows it.
The rest of the chain then works on the unwrapped value:
```
try IO.parse(path).read().size()
// IO.parse(path) is a Path, .read() is the first Result: it is unwrapped,
// and .size() is called on the text
```
- Only that one `Result` is unwrapped. A later `Result` in the same chain needs its own `try`:
  `try a().b()` where both return `Result`s gives a `Result` from `b()`; write `try (try a()).b()`.
- A variable holding a `Result` counts too: `try r.size()` unwraps `r`, then calls `.size()`.
- If nothing in the chain is a `Result`, it is a compile error.
- Handlers written right after a `try` expression belong to the `try`, even if the chain continued after the unwrapped `Result`:
  `try a().size() catch (T: e) { yield 0; }` handles errors from `a()`.

## return
`return` with a `Result` returns it as it is. Coverage: **partial**; errors no handler matches are returned.
```
function loadConfig(text: path): Config throws IOError, ParseError {
    return readConfig(path) catch (NotFoundError: e) {
        yield Config.defaults();
    };
}
```
This is the same as `return try readConfig(path) catch (NotFoundError: e) { ... };`.

## assert
`assert` checks something that must hold. By default a failed `assert` panics.

### Asserting a condition
```
assert(x > 0);                                        // panics with "assertion failed"
assert(x > 0, "x must be positive");                  // panics with the message
assert(x > 0, ArgumentError("x must be positive"));   // throws the error instead
```
When the second argument is an `Error`, a failed `assert` throws it instead of panicking.
The enclosing function's error type must accept it.

### Asserting a Result
`assert` on a `Result` gives its value. If it holds an error, the program panics with that error's message.
Coverage: **partial**; errors no handler matches panic.
```
val config = assert loadConfig(path);

val config = assert loadConfig(path) catch (NotFoundError: e) {
    yield defaultConfig();
};
// a missing file gives the default; any other error panics
```
`assert` unwraps the first `Result` in the chain after it, and its handlers belong to it, the same as for `try`.

The second argument works for a `Result` too.
A text replaces the panic message; an `Error` is thrown instead, with the original error as its cause:
```
val config = assert(loadConfig(path), "cannot start without a config");
val config = assert(loadConfig(path), StartupError("cannot load config"));
```

## Ternary
A ternary whose condition is a `Result` unwraps it like `if`: `as` names the value,
and the error is handled with `catch` handlers in place of `: value`. Coverage: **full**.
In a ternary a handler's body is an expression (or `throw error`), not a block, and needs no `yield`.
```
val doubled = parse(s) as n ? n * 2 catch (ParseError: e) -e.line catch (IOError: e) 0;

// an untyped handler, with or without an alias
val doubled = parse(s) as n ? n * 2 catch (e) e.message().size();
val doubled = parse(s) as n ? n * 2 catch 0;

// `: value` is the same as a final `catch value`
val doubled = parse(s) as n ? n * 2 : 0;
val doubled = parse(s) as n ? n * 2 catch (ParseError: e) -1 : 0;
```
- `as` follows the rules of `if`: it is only allowed when the whole condition is a `Result`.
- The `catch` handlers after the true branch belong to the ternary, not to the branch.
  If the true branch is itself a `Result` to catch, wrap it in parentheses:
  `r as n ? (f(n) catch 0) catch (e) -1`.

## if
`as` in the condition names the value; the handlers after the `if` body handle the error.
Coverage: **optional**.
```
if (parse(s) as n) {
    // n is an i32
    System.output("parsed " + n);
} else (e) {
    // e is a ParseError
    System.output("failed: " + e.message());
}

if (load(path) as config) {
    use(config);
} else (NotFoundError: e) {
    useDefaults();
} else (e) {
    // e is ParseError | IOError
    System.output("failed: " + e.message());
}
```
- `as` is only allowed when the whole condition is a `Result`: `if (!r as n)` and `if (a && r as n)` are compile errors.
- `as` is optional: `if (r) { } else (e) { }` is allowed.
- Handlers are only allowed after an `if` whose condition is a `Result`.
  In a chain they belong to the last `if`, and `else if` cannot follow a handler:
```
if (parseInt(s) as i) {
    // i is an i64
} else if (parseFloat(s) as f) {
    // f is an f64
} else (e) {
    // e is the error from parseFloat
}
```

## while
`while` unwraps its condition the same way as `if`; the loop ends at the first error.
The handlers follow the loop body. Coverage: **optional**.
A handler runs once, when the loop ends because of an error; not when it ends by `break`.
A `then` block comes after the handlers and runs after them.
```
while (reader.readLine() as line) {
    count++;
} else (EndOfFileError: e) {
    System.output("done");
} else (IOError: e) {
    System.output("read failed: " + e.message());
} then {
    System.output("read " + count + " lines");
}
```
`do ... while` cannot use `as` or handlers, since its body runs before the condition.

## for
`for` loops take handlers after the body, like `while`. Coverage: **optional**.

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
- If the container is a `Result`, it is unwrapped first. On an error the body never runs and a handler does.
- If the elements are `Result`s, the loop variable is the value. The first error element ends the loop and a handler runs.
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

## switch
When the subject of a `switch` is a `Result`, the cases match its value and the handlers after the cases handle its error.
`as` names the value; it is optional, since the cases can already match it.
On an error no case runs, not even `default`.

Coverage: **optional** for a `switch` statement, **full** for a `switch` expression
(otherwise an error would silently give `null`).
```
switch (parseDigit(c) as d) {
    case 0: { System.output("zero"); }
    default: { System.output("digit " + d); }
} else (ParseError: e) {
    System.output("not a digit: " + e.message());
}

val name = switch (parseDigit(c)) {
    case 0: { yield "zero"; }
    default: { yield "many"; }
} else (ParseError: e) {
    yield "invalid";
};
```

### catch after a switch
A `catch` right after a `switch`'s closing brace treats the switch like a block:
it handles errors thrown out of its cases by `try`, `throw` or an `assert` given an `Error`.
This is the same for a `switch` statement and a `switch` expression.
As with other blocks, these handlers come before the `else` handlers for the subject.
```
val size = switch (kind) {
    case "file": { yield try IO.parse(path).read().size(); }
    case "url":  { yield try HTTP.create(path).get().responseBytes().size(); }
    default:     { yield 0; }
} catch (IOError: e) {
    yield -1;
} catch (HttpError: e) {
    yield -2;
};
```
To handle a `Result` that a `switch` expression yields, wrap the switch in parentheses:
```
val n = (switch (mode) {
    case "strict": { yield parseStrict(s); }    // a Result<i32, ParseError>
    default:       { yield parseLoose(s); }     // a Result<i32, ParseError>
}) catch 0;
```
Each case body is a block of its own and can have its own handlers:
`case "file": { ... } catch (IOError: e) { ... }`.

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
A handler on a `defer` is a filter: the `defer` then runs only when the block is left by throwing a matching error.
Unlike other handlers they do not form a chain: each `defer` is independent, and every matching one runs, in reverse order.
The error is still thrown afterwards; a `defer` cannot handle or replace it.
- `defer (Type: e) { }` runs only for an error of that type (or a subclass).
- `defer (e) { }` runs for any error.
- `defer { }` always runs.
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
Deferred code cannot `return`, since it runs while the block is already being left.
No error can leave deferred code: every `Result` in it must be handled with `catch` (coverage: **full**),
and `try`, `throw` or an `assert` given an `Error` are only allowed inside a block in the deferred code
whose handlers cover them.
```
defer reader.close() catch (IOError: e) {
    System.output("could not close: " + e.message());
};
```
```
defer {
    try reader.close();
    try writer.close();
} catch (e) {
    System.output("could not close: " + e.message());
}
```

## Generics
Error types can be generic parameters. A parameter used as an error type must be bounded by `Error`
(or a class extending it), see classes.md.

### Generic error types
`Result<T, E>` and `throws E` accept a type parameter, so a function can pass on whatever
errors the functions it is given can fail with:
```
function <T, E extends Error> retry(i32: times, Function<Result<T, E>>: attempt): T throws E {
    for (val i = 1; i < times; i++) {
        if (attempt() as value) return value;
    }
    return attempt();
}

val config = try retry(3, () -> loadConfig(path));
// E is inferred as IOError | ParseError, so retry throws IOError | ParseError
```
A type parameter can be inferred as a union of error types.

### Never
`Never` is the error type with no errors. It counts as a subclass of every error class, so it satisfies any bound. `Result<T, Never>` always holds a value,
and a function that `throws Never` can be called without `try` or `catch`.
A value of type `T`, or a lambda returning one, is accepted where a `Result<T, Never>` is expected,
so a generic function can be given something that cannot fail:
```
val n = retry(3, () -> 42);    // E is Never: no try needed, n is an i32
```

### Type parameters in handlers
A handler's type can be a type parameter: `catch (E: e)`, `else (E: e)`, `defer (E: e)`.
Since generic types are kept at runtime, it matches errors of the type `E` is for that call, and its subclasses.
```
function <T, E extends Error> orElse(Function<Result<T, Error>>: attempt, T: fallback): T throws Error {
    return attempt() catch (E: e) {
        yield fallback;
    };
    // errors other than E are returned
}

val raw = try orElse<text, NotFoundError>(() -> IO.parse(path).read(), "{}");
```
- The rules for handlers apply with `E`'s bound standing in for `E`: a handler `catch (E: e)` cannot match,
  and is a compile error, if `E`'s bound has no class in common with the errors being handled.
- Coverage is checked with the bound as well. A handler `catch (E: e)` only covers all of an error type `X` if `E`'s bound is `X` or a parent of it;
  otherwise follow it with handlers for the rest.
- An untyped handler after `catch (E: e)` has the errors not handled before it, which may still include errors of type `E`'s bound
  that are not `E` itself.

## Enums
### Enums as error types
An enum that extends `Error` (or a class extending it) is an error type, and each of its values is an error.
```
global enum DbError extends Error {
    TIMEOUT("the query timed out"), LOCKED("the table is locked"), GONE("the connection was lost");
    DbError(text: message) {
        super(message);
    }
}

function query(text: sql): Rows throws DbError {
    if (!connected) throw DbError.GONE;
    ...
}
```
A handler can match a single value, or the whole enum:
```
val rows = query(sql) catch (DbError.TIMEOUT: e) {
    yield try query(sql);         // try once more
} catch (DbError.LOCKED: e) {
    yield Rows.empty();
} catch (DbError: e) {
    // e is DbError.GONE: the only value not handled above
    throw ServiceError("database unavailable").wrap(e);
};
```
- A value handler `catch (Enum.VALUE: e)` matches that value only; `e` has the enum's type.
- Handlers for every value of an enum cover the whole enum.
- An enum error's values are constants, so `.wrap(cause)` returns a copy carrying the cause.
  The copy still equals, and matches handlers for, the original value.

### Enum.from
`from` throws `NoMatchError` when no value matches (see classes.md):
```
val color = Color.from(input) catch Color.BLACK;
val color = try Color.from(input);
```

### Fallible enum values
The arguments of an enum value can use `try`. Handlers after the enum's closing brace handle those errors.
Enum values are created when the enum is first used.
```
enum Icon {
    SAVE(try Image.load("icons/save.png")),
    OPEN(try Image.load("icons/open.png"));

    Icon(Image: image);
} catch (NotFoundError: e) {
    yield Image.blank();          // used in place of the failed try
}
```
- A handler can `yield` a value to use in place of the `try` expression that failed. Its type must match that expression.
- A handler cannot `return` or `throw`, since there is no function to leave; it can `panic`.
- Untyped handlers are allowed. An error no handler matches panics, with a message naming the enum value.

## Classes
### Fallible constructors
A constructor can fail like a function. Calling it gives a `Result` of the new instance.
```
global class Config {
    Map<text, text>: values;

    Config(text: path) throws IOError, ParseError {
        val raw = try IO.parse(path).read();
        values = try Json.parse(raw).asMap();
    }
}

val config = try Config(path);                 // a Config
val config = Config(path) catch (NotFoundError: e) {
    yield Config.defaults();
} catch (e) {
    throw StartupError("bad config").wrap(e);
};
```
A constructor that calls a fallible `super(...)` must handle it like any other call: `try super(...)`.

### Fallible initializers
Field and `const` initializers can use `try`:
```
global class Theme {
    const ICON = try Image.load("icons/app.png");
    Image: background = try Image.load("images/bg.png");
    ...
}
```
- A `const` is initialized when the class is first used. A field is initialized when an instance is created, before the constructor body runs.
- In a fallible constructor, an error from a field initializer that no class handler handles is thrown from the constructor.
- Otherwise (a `const`, or a constructor that cannot fail) an unhandled error panics, with a message naming the field.

### Class handlers
Handlers after a class's closing brace apply to the whole class: to its initializers, and to errors leaving
any of its functions or constructors. They run after a function's own handlers, for errors those did not handle.
```
global class UserService {
    const DEFAULT_AVATAR = try Image.load("avatar.png");

    global function find(i32: id): User throws ServiceError {
        return try db.query("...", id).first();
    }

    global function rename(i32: id, text: name) throws ServiceError {
        try db.update("...", id, name);
    }
} catch (NotFoundError: e) {
    yield Image.blank();                                    // for DEFAULT_AVATAR
} catch (DbError: e) {
    throw ServiceError("database failure").wrap(e);         // for find and rename
}
```
What a handler applies to depends on how it ends:
- `yield value` replaces a failed `try` in an initializer, as with [fallible enum values](#fallible-enum-values); such a handler only applies to initializers.
- `throw` or `return` leave a function; such a handler only applies to functions and constructors.
  It must be valid in every function it applies to: a `throw` must be accepted by each function's error type,
  and a `return value` must match each function's return type.
- `panic` is valid everywhere.
- A handler with several ways to end applies only where all of them are valid.

Because class handlers are checked against every function, errors they handle do not need to be in a function's error type:
in the example, `find` can `try` a query that throws `DbError` while declaring only `ServiceError`.
Errors no handler matches leave the function as usual, or panic in an initializer.

## Lambdas
A lambda can fail like a function: if errors can leave its body through `try`, `throw` or a `Result` it returns,
its return type is inferred as a `Result` of those errors.
```
val parse = (text: s) -> try parseDigit(s) * 2;
// Function<text, Result<i32, ParseError>>
```
Handlers work in lambdas as everywhere else:
- In an expression body, handlers belong to the expression, by the rules of that expression:
```
val parse = (text: s) -> parseDigit(s) catch 0;                   // Function<text, i32>
val parse = (text: s) -> try loadDigit(s) catch (NotFoundError: e) 0;
// NotFoundError is handled; other errors make it a Function<text, Result<i32, IOError | ParseError>>
```
  As in a ternary, a handler on an expression body is an expression, not a block, and needs no `yield`.
- A block body is a block: its handlers come after the closing brace and must `return` or `throw`,
  like the handlers on a function body:
```
val parse = (text: s) -> {
    val d = try parseDigit(s);
    return d * 2;
} catch (ParseError: e) {
    return -1;
};
// Function<text, i32>
```
- A lambda whose `Function` type is given cannot throw errors that type does not allow;
  handle them in the lambda instead.

# Panics
A panic prints its message and a stack trace, and ends the program with a non-zero exit code.
```
panic("unreachable");
```
Built-in operations panic on:
- array index out of range
- integer division or remainder by 0
- accessing a member of `null`
- a failed `assert`, unless it was given an `Error` to throw
- an error in `assert` on a `Result` that no handler matches

If the program's entry function throws an error, the error's message is printed
and the program ends with exit code 1.
