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
and is initialized when the class is first used. It is private to the class unless it is `global`
(`global const MAX = 10;`, read as `MyClass.MAX`).

const num = 31;
const txt = "abd";

num = 1; // compile error
```
Several constants can be declared in one statement: `const x = 1, y = 2, z = 3;`.

## Scope and shadowing
A variable can be used from its declaration to the end of the block it is declared in.

Within one function, a name can only be declared once: a local variable, parameter, loop variable,
pattern variable or lambda parameter cannot reuse the name of another one that is still in scope.
```
function f(i32: x) {
    val x = 5;              // compile error: x is already a parameter
    for (i32: i : 0..3) {
        val i = 1;          // compile error: i is already the loop variable
    }
    val i = 2;              // ok: the loop's i is no longer in scope
}
```
A local variable or parameter can have the same name as a field, property or const of the class.
The local name then wins; use `this.name` for the member:
```
Point(i32: x, i32: y) {
    this.x = x;
    this.y = y;
}
```

## Initialization order
Modules contain only declarations, so they have no initialization order of their own.

A class's `const`s and `static` properties are initialized the first time the class is used,
in the order they are declared. Initialization happens once, even when several threads use the class at the same time:
the others wait for it to finish.

If initializing a `const` needs the value of a `const` that is still being initialized (directly, or through other classes),
that is a cycle. The compiler reports cycles it can see; any other cycle panics when it is reached.
```
class A { const x = B.y + 1; }
class B { const y = A.x + 1; }      // compile error: A.x and B.y depend on each other
```
