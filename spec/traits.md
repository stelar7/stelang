# Traits

A trait is a set of functions a type can provide.
It is declared on its own, and implemented for a type separately with `impl`,
so traits can be added to any type: your own classes, enums, and built-in types.

## Declaring a trait
```
global trait Shape {
    function area(): Float64;                 // required: every impl must define it

    function describe(): Text {           // default: an impl may replace it
        return "a shape of area {area()}";
    }
}
```
- Functions in a trait are `global`: anyone who can see the trait can call them.
- A trait can also require properties, written without bodies: `Float64: radius { get; }`.
- A function without a body is required; one with a body is a default.
- Traits can have generic parameters, like classes: `trait <T> Container { ... }`.

## Implementing a trait
```
global class Circle {
    Float64: radius;
    Circle(Float64: radius) { this.radius = radius; }
}

impl Shape for Circle {
    function area(): Float64 {
        return Math.PI * radius * radius;
    }
}

val c = Circle(2.0);
c.area();         // 12.56...
c.describe();     // "a shape of area 12.56..."
```
- Inside an `impl`, the type's members can be used directly. Private members can be used only if the `impl` is in the type's module.
- In a trait's default functions, `this` is only known to implement the trait: only the trait's own members can be used.
- An `impl` must define every required function and property, and only those the trait declares.
  An `impl` without a body derives the trait instead (see [Deriving](#deriving)).
- A type implements a trait at most once for each set of type arguments.
- An `impl` can be written in the module that declares the trait, or the module that declares the type.
  It applies wherever both the trait and the type are visible.

Traits can be implemented for built-in types:
```
impl Shape for Float64 {
    function area(): Float64 { return this * this; }    // `this` is the value
}
```

## Deriving
An `impl` without a body asks the compiler to write it from the type's fields:
```
impl Equatable<Point> for Point;    // equal when every field is equal
impl Hashable for Point;            // combines the fields' hashes
impl ToText for Point;              // "Point(x: 1, y: 2)"
impl Comparable<Point> for Point;   // compares field by field, in declaration order
```
- Only `Equatable`, `Hashable`, `ToText`, `Comparable`, `ToJson` and `FromJson` can be derived (see builtin.md for Json).
- Every field must implement the trait; otherwise it is a compile error.
- Fields of a subclass's parents come first. A class that extends another derives only if the parent implements the trait too.
- A derived `impl` follows the usual rules: it is written in the module of the type, or of the trait.

## Extending existing types
Functions are added to an existing type, including built-in types, with a trait and an `impl`:
```
// text/extras.st7
global trait TextExtras {
    function isBlank(): Bool;
    function initials(): Text;
}

impl TextExtras for Text {
    function isBlank(): Bool { return this.trim().size() == 0; }
    function initials(): Text {
        return Text.of(this.words().asList().map(w -> w[0]).asArray()...);
    }
}
```
```
import TextExtras from "text/extras";

"  ".isBlank();        // true
"Ada Lovelace".initials();   // "AL"
```
- The trait's functions can be called on the type wherever the trait is visible: in its module, or where it is imported.
  Without the import, `"  ".isBlank()` is a compile error.
- Inside the `impl`, `this` is the value, and only the type's members visible to the trait's module can be used
  (a built-in type's `global` members).
- A member of the type takes precedence over a trait function with the same name and parameters.
  Two visible traits that add the same function to a type make calls to it a compile error;
  call it through the trait instead: `TextExtras.isBlank("  ")`.

## Trait inheritance
A trait can extend other traits. Implementing it then requires implementing those too.
```
global trait Named {
    Text: name { get; }
}

global trait Greeter extends Named {
    function greet(): Text {
        return "hello from {name}";      // Named's members can be used
    }
}

impl Named for Robot { Text: name { get { return "R2"; } } }
impl Greeter for Robot { }              // ok: Robot already implements Named
```
A type implementing `Greeter` can be used wherever a `Named` is expected.

## Static functions
A trait can declare `static` functions. They are called on a type, not a value,
and are useful together with `Self` and generic bounds:
```
global trait Default {
    static function default(): Self;
}

function <T extends Default> orDefault(Option<T>: value): T {
    return value ?: T.default();
}
```

## Self
Inside a trait, `Self` is the type the trait is implemented for.
It lets a trait talk about "the same type as this one":
```
global trait Copyable {
    function copy(): Self;
}

impl Copyable for Point {
    function copy(): Point {          // Self is Point here
        return Point(x, y);
    }
}
```
Inside a class, `Self` is that class. In an `open` class, a function returning `Self` must be overridden
by every subclass, so that it always returns the subclass's own type.
Built-in functions returning `Self`, such as `Error.wrap`, are exempt: the compiler provides them for every subclass.
A trait that uses `Self` in a parameter (such as `function equals(Self: other): Bool`) can only be used as a bound,
not as a type on its own, since two values of the trait could be of different types.

## Traits as types
A trait can be used as a type. A value of that type can be any type that implements the trait.
```
Shape[]: shapes = [Circle(1.0), Square(2.0)];
for (Shape: s : shapes) {
    System.output(s.describe());
}
```

## Traits in generic bounds
`extends` in a bound accepts classes and traits. Several bounds are joined with `&`.
```
function <T extends Comparable<T>> max(T: a, T: b): T {
    return a >= b ? a : b;
}

function <T extends Shape & ToText> report(T: shape) {
    System.output("{shape}: {shape.area()}");
}
```

## Built-in traits
These traits are used by the language itself. `Sendable` is also built in, but cannot be implemented: the compiler decides
which types are `Sendable` (see concurrency.md).

### Equatable
```
trait <in T> Equatable {
    function equals(T: other): Bool;
}
```
Gives `==` and `!=` (see type.md). Numbers, `Bool`, `Char`, `Text`, arrays, tuples, `List`, `Set`, `Map`, `Option`, `Result`
and enums implement it already.

### Comparable
```
trait <in T> Comparable {
    function compare(T: other): Int32;    // negative if this is less, 0 if equal, positive if greater
}
```
Gives `<=>`, `<`, `<=`, `>` and `>=`, and is used by `List.sort()`, `Stream.sorted()`, `Iterable.min()` and `max()`, and `Stream.min()` and `max()` without a comparator.
Numbers, `Char`, `Text` and tuples implement it already (`Char` and `Text` compare code points).

### Hashable
```
trait Hashable {
    function hash(): UInt64;
}
```
Required for `Map` keys. Values that are `==` must have the same hash.
Integers, `Bool`, `Char`, `Text`, enums, arrays, tuples, `Option` and `Result` implement it already. Floats do not, since `NaN != NaN`.

### ToText
```
trait ToText {
    function toText(): Text;
}
```
Used by text interpolation and by `+` with a text (see type.md).
Numbers, `Bool`, `Char`, `Text`, enums, arrays, tuples, `List`, `Set`, `Map`, `Option` and `Result` implement it already
(arrays and lists as `[1, 2, 3]`, sets as `{1, 2, 3}`, tuples as `(1, 2)`, enums by their name,
enum values with data like data classes: `Circle(radius: 1.0)`).

### Iterable
```
trait <out T> Iterable {
    function iterator(): Iterator<T>;

    // lazy: each gives an Iterable that computes its values as they are read
    function <U> map(Function<T, U>: mapper): Iterable<U> { ... }
    function filter(Function<T, Bool>: predicate): Iterable<T> { ... }
    function take(Int32: count): Iterable<T> { ... }
    function skip(Int32: count): Iterable<T> { ... }
    function takeWhile(Function<T, Bool>: predicate): Iterable<T> { ... }
    function <U> zip(Iterable<U>: other): Iterable<(T, U)> { ... }    // stops at the shorter one
    function enumerate(): Iterable<(Int32, T)> { ... }                // (index, value), from 0

    // eager: read the values now
    function forEach(Function<T, Void>: action) { ... }
    function first(): Option<T> { ... }
    function count(): Int64 { ... }
    function count(Function<T, Bool>: predicate): Int64 { ... }
    function sum(): T { ... }                                       // T must be Numeric; 0 when empty
    function product(): T { ... }                                   // T must be Numeric; 1 when empty
    function min(): Option<T> { ... }                               // T must be Comparable
    function max(): Option<T> { ... }
    function <K> groupBy(Function<T, K>: key): Map<K, List<T>> { ... }   // K must be Hashable
    function <K> countBy(Function<T, K>: key): Map<K, Int64> { ... }
    function any(Function<T, Bool>: predicate): Bool { ... }
    function all(Function<T, Bool>: predicate): Bool { ... }
    function <U> reduce(U: start, Function<U, T, U>: combine): U { ... }
    function asList(): List<T> { ... }
    function asStream(): Stream<T> { ... }
}

trait <out T> Iterator {
    function next(): Option<T>;     // empty when there are no more values
}
```
Anything `Iterable` can be used in a `for (T: x : container)` loop.
The default functions work on every `Iterable`, including generators (see functions.md):
```
for ((Int32: i, Text: name) : names.enumerate()) { }
naturals().filter(n -> n % 2 == 0).map(n -> n * n).take(5).asList();   // [0, 4, 16, 36, 64]
```
A lazy `Iterable` can be read again, starting over, if its source can: arrays, `Text`, `List`, `Set`, `Map` and generators.
Over a `Stream` or `Channel` it can be read once, like its source.
A type's own function with the same name and parameters wins, so `List.map` still gives a `List` and `Stream.filter` a `Stream`;
`Stream.count()` does not hide `count(predicate)`.
To use the trait's version instead, call it through the trait: `Iterable.map(set, f)` gives a lazy `Iterable`
even where `Set.map` would need a `Hashable` result.

Arrays, `Text` (as `Char`s), `List`, `Set`, `Map` (as `(K, V)` tuples, see type.md), `Stream` and `Channel` implement it already.

### AsyncIterable
```
trait <out T> AsyncIterable {
    function asyncIterator(): AsyncIterator<T>;      // not iterator(): a Channel is Iterable too
}

trait <out T> AsyncIterator {
    async function next(): Option<T>;
}
```
Anything `AsyncIterable` can be used in a `for await (T: x : source)` loop (see functions.md).
Async generators and `Channel` implement it already.

### Closeable
```
trait <out E extends Error> Closeable {
    function close(): Result<Void, E>;
}
```
Used by `use` declarations (see errors.md). `Reader` implements `Closeable<IOError>`;
a type whose close cannot fail implements `Closeable<Never>`.

### Numeric
```
trait Numeric extends Equatable<Self>, Comparable<Self>, ToText {
    static function zero(): Self;
    static function one(): Self;
}
trait Integer extends Numeric, Hashable { }
trait Float extends Numeric { }
```
A type parameter bounded by `Numeric` can use `+`, `-`, `*`, `/` and unary `-` on its values,
and the comparison operators. `Integer` adds `%`, the bitwise operators and the wrapping operators.
```
function <N extends Numeric> sum(N...: values): N {
    val total = N.zero();
    for (N: v : values) total += v;
    return total;
}

sum(1, 2, 3);        // 6, an Int32
sum(1.5, 2.5);       // 4.0, an Float64
```
All integer types implement `Integer`, and `Float32` and `Float64` implement `Float`.
`Numeric` cannot be implemented by other types: it is only used as a bound.
Since it uses `Self`, `Numeric` cannot be used as a type on its own (see [Self](#self)).

## Operators
The arithmetic and bitwise operators, and unary `-` and `!`, are defined with `operator` (see operators.md).
Comparison and equality operators cannot be defined with `operator`; implement `Comparable` and `Equatable` instead.
