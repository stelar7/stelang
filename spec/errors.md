# Error handling

A function that can fail declares its errors with `throws`,
and the caller must handle them before it can use the result.

There are two kinds of failure:
- **Errors**: expected failures (a missing file, bad input). Declared with `throws`, raised with `throw`, handled with `try` and `catch`.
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

## throws
A function lists the errors it can throw after its return type.
```
function parse(text: s): i32 throws ParseError                  // an i32, or a ParseError
function save(text: s) throws IOError                           // returns nothing, or an IOError
function load(text: path): i32 throws ParseError, IOError       // several error types
function anything(): i32 throws Error                           // any error
```
A subclass of a listed error is also allowed.
A function without `throws` cannot throw.

## throw
`throw` returns an error from the function. The error must match one of the function's `throws` types.
```
function parseDigit(text: c): i32 throws ParseError {
    if (c.size() != 1) throw ParseError("expected one character", 0);
    val d = "0123456789".indexOf(c);
    if (d < 0) throw ParseError("not a digit: " + c, 0);
    return d;
}
```

## Using a fallible value
Every call to a function that throws must be wrapped in `try` or `catch`;
otherwise it is a compile error. Errors cannot be ignored silently.

### try
`try` gives the result of the call. If the call throws, the enclosing function throws the same error.
The enclosing function's `throws` list must accept it (the same class or a parent class).
```
function parseTwoDigits(text: s): i32 throws ParseError {
    val a = try parseDigit(s.at(0));
    val b = try parseDigit(s.at(1));
    return a * 10 + b;
}
```

### catch
`catch` gives the result of the call, or a fallback when it throws.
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

// for a function that returns nothing, an empty handler ignores the error
IO.parse("log.txt").write("hello") catch {};
```
The handlers must cover every type in the function's `throws` list, otherwise it is a compile error.

## defer
`defer` runs a block when the enclosing block is left, whether it ends normally,
returns, throws, breaks or continues. Deferred blocks run in reverse order.
```
function copy(text: from, text: to) throws IOError {
    val reader = try IO.parse(from).open();
    defer { reader.close(); }

    try IO.parse(to).write(try reader.readText());
}
```

## Panics
A panic prints its message and a stack trace, and ends the program with a non-zero exit code.
```
panic("unreachable");
assert(x > 0, "x must be positive");   // panics if the condition is false
```
Built-in operations panic on:
- array index out of range
- integer division or remainder by 0
- accessing a member of `null`
- a failed `assert`

If the program's entry function throws an error, the error's message is printed
and the program ends with exit code 1.
