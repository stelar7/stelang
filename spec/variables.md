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

i32: value = 31;
text: name;          // declared without a value
```
A variable declared without a value must be assigned before it is read; reading it earlier is a compile error.
There is no `null` to fill it with: use `Option<T>` for a value that may be missing.

## Inferred
```
Variables declared with `val` take their type from their initial value.
The type cannot change afterwards.

val num = 31;        // an i32
val txt = "abd";     // a text

num = 1;             // ok
num = "one";         // compile error: num is an i32
```
A `val` must be initialized.

## Constants
```
Constants are declared with the `const` keyword. The type is inferred from the value.
A const must be initialized, and its value cannot change.
A const declared in a class body belongs to the class, not to an instance,
and is initialized when the class is first used.

const num = 31;
const txt = "abd";

num = 1; // compile error
```
Several constants can be declared in one statement: `const x = 1, y = 2, z = 3;`.
