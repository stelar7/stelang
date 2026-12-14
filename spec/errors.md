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
global class SyntaxError extends Error {
    global Int32: line { get; }

    SyntaxError(Text: message, Int32: line) {
        super(message);
        this.line = line;
    }
}
```
`Error` has:
```
.message(): Text
.cause(): Option<Error>   // the error this one wraps
.wrap(Error): Self        // a copy of this error, of the same type, with its cause set
.suppressed(): Error[]    // errors from closing `use` values while this one was leaving (see use)
```

## Result
`Result<T, E>` is a built-in generic type holding either a value `T` or an error `E`.
`E` must be `Error`, a class extending it, or a union of such classes (`ParseError | IOError`).
A subclass of an error in `E` is also accepted.
```
Result<Int32, ParseError>               // an Int32, or a ParseError
Result<Void, IOError>                 // nothing, or an IOError
Result<Int32, ParseError | IOError>     // several error types
Result<Int32, Error>                    // any error
```
A `Result` is an ordinary value: it can be stored, passed and returned.

`Result` has:
```
Result.ok(value)        // a Result holding a value
Result.err(error)       // a Result holding an error

.isOk(): Bool
.isErr(): Bool
.value(): T             // panics if it holds an error
.error(): Option<E>
.valueOr(T): T
.map(function): Result<U, E>
```

### Using a Result
A `Result<T, E>` cannot be used where a `T` is expected.
Unwrap it with one of the constructs under [Handling errors](#handling-errors), or with the functions above.

Discarding a `Result` (calling a function that returns one as a statement on its own)
is a compile error, so errors cannot be ignored silently.
```
val r = parseDigit(c);      // ok: r is a Result<Int32, ParseError>
parseDigit(c);              // compile error: Result discarded
val n = parseDigit(c) + 1;  // compile error: Result is not an Int32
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

## Option
There is no `null`. A value that may be missing has the type `Option<T>`: either a value, or nothing.
```
Option<Int32>: some = Option.of(5);
Option<Int32>: none = Option.empty();

map.get("key")      // an Option<V>
list.first()        // an Option<T>
```
`Option` has:
```
Option.of(value)
Option.empty()

.isPresent(): Bool
.isEmpty(): Bool
.value(): T             // panics if it is empty
.valueOr(T): T
.contains(T): Bool      // holds this value: grid.at(p).contains('#')
.map(function): Option<U>
```
A plain `T` converts to an `Option<T>` wherever one is expected, so `Option.of` can usually be left out:
```
function find(Text: name): Option<User> {
    for (User: u : users) {
        if (u.name == name) return u;        // the same as return Option.of(u);
    }
    return Option.empty();
}
Option<Int32>: limit = 10;
```
The conversion is one level deep: a `T` does not become an `Option<Option<T>>`.
- It applies to assignments, arguments and returns, not to the operands of `==`: `grid.at(p) == '#'` is a compile error;
  write `grid.at(p).contains('#')`.
- Among overloads, one that needs no conversion is preferred to one that does.
- Type arguments are inferred first, then the conversion applies: for `orDefault(Option<T>: value)`, `orDefault(5)` infers `T` as `Int32`.
An `Option<T>` is unwrapped and handled exactly like a `Result<T, NoValueError>`.
Everything in this file about `Result` applies to it, with `NoValueError` as the error:
```
if (map.get(key) as v) { handle(v); } else { System.output("no {key}"); }

val v = map.get(key) catch 0;
val v = try map.get(key);         // throws NoValueError from the enclosing function
val v = assert map.get(key);      // panics if empty
```
An `Option` is true when it holds a value. Discarding an `Option` is allowed: unlike a `Result`, it is not an error.

`?.` reads through an `Option`, and `?:` gives a fallback: `user?.address?.city ?: "unknown"` (see operators.md).

## throws, throw and return
`throws` is shorthand for a `Result` return type:
```
function parse(Text: s): Int32 throws ParseError                 // : Result<Int32, ParseError>
function save(Text: s) throws IOError                          // : Result<Void, IOError>
function load(Text: path): Int32 throws ParseError, IOError      // : Result<Int32, ParseError | IOError>
function anything(): Int32 throws Error                          // : Result<Int32, Error>
```
The two forms are the same type and can be mixed freely.
A generator is the exception: `throws E` on a `generate function` makes it give `Iterable<Result<T, E>>` (see functions.md),
and `throw` and `try` in its body end the sequence with that error.

