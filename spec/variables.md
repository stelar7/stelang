# Variables

```
Variables declared in a class body are fields. Fields are class private.
Variables declared inside a function or block are local to that block.

A declaration starts with a type, `val` or `const`.
```

## Typed
```
The type is given before the name, separated by `:`

i32: value = 31;
text: name;          // initialized to null
```

## Constants
```
Constants are declared with the `const` keyword. The type is inferred from the value.
A const must be initialized, and its value must be known at compile time.
A const declared in a class body belongs to the class, not to an instance.

const num = 31;
const txt = "abd";

num = 31; // ok, the compiler can prove the value does not change
num = 1;  // compile error
```

## Dynamic
```
Dynamic variables are declared with the `val` keyword.
The type is inferred from the value and can change on reassignment.

val num = 31;
val txt = "abd";

num = 31;    // ok
num = 1;     // ok
num = "one"; // ok, num is now text
```
