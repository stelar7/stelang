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

Functions can have generic parameters, declared between `function` and the name.
They can have bounds and be given explicitly, like class generics (see classes.md)
```
function <T> name(T: value): T {
    // code
}
```

## Variable arguments
The last parameter can take any number of arguments, marked with `...` after its type.
Inside the function it is an array.
```
function sum(i32...: nums): i32 {
    val total = 0;
    for (i32: n : nums) total += n;
    return total;
}

sum();            // 0
sum(1, 2, 3);     // 6

val arr = [1, 2, 3];
sum(arr...);      // 6: `...` after an array passes its elements as the arguments
sum(0, arr...);   // 6
```
- Only the last parameter can be variable, and there can be at most one.
- An array argument without `...` is passed as one argument, so it only matches if the element type is itself an array.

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

## Lambdas
A lambda is a function without a name, written with `->`.
```
(i32: x, i32: y) -> x + y        // typed parameters
(x, y) -> x + y                  // parameter types inferred from where the lambda is used
x -> x * 2                       // one parameter needs no parentheses
() -> System.millis()            // no parameters
(i32...: nums) -> nums.size()    // variable arguments, as for functions
(nums...) -> nums.size()         // variable arguments with the type inferred
(text: label, nums...) -> label + nums.size()

(text: s) -> {                   // a block body uses return
    val t = s.trim();
    return t.size();
}
```
The return type is inferred from the body: the expression, or the `return` statements of a block.

### Function types
The type of a lambda is `Function<...>`: the parameter types, then the return type last.
```
Function<i32>                    // no parameters, returns an i32
Function<i32, i32, i32>          // (i32, i32) -> i32
Function<text, void>             // takes a text, returns nothing
Function<text, Result<i32, ParseError>>   // can fail (see errors.md)
Function<i32..., i32>            // variable arguments: (i32...) -> i32
Function<text, text..., text>    // a text, then any number of texts

Function<i32, i32, i32>: add = (a, b) -> a + b;
add(1, 2);    // 3
```
Named functions can be used as values of a matching `Function` type: `list.map(parseDigit)`.

### Capture
A lambda can read and change the variables around it. They are captured by reference,
so a change made in the lambda is seen outside it, and the other way around.
```
val count = 0;
list.forEach(x -> count++);
// count is now list.size()
```
A captured variable lives as long as the lambda that uses it.

A lambda with variable arguments is called like a function with them:
```
Function<i32..., i32>: sum = (nums...) -> nums.asList().reduce(0, (a, b) -> a + b);
sum(1, 2, 3);    // 6
sum([4, 5]...);  // 9
```
