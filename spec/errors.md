# Error handling

Errors are values. A function that can fail says so in its return type,
and the caller must deal with the error before it can use the value.

There are two kinds of failure:
- **Errors**: expected failures (a missing file, bad input). Returned as values, handled with `try` and `catch`.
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

## Fallible types
`T!E` is either a value of type `T` or an error of type `E`.
```
i32!ParseError     // an i32, or a ParseError
!IOError           // nothing, or an IOError (a fallible void function)
i32!(ParseError | IOError)
i32!               // short for i32!Error: any error
```

## Failing
`fail` returns an error from the function. The error must match the function's error type.
```
function parseDigit(text: c): i32!ParseError {
    if (c.size() != 1) fail ParseError("expected one character", 0);
    val d = "0123456789".indexOf(c);
    if (d < 0) fail ParseError("not a digit: " + c, 0);
    return d;
}
```

## Using a fallible value
A `T!E` value cannot be used as a `T`, and it cannot be ignored:
calling a fallible function without `try` or `catch` is a compile error.

### try
`try` unwraps the value. If it is an error, the enclosing function fails with that error.
The enclosing function's error type must accept it (the same class, a parent class, or a union containing one).
```
function parseTwoDigits(text: s): i32!ParseError {
    val a = try parseDigit(s.at(0));
    val b = try parseDigit(s.at(1));
    return a * 10 + b;
}
```

### catch
`catch` unwraps the value, or gives a fallback when it is an error.
```
// a fallback value
val n = parseDigit(c) catch 0;

// a block that has the error; it must yield a value or leave the function
val n = parseDigit(c) catch (ParseError: e) {
    System.output("bad input: " + e.message());
    yield -1;
};

// several handlers are tested in order; the first matching type runs
val config = IO.parse("config.json").read() catch (NotFoundError: e) {
    yield "{}";
} catch (IOError: e) {
    fail ConfigError("cannot read config").wrap(e);
};

// for a fallible void function, an empty handler ignores the error
IO.parse("log.txt").write("hello") catch {};
```
The handlers must cover every error type in `E`, otherwise it is a compile error.

## defer
`defer` runs a block when the enclosing block is left, whether it ends normally,
returns, fails, breaks or continues. Deferred blocks run in reverse order.
```
function copy(text: from, text: to): !IOError {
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

If the program's entry function fails with an error, the error's message is printed
and the program ends with exit code 1.
