# Traits

A trait is a set of functions a type can provide.
It is declared on its own, and implemented for a type separately with `impl`,
so traits can be added to any type: your own classes, enums, and built-in types.

## Declaring a trait
```
global trait Shape {
    function area(): f64;                 // required: every impl must define it

    function describe(): text {           // default: an impl may replace it
        return "a shape of area {area()}";
    }
}
```
- Functions in a trait are `global`: anyone who can see the trait can call them.
- A trait can also require properties, written without bodies: `f64: radius { get; }`.
- A function without a body is required; one with a body is a default.
- Traits can have generic parameters, like classes: `trait <T> Container { ... }`.

## Implementing a trait
```
global class Circle {
    f64: radius;
    Circle(f64: radius) { this.radius = radius; }
}

impl Shape for Circle {
    function area(): f64 {
        return Math.PI * radius * radius;
    }
}

val c = Circle(2.0);
c.area();         // 12.56...
c.describe();     // "a shape of area 12.56..."
```
- Inside an `impl`, the type's members can be used directly, including private ones.
- An `impl` must define every required function, and only functions the trait declares.
- A type implements a trait at most once for each set of type arguments.
- An `impl` can be written in the module that declares the trait, or the module that declares the type.
  It applies wherever both the trait and the type are visible.

Traits can be implemented for built-in types:
```
impl Shape for f64 {
    function area(): f64 { return this * this; }    // `this` is the value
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
A trait that uses `Self` in a parameter (such as `function equals(Self: other): bool`) can only be used as a bound,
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
These traits are used by the language itself.

### Equatable
```
trait <in T> Equatable {
    function equals(T: other): bool;
}
```
Gives `==` and `!=` (see type.md). Numbers, `bool`, `text`, arrays, tuples, `List`, `Set`, `Map`, `Option`, `Result`
and enums implement it already.

### Comparable
```
trait <in T> Comparable {
    function compare(T: other): i32;    // negative if this is less, 0 if equal, positive if greater
}
```
Gives `<=>`, `<`, `<=`, `>` and `>=`, and is used by `List.sort()`, `Stream.sorted()`, `Stream.min()` and `Stream.max()` without a comparator.
Numbers, `text` and tuples implement it already (`text` compares code points in order).

### Hashable
```
trait Hashable {
    function hash(): u64;
}
```
Required for `Map` keys. Values that are `==` must have the same hash.
Numbers, `bool`, `text`, enums, arrays, tuples, `Option` and `Result` implement it already.

### ToText
```
trait ToText {
    function toText(): text;
}
```
Used by text interpolation and by `+` with a text (see type.md).
Numbers, `bool`, `text`, enums, arrays, tuples, `List`, `Map`, `Option` and `Result` implement it already
(arrays and lists as `[1, 2, 3]`, tuples as `(1, 2)`, enums by their name).

### Iterable
```
trait <T> Iterable {
    function iterator(): Iterator<T>;
}

trait <T> Iterator {
    function next(): Option<T>;     // empty when there are no more values
}
```
Anything `Iterable` can be used in a `for (T: x : container)` loop.
Arrays, `text` (by character), `List`, `Set`, `Map` (as `(K, V)` tuples, see type.md), `Stream` and `Channel` implement it already.

## Operators
The arithmetic and bitwise operators, and unary `-` and `!`, are defined with `operator` (see operators.md).
Comparison and equality operators cannot be defined with `operator`; implement `Comparable` and `Equatable` instead.
