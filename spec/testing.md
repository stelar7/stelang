# Tests

Tests are written next to the code they test, in `test` blocks at the top level of a module.
```
// math_util.st7
global class MathUtil {
    global static pure function gcd(UInt64: a, UInt64: b): UInt64 {
        return b == 0 ? a : gcd(b, a % b);
    }
}

test "gcd of coprime numbers is 1" {
    assert(MathUtil.gcd(9, 28) == 1);
}

test "gcd with zero" {
    assert(MathUtil.gcd(0, 5) == 5, "gcd(0, n) should be n");
    assert(MathUtil.gcd(5, 0) == 5);
}
```

## Running tests
Tests are not part of the program: they are compiled and run only by the test command,
which runs every test in the given modules and the modules they import, and reports each one.

A test **passes** if its block finishes. It **fails** if it panics (a failed `assert` panics),
or throws an error.

## Rules
- A test's name is a text literal, and must be unique within its module.
- A test can use everything in its module, including classes, functions and members that are not `global`.
  From other modules, it can use what an import would give it.
- A test block can use `try`: it behaves like a function that `throws Error`, so any error fails the test.
- A test can be `async`: `async test "fetches the page" { ... }` (see concurrency.md).
- Tests run in an unspecified order, and may run in parallel; each test must not depend on another.

## Checking errors
`assertThrows` runs a lambda and passes if it gives a `Result` holding an error of the given type:
```
test "parsing rejects letters" {
    val e = assertThrows<ParseError>(() -> "12a".parseInt());
    assert(e.message().contains("12a"));
}
```
It fails the test if the lambda gives a value, or an error of another type. It returns the error.