In a function that returns a `Result<T, E>` (written either way):
- `return value;` returns `Result.ok(value)`
- `return;` at the end of a `Result<Void, E>` function returns `Result.ok()`
- `throw error;` returns `Result.err(error)`; the error must match `E`
- `return` with a `Result` returns it as it is

`throw` is only allowed in a function returning a `Result`, or a generator with `throws`.
```
function parseDigit(Text: c): Int32 throws ParseError {
    if (c.size() != 1) throw ParseError("expected one character");
    val d = "0123456789".indexOf(c) catch {
        throw ParseError("not a digit: {c}");
    };
    return d;
}
```

# Handling errors

## Handlers
Handlers are written in these places:
- after any expression that gives a `Result`, with `catch`, including after `try` and `return`
- after any construct that unwraps a `Result` (a condition, a `switch` subject, a loop container), with `else`
- after any block, with `catch`, for errors thrown out of the block (see [Blocks](#blocks))
- on a `defer`, as a filter (see [defer](#defer))

So `catch` always handles errors coming from what it follows, and `else (...)` handles the error of
a construct's own condition or subject.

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
   A handler on a `Result<Void, E>` does not yield.
7. A handler may `throw` a different error. The enclosing function's error type must accept it.

What happens to an error that no handler matches depends on the construct's **coverage**.
The default follows from what the construct does with the `Result`:

| Coverage  | Default for                              | An error no handler matches                                     | Untyped handlers |
|-----------|------------------------------------------|-----------------------------------------------------------------|------------------|
| Full      | constructs that must give a value        | not possible: the handlers must cover every type in `E`         | allowed          |
| Optional  | statements that test or unwrap a `Result`| with no handlers the error is skipped; with any, they must cover every type in `E` | allowed |
| Partial   | constructs that pass errors on           | is thrown or returned                                           | not allowed, except on blocks |

| Construct                                    | Coverage |
|----------------------------------------------|----------|
| `catch`, `switch` expression, `Result`s inside `defer` | full |
| `if`, `while`, `for`, `switch` statement     | optional |
| `try`, `return`                              | partial  |
| blocks, including lambda block bodies       | partial  |

Handlers can only be written in the places listed here. `assert`, ternaries, enums and class bodies take no handlers of their own;
`c ? a : b catch 0` is a `catch` on the ternary's value.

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
function total(Text: a, Text: b): Int32 {
    return try readNumber(a) + try readNumber(b);
} catch (e) {
    return 0;
}

// a loop body: a handled error ends the current iteration; the loop goes on
for (Text: path : paths) {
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
val config = Json.read(Io.parse("config.json")) catch (NotFoundError: e) {
    yield Json.empty();
} catch (e) {
    // e is IOError | ParseError
    throw ConfigError("cannot read config").wrap(e);
};

// a fallback value can end a list of handlers
val config = Json.read(Io.parse("config.json")) catch (ParseError: e) {
    yield Json.empty();
} catch Json.empty();

// a stored Result
val r = parseDigit(c);
val n = r catch 0;

// for a Result<Void, E>, an empty handler ignores the error
Io.parse("log.txt").write("hello") catch {};
```

## try
`try` gives the value of a `Result`. If it holds an error, the enclosing function throws that error.
Coverage: **partial**; errors no handler matches are thrown.
```
function parseTwoDigits(Text: s): Int32 throws ParseError {
    val a = try parseDigit(s.substring(0, 1));
    val b = try parseDigit(s.substring(1, 2));
    return a * 10 + b;
}

function loadConfig(Text: path): Text throws IOError, ParseError {
    val raw = try Io.parse(path).read() catch (NotFoundError: e) {
        yield "{{}}";
    };
    // NotFoundError is handled; other IOErrors are thrown
    ...
}
```
### What try applies to
`try` applies to the whole chain of calls, member accesses and indexes that follows it,
and unwraps every `Result` or `Option` in it, at the point where it appears.
The rest of the chain then works on the unwrapped value:
```
try Io.parse(path).read().trim().size()
// Io.parse(path) is a Path; .read() gives a Result, which is unwrapped;
// .trim() and .size() are called on the text

val user = try Json.parse(source).as<User>();
// Json.parse gives a Result: unwrapped. .as<User>() gives another: unwrapped too.
```
- The chain stops at its end: in `try a().b() + c()`, only `a().b()` is unwrapped, and `c()` is not.
  Arguments inside the chain are separate expressions: `try f(g())` does not unwrap `g()`.
- A variable holding a `Result` counts too: `try r.size()` unwraps `r`, then calls `.size()`.
- If nothing in the chain is a `Result` or `Option`, it is a compile error.
- The errors of every unwrapped `Result` (and `NoValueError` for each `Option`) are thrown, so the enclosing function's error type must accept them all.
- Handlers written right after a `try` expression belong to the `try`, and handle errors from any part of its chain:
  `try a().b().size() catch (T: e) { yield 0; }`.
- To leave a later `Result` or `Option` wrapped, end the chain with parentheses: `(try a()).b()` unwraps only `a()`.
- `await` takes the same chain (see concurrency.md): `try await f().g()` waits for `f()`, then unwraps its `Result` and any from `.g()`.

## return
`return` with a `Result` returns it as it is. Coverage: **partial**; errors no handler matches are returned.
```
function loadConfig(Text: path): Config throws IOError, ParseError {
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
`assert` takes no handlers; to recover from some errors, use `catch` first.
```
val config = assert loadConfig(path);
```
`assert` unwraps every `Result` and `Option` in the chain after it, the same as `try`.

The second argument works for a `Result` too.
A text replaces the panic message; an `Error` is thrown instead, with the original error as its cause:
```
val config = assert(loadConfig(path), "cannot start without a config");
val config = assert(loadConfig(path), StartupError("cannot load config"));
```

## if
`as` in the condition names the value; the handlers after the `if` body handle the error.
Coverage: **optional**.
```
if (parse(s) as n) {
    // n is an Int32
    System.output("parsed " + n);
} else (e) {
    // e is a ParseError
    System.output("failed: " + e.message());
}

if (load(path) as config) {
    apply(config);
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
if (s.parseInt() as i) {
    // i is an Int64
} else if (s.parseFloat() as f) {
    // f is an Float64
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
// Io.parse(path).lines() is a Result<Stream<Result<text, IOError>>, IOError>
for (Text: line : Io.parse(path).lines()) {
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
(otherwise an error would leave the switch without a value).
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
    case "file": { yield try Io.parse(path).read().size(); }
    case "url":  { yield try download(path).size(); }      // download throws HttpError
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
    case "strict": { yield parseStrict(s); }    // a Result<Int32, ParseError>
    default:       { yield parseLoose(s); }     // a Result<Int32, ParseError>
}) catch 0;
```
Each case body is a block of its own and can have its own handlers:
`case "file": { ... } catch (IOError: e) { ... }`.

## defer
`defer` runs a block, or a single statement, when the enclosing block is left,
whether it ends normally, returns, throws, breaks or continues.
Deferred code runs in reverse order of the `defer`s.
```
function copy(Text: source, Text: target) throws IOError {
    val reader = try Io.parse(source).open();
    defer reader.close() catch {};

    try Io.parse(target).write(try reader.readText());      // two chains, two trys
}
```

## use
`use` declares a variable whose value is closed when the enclosing block is left, however it is left.
The value's type must implement `Closeable` (see traits.md).
```
function copy(Text: source, Text: target) throws IOError {
    use val reader = try Io.parse(source).open();
    use val writer = try Io.parse(target).openWriter();
    try writer.write(try reader.readText());
}   // writer is closed, then reader
```
- `use` values are closed in reverse order, together with `defer`s: everything runs in the reverse order it was declared.
- A `use` variable cannot be assigned again.
- If the value is a `Result` or `Option`, unwrap it first (`try`, `assert`, `catch`): only a successfully opened value is closed.
- Unlike deferred code, `close()` may fail. Its error leaves the block like any other error: coverage is **partial**,
  so it must be handled by the block's handlers or accepted by the enclosing function's error type.
- If the block is already being left with an error, a close error does not replace it:
  it is added to that error's `suppressed()` list, and the original error is passed on.
- If several closes fail while the block ends normally, the first is passed on and the others are added to its `suppressed()`.

### Deferring on error
A handler on a `defer` is a filter: the `defer` then runs only when the block is left by throwing a matching error.
Unlike other handlers they do not form a chain: each `defer` is independent, and every matching one runs, in reverse order.
The error is still thrown afterwards; a `defer` cannot handle or replace it.
- `defer (Type: e) { }` runs only for an error of that type (or a subclass).
- `defer (e) { }` runs for any error.
- `defer { }` always runs.
```
function save(Text: path, Text: data) throws IOError {
    val tmp = path + ".tmp";
    defer (e) { Io.parse(tmp).delete() catch {}; }
    defer (NotFoundError: e) { System.output("missing directory for " + path); }

    try Io.parse(tmp).write(data);
    try Io.parse(tmp).rename(path);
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
function <T, E extends Error> retry(Int32: times, Function<Result<T, E>>: attempt): T throws E {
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
val n = retry(3, () -> 42);    // E is Never: no try needed, n is an Int32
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

val raw = try orElse<Text, NotFoundError>(() -> Io.parse(path).read(), "{{}}");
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
    DbError(Text: reason) {        // not `message`: that would clash with Error's message()
        super(reason);
    }
}

function query(Text: sql): Rows throws DbError {
    if (!connected) throw DbError.GONE;
    ...
}
```
A handler matches the whole enum; use a `switch` to tell the values apart:
```
val rows = query(sql) catch (DbError: e) {
    yield switch (e) {
        case DbError.TIMEOUT: { yield try query(sql); }       // try once more
        case DbError.LOCKED:  { yield Rows.empty(); }
        default:              { throw ServiceError("database unavailable"); }
    };
};
```
An enum error's values are a fixed set, so they cannot carry a cause: calling `.wrap` on one is a compile error.
To add a cause, wrap the enum value in a class error instead.

### Enum.from
`from` throws `NoMatchError` when no value matches (see classes.md):
```
val color = Color.from(input) catch Color.BLACK;
val color = try Color.from(input);
```

## Classes
### Fallible constructors
A constructor can fail like a function. Calling it gives a `Result` of the new instance.
```
global class Config {
    Json: values;

    Config(Text: path) throws IOError, ParseError {
        val raw = try Io.parse(path).read();
        values = try Json.parse(raw);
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
Field and `static` property initializers handle their own errors, with `catch` or `assert` on the expression:
`Image` here is a user class:
```
global class Theme {
    static Image: icon { get; } = Image.load("icons/app.png") catch Image.blank();
    static Image: logo { get; } = assert Image.load("icons/logo.png");   // panics if missing
    Image: background = Image.load("images/bg.png") catch (NotFoundError: e) {
        yield Image.blank();
    };
}
```
- A static property is initialized when the class is first used. A field is initialized when an instance is created, before the constructor body runs.
  (A `const` is computed by the compiler, so it cannot read files; see variables.md.)
- A field initializer can also use `try` if every constructor of the class can fail with that error:
  the error is then thrown from the constructor. `try` in a static property or `const` initializer is a compile error.

## Lambdas
A lambda can fail like a function: if errors can leave its body through `try`, `throw` or a `Result` it returns,
its return type is inferred as a `Result` of those errors.
```
val parse = (Text: s) -> try parseDigit(s) * 2;
// Function<text, Result<Int32, ParseError>>
```
Handlers work in lambdas as everywhere else:
- In an expression body, handlers belong to the expression, by the rules of that expression:
```
val parse = (Text: s) -> parseDigit(s) catch 0;                   // Function<text, Int32>
val parse = (Text: s) -> try loadDigit(s) catch (NotFoundError: e) { yield 0; };
// NotFoundError is handled; other errors make it a Function<text, Result<Int32, IOError | ParseError>>
```
- A block body is a block: its handlers come after the closing brace and must `return` or `throw`,
  like the handlers on a function body:
```
val parse = (Text: s) -> {
    val d = try parseDigit(s);
    return d * 2;
} catch (ParseError: e) {
    return -1;
};
// Function<text, Int32>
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
- integer overflow, except with the wrapping operators (see operators.md)
- `.value()` on a `Result` holding an error, or on an empty `Option`
- a failed `assert`, unless it was given an `Error` to throw
- `assert` on a `Result` holding an error, or an empty `Option`
- a slice whose range ends outside the array, text or list
- `send` on a closed `Channel`
- a cycle between static property initializers that the compiler cannot detect (see variables.md)

If the program's entry function throws an error, the error's message is printed
and the program ends with exit code 1.
