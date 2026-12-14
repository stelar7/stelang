# Variables

```
Variables declared in a class body are fields. Fields are private by default, or `protected`
for subclasses; to expose a value to other classes, use a property (see classes.md).
Variables declared inside a function or block are local to that block.

A declaration starts with a type, `val` or `const`.
Every variable has one type, fixed when it is declared.
```

## Typed
```
The type is given before the name, separated by `:`

Int32: value = 31;
Text: name;          // declared without a value
```
A variable declared without a value must be assigned before it is read; reading it earlier is a compile error.
There is no `null` to fill it with: use `Option<T>` for a value that may be missing.

## Inferred
```
Variables declared with `val` take their type from their initial value.
The type cannot change afterwards.

val num = 31;        // an Int32
val txt = "abd";     // a text

num = 1;             // ok
num = "one";         // compile error: num is an Int32
```
A `val` must be initialized.

## Constants
```
Constants are declared with the `const` keyword. The type is inferred from the value.
A const must be initialized, and its value cannot change. Its value is computed by the compiler (see below).
A const declared in a class body belongs to the class, not to an instance.
It is private to the class unless it is `global` (`global const MAX = 10;`, read as `MyClass.MAX`).

const NUM = 31;
const TXT = "abd";

NUM = 1; // compile error
```
Several constants can be declared in one statement: `const X = 1, Y = 2, Z = 3;`.

### Compile-time values
A const's initializer is evaluated when the program is compiled, so it can only use:
- literals, other consts, and enum values
- operators on those values, ternaries, and `switch` expressions
- tuples and arrays of compile-time values; a const array cannot be changed (`ARR[0] = 1` is a compile error)
- data class instances whose fields are compile-time values
- calls to `pure` functions (including pure built-in functions, such as `Math` and `Text` functions) with compile-time arguments,
  and `RegEx(...)`
```
const LIMIT = 10 * 1024;
const PRIMES = [2, 3, 5, 7, 11];
const ORIGIN = Point(0, 0);                      // a data class
const ROOT2 = Math.sqrt(2.0);
const WORD = RegEx("[a-z]+");
const TABLE = buildTable(16);                    // buildTable must be pure

const NOW = System.millis();                     // compile error: not pure
const NAMES = List.of("a", "b");                 // compile error: a List can be changed; use an array
```
- A panic while evaluating a const (an overflow, an `assert`, an index out of range) is a compile error.
- A `Result` must be handled in the initializer, with `catch` or `assert`; `try` is a compile error.
- For a value that needs the program to run (reading a file, the time, a `List`), use a `static` property instead (see classes.md):
  `static List<Text>: names { get; } = List.of("a", "b");`

### static assert
`static assert(condition, message)` checks a compile-time condition while compiling. It can be written in a class body
or as a statement, and is a compile error if the condition is false:
```
static assert(PRIMES.size() == 5, "update the table size");
static assert(LIMIT % 1024 == 0, "LIMIT must be a whole number of KiB");
```

## Scope and shadowing
A variable can be used from its declaration to the end of the block it is declared in.

Within one function, a name can only be declared once: a local variable, parameter, loop variable,
pattern variable or lambda parameter cannot reuse the name of another one that is still in scope.
```
function f(Int32: x) {
    val x = 5;              // compile error: x is already a parameter
    for (Int32: i : 0..3) {
        val i = 1;          // compile error: i is already the loop variable
    }
    val i = 2;              // ok: the loop's i is no longer in scope
}
```
A local variable or parameter can have the same name as a field, property or const of the class.
The local name then wins; use `this.name` for the member:
```
Point(Int32: x, Int32: y) {
    this.x = x;
    this.y = y;
}
```

## Initialization order
Modules contain only declarations, so they have no initialization order of their own.

`const`s have no initialization at runtime: their values are computed by the compiler.
Consts that depend on each other in a cycle are a compile error:
```
class A { const X = B.Y + 1; }
class B { const Y = A.X + 1; }      // compile error: A.X and B.Y depend on each other
```
A class's `static` properties are initialized the first time the class is used, in the order they are declared.
Initialization happens once, even when several threads use the class at the same time: the others wait for it to finish.
If a static property's initializer needs one that is still being initialized, that is a cycle:
the compiler reports cycles it can see, and any other cycle panics when it is reached.
