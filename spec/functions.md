# Functions

All functions are prefixed with the `function` keyword.
Parameters and return types use the same `type: name` form as variables.
A function without a return type returns nothing (`void`).
A function that can fail returns a `Result<T, E>`, or uses the `throws` shorthand (see errors.md):
`function name(): i32 throws ParseError` is `function name(): Result<i32, ParseError>`.
```
function name(type: name, type2: name2): return_type {
    // code
}
```

Functions can have generic parameters, declared between `function` and the name (see classes.md)
```
function <T> name(T: value): T {
    // code
}
```

## Visibility

```
private (default)  callable only from inside the class it is declared in
global             also callable from other classes
pure               global, and has no access to the class's members (fields, consts or functions)
```

A `global` function is called on an instance (`a.f()`).
It may also be called on the class name (`A.f()`) if it uses no instance fields,
only `const` members, other such functions and its parameters.

A `pure` function is always called on the class name.

```
class A {
    const five = 5;

    function add(i32: a, i32: b): i32 {
        return a + b;
    }

    global function add2ToFive(i32: a): i32 {
        return five + a;
    }

    pure function add3(i32: a): i32 {
        return a + 3;
    }
}

class B {
    function test() {
        A.add2ToFive(2);  // 7
        A.add3(2);        // 5
        A.add(1, 2);      // compile error: add is private
    }
}
```
