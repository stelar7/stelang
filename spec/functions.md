# Functions

All functions are prefixed with the `function` keyword. They are declared in a class, or directly in a module (see modules.md).
Parameters and return types use the same `type: name` form as variables.
A function without a return type returns nothing (`Void`).
A function that can fail returns a `Result<T, E>`, or uses the `throws` shorthand (see errors.md):
`function name(): Int32 throws ParseError` is `function name(): Result<Int32, ParseError>`.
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

## Default and named arguments
A parameter can have a default value, used when the call leaves it out.
Any argument can be passed by name, as `name: value`, after the positional ones.
```
function connect(Text: host, Int32: port = 80, Bool: secure = false, Duration: timeout = Duration.of(TimeField.SECOND, 30)) { }

connect("example.com");                          // port 80, not secure
connect("example.com", 443, true);
connect("example.com", secure: true);            // port keeps its default
connect(host: "example.com", timeout: Duration.ZERO, port: 8080);   // named arguments in any order
```
- Parameters with defaults come after those without, and before a variable-arguments parameter.
- A default is evaluated at each call that uses it, and can use earlier parameters: `Int32: end = start + 10`.
- Each parameter is given at most once, positionally or by name. A variable-arguments parameter cannot be named.
- Parameter names are part of a function's public API: renaming one can break callers.
- An `override`, and a function in an `impl`, keeps the defaults and parameter names of the function it overrides or implements;
  it cannot change them.
- Overloads must not make a call ambiguous: if a call matches several overloads once defaults are filled in, it is a compile error.
- Constructors take defaults and named arguments the same way.
- Calls through a `Function` value are always positional, with every argument given: `Function` types have no names or defaults.
  Lambdas cannot have defaults.

## Variable arguments
The last parameter can take any number of arguments, marked with `...` after its type.
Inside the function it is an array.
```
function sum(Int32...: nums): Int32 {
    val total = 0;
    for (Int32: n : nums) total += n;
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

## Modifiers
A function can have these modifiers, in this order:
```
global | protected     visibility: callable from other classes, or from subclasses (see classes.md);
                       without either, a function is private to its class (or module, for a module function)
static                 belongs to the class, not an instance: called on the class name, and has no `this`
open | abstract | override | final override
                       inheritance (see classes.md)
pure                   has no side effects (see below)
async                  returns a Task (see concurrency.md)
generate               produces a sequence of values (see Generators below); with async, an async sequence
```
```
class A {
    const FIVE = 5;
    Int32: count = 0;

    function add(Int32: a, Int32: b): Int32 {          // private
        return a + b;
    }

    global function addToCount(Int32: a): Int32 {    // called on an instance
        return count + a;
    }

    global static function add2ToFive(Int32: a): Int32 {
        return FIVE + a;                         // consts belong to the class, so static functions can use them
    }

    global static pure function add3(Int32: a): Int32 {
        return a + 3;
    }
}

class B {
    function demo() {
        A.add2ToFive(2);       // 7
        A.add3(2);             // 5
        A().addToCount(1);     // 1
        A.add(1, 2);           // compile error: add is private
        A.addToCount(1);       // compile error: addToCount needs an instance
    }
}
```

### pure
A `pure` function gives the same result for the same arguments and changes nothing outside itself. It cannot:
- assign fields (of any object), or variables captured from outside
- call functions that are not `pure`, including built-in functions that do input or output,
  use randomness or time, or change the object they are called on (such as `List.add`)
- call a `Function` value, unless its type is marked pure: `pure Function<Int32, Int32>`

It can create objects and change them before returning them, use local variables, `throw` and `panic`.
A pure instance function can read the fields of `this`, but not change them.
The compiler checks these rules.

A lambda is pure if its body follows the same rules; it can then be passed as a `pure Function`.

## Fields and names
A class's fields, properties, consts and functions share one namespace:
two members with the same name are a compile error. Overloads (functions with the same name and different parameters) are allowed.

## Generators
A `generate function` produces a sequence of values lazily, with `yield`.
Its declared type is the type of each value, and calling it gives an `Iterable` of that type.
```
generate function countdown(Int32: start): Int32 {
    for (Int32: i = start; i > 0; i--) {
        yield i;
    }
}

for (Int32: n : countdown(3)) {       // countdown(3) is an Iterable<Int32>
    System.output("{n}");          // 3, 2, 1
}

generate function naturals(): UInt64 {
    UInt64: n = 0;
    while (true) { yield n; n++; }  // endless: values are made only when asked for
}
```
- The body runs only as values are asked for, and pauses at each `yield`. It ends at the end of the body or at `return;`.
- Each call to `.iterator()` on the result starts the body again from the beginning.
- Inside a generator, `yield` in a `switch` expression or a handler that gives a value still gives that value.
  Anywhere else in the body, `yield` produces the next value of the sequence.
- A generator that can fail (`throws E`) gives an `Iterable<Result<T, E>>`: an error is produced as the last value, and ends the sequence.
- `generate` comes after the other modifiers, and is a keyword only before `function`.

### Async generators
An `async generate function` can `await` between values. Calling it gives an `AsyncIterable<T>` (see traits.md),
or an `AsyncIterable<Result<T, E>>` if it `throws E`, like a generator that can fail,
which is read with `for await`, in an `async` function or `async test`:
```
async generate function pages(Text: base): Text throws HttpError, ParseError {
    for (Int32: n = 1; ; n++) {
        val url = try Http.create("{base}?page={n}");
        val body = try await url.getAsync().text();
        if (body.size() == 0) return;          // no more pages
        yield body;
    }
}

async function printAll(Text: base) {
    for await (Text: page : pages(base)) {     // each value is a Result; the loop unwraps it (see errors.md)
        System.output(page);
    } else (e) {
        System.output("stopped: " + e.message());
    }
}
```
- The body runs only as values are asked for; each `for await` step waits for the next value.
- `for await` works on any `AsyncIterable`. `Channel` is one too: `for await (T: x : channel)` waits without blocking the thread.
- Leaving a `for await` early (with `break`, `return` or an error) stops the generator; its pending `defer`s and `use`s run.

## Lambdas
A lambda is a function without a name, written with `->`.
```
(Int32: x, Int32: y) -> x + y        // typed parameters
(x, y) -> x + y                  // parameter types inferred from where the lambda is used
x -> x * 2                       // one parameter needs no parentheses
() -> System.millis()            // no parameters
(Int32...: nums) -> nums.size()    // variable arguments, as for functions
(nums...) -> nums.size()         // variable arguments with the type inferred
(Text: label, nums...) -> label + nums.size()

(Text: s) -> {                   // a block body uses return
    val t = s.trim();
    return t.size();
}

((a, b)) -> a * b                // one tuple parameter, taken apart
((Text: k, Int32: v)) -> "{k}={v}" // the same, with types
```
A parameter written as a tuple of names takes a tuple argument apart, like destructuring (see type.md):
`pairs.map(((a, b)) -> a * b)` instead of `pairs.map(p -> p.0 * p.1)`. `_` skips an element.
The return type is inferred from the body: the expression, or the `return` statements of a block.

### Function types
The type of a lambda is `Function<...>`: the parameter types, then the return type last.
```
Function<Int32>                    // no parameters, returns an Int32
Function<Int32, Int32, Int32>          // (Int32, Int32) -> Int32
Function<Text, Void>             // takes a text, returns nothing
Function<Text, Result<Int32, ParseError>>   // can fail (see errors.md)
Function<Int32..., Int32>            // variable arguments: (Int32...) -> Int32
Function<Text, Text..., Text>    // a text, then any number of texts

Function<Int32, Int32, Int32>: add = (a, b) -> a + b;
add(1, 2);    // 3
```
### Function references
A function, constructor or member can be used as a value without calling it, if a `Function` type is expected
or it has only one overload:
```
list.map(parseDigit);                   // a function: Function<text, Result<Int32, ParseError>>
list.map(Math.abs);                     // a static function
list.map(Point);                        // a constructor: needs a matching overload
val area = circle.area;                 // a bound member: Function<Float64>, calls area() on that circle
val areaOf = Circle.area;               // an unbound member: Function<Circle, Float64>, takes the circle first
shapes.map(Shape.area);                 // works on traits too
```
- `circle.area` is a property read if `area` is a property, and a reference if it is a function: they share one namespace.
- With several overloads, the expected `Function` type picks one; without one it is a compile error.
- A reference to a member needs the same visibility as calling it.
- A reference takes every parameter, positionally: defaults are not used. `list.map(connect)` needs a
  `Function<Text, Int32, Bool, Duration, Void>`; wrap it in a lambda to use the defaults: `list.map(h -> connect(h))`.

### Capture
A lambda can read and change the variables around it. They are captured by reference
(except by lambdas given to `Thread.start` or `Task.spawn`, which capture by copy; see concurrency.md),
so a change made in the lambda is seen outside it, and the other way around.
```
val count = 0;
list.forEach(x -> count++);
// count is now list.size()
```
A captured variable lives as long as the lambda that uses it.

A lambda with variable arguments is called like a function with them:
```
Function<Int32..., Int32>: sum = (nums...) -> nums.asList().reduce(0, (a, b) -> a + b);
sum(1, 2, 3);    // 6
sum([4, 5]...);  // 9
```
