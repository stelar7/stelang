# Types

## Overview
```
Int8  Int16  Int32  Int64     signed integers
UInt8  UInt16  UInt32  UInt64     unsigned integers
Float32  Float64              floating point
Bool
Char                  one Unicode code point
Text
T[]                   array of T
Option<T>             a T, or nothing (see errors.md)
Result<T, E>          a T, or an error E (see errors.md)
Function<A..., R>     a function or lambda (see functions.md)
(A, B, ...)           a tuple of two or more values
Void                  no value; only used as a return type or type argument
```
There is no `null`. A value that may be missing is an `Option<T>`.

## Comments
```
// line comment

/* block
   comment */

/// doc comment
```
Doc comments and annotations are described in docs.md.

## Text
```
"this is some text"

"""
this is some
multiline
text
that only ends after the quotes
"""
```

Escapes in single-line text: `\n \t \r \\ \" \0 \u{1F600}`.
Multiline text is raw: no escapes are processed.

`size()` and indexes count Unicode code points. `s[i]` is the `Char` at `i`, and panics outside `-size .. size - 1`, like arrays;
`s.at(i)` gives an `Option<Char>` instead.

### Char
A `Char` is one Unicode code point, written in single quotes: `'a'`, `'\n'`, `'\''`, `'\u{1F600}'`.
Text escapes work in char literals, plus `\'`.
```
for (Char: c : "héllo") { }          // a text is Iterable<Char>
"héllo".at(1);                       // Option<Char>: 'é'
UInt32('A');                            // 65: the code point
Char.of(65);                         // Option<Char>: 'A' (empty if not a valid code point)
"ab" + 'c';                          // "abc": `+` with a text converts the Char
"{'x'}";                             // "x"
'a'..'e';                            // a Char[]: ['a', 'b', 'c', 'd', 'e']
```
- `Char` is `Equatable`, `Comparable` (by code point), `Hashable` and `ToText`, but not `Numeric`: `'a' + 1` is a compile error.
- A char range works as a case pattern: `case 'a'..'z':`. A char range needs both ends: `..'z'` is a compile error.
- Slicing a text gives a text, not chars: `"hello"[1..3]` is `"ell"`.


### Building text
Values can be put into text in two ways. Both use the `ToText` trait (see traits.md).

**Interpolation**: an expression in `{ }` inside a text literal is converted to text and inserted.
Write `{{` and `}}` for literal braces. This works in single-line and multiline text.
```
val n = 3;
"count: {n}"            // "count: 3"
"next: {n + 1}"         // "next: 4"
"{{n}}"                 // "{n}"
```

**`+`**: when one side of `+` is a `Text`, the other side is converted to text.
```
"count: " + n           // "count: 3"
n + " items"            // "3 items"
1 + 2 + " items"        // "3 items": evaluated left to right, 1 + 2 happens first
```
Using a value whose type does not implement `ToText` in either form is a compile error.

## Integers
```
Signed integers are two's complement numbers: Int8 (8 bits), Int16, Int32, Int64.
Arithmetic that overflows panics; use the wrapping operators `+%`, `-%` and `*%` to wrap instead (see operators.md).
Unsigned integers have no sign: UInt8 (0 to 255), UInt16, UInt32, UInt64.
An integer literal without other type information is an Int32;
if it does not fit in an Int32 it is an Int64.
```

```
5
32
86546

// digits can be separated with _
100_000_000

// 0x prefixes hex digits
0x0F
0x0FADCD13

// 0b prefixes binary digits (leading 0s are ignored)
0b1 // 1
0b0000001 // 1

0b100 // 4
0b0000100 // 4

0b1000000 // 64
0b00000001000000 // 64

// a suffix gives the type
255u8
-1i64
```

### Conversions
Integers convert implicitly only when every value fits: to any wider integer type that holds every value
(`Int8` to `Int16`, `UInt8` to `Int16` or `UInt16`, `UInt32` to `Int64`, and so on, but never signed to unsigned),
and to an `Float64` if the integer has at most 32 bits.
Other conversions are written by calling the type:
```
Int32(x)              // wraps if x does not fit (keeps the low bits), truncates floats toward zero
Int32.checked(x)      // an Option<Int32>: empty if x does not fit, or is NaN or infinite
UInt8(300)             // 44
UInt8.checked(300)     // empty
```

## Floats
```
Floats are IEEE 754 numbers: Float32 (single precision) and Float64 (double precision).
A float literal is an Float64 unless the context requires an Float32.
```

```
32.5
5.0000001
86546412.6549684316574
```

## Bool
```
true
false
```
Any value can be used where a `Bool` is expected:

```
TRUE;
- true
- Any number greater than 0
- An Option holding a value, or a Result holding a value (whatever the value is)
- Any other value (including empty Text and empty arrays)

FALSE;
- false
- Any number 0 or below (including -0.0)
- NaN
- An empty Option
- A Result holding an error
```

## Equality
`==` and `!=` compare values, using the `Equatable` trait (see traits.md):
- numbers, `Bool`, `Char` and `Text` compare by value
- arrays, tuples, `List`, `Set`, `Map`, `Option` and `Result` compare their contents with `==`
- enum values are equal only to themselves, except values with data, which are equal when their fields are (see classes.md)
- a class can be compared with `==` only if it implements `Equatable`; otherwise it is a compile error

`===` and `!==` compare identity: whether two references are the same object.
They are only allowed on class instances and arrays.
```
val a = Point(1, 2);
val b = Point(1, 2);
a == b     // true, if Point implements Equatable by comparing x and y
a === b    // false: two different objects
a === a    // true
```

## Tuples
A tuple holds a fixed number of values, each with its own type. It is written in parentheses, with at least two values.
```
(Text, Int32): entry = ("apples", 3);
val point = (1.5, -2.0);            // (Float64, Float64)

entry.0       // "apples"
entry.1       // 3
```
Tuples are values: they cannot be changed after they are created.
They are `Equatable`, `Hashable`, `Comparable` (element by element, from the first) and `ToText` (`("apples", 3)`)
when all their element types are.
A tuple type is `out` in every element (see classes.md): a `(Circle, Int32)` is a `(Shape, Int32)`.

A function can return several values as a tuple:
```
function divide(Int32: a, Int32: b): (Int32, Int32) {
    return (a / b, a % b);
}
```

### Destructuring
A tuple can be taken apart into variables, in a declaration or a `for` loop.
Either `val (...)` infers every part, or each part has a type; in both, `_` skips a part.
```
val (q, r) = divide(17, 5);                 // q is 3, r is 2
(Int32: quotient, _) = divide(17, 5);         // a type for each part; _ skips one

for ((Text: name, Int32: count) : counts) {   // a Map is Iterable as (K, V) tuples
    System.output("{name}: {count}");
}
for (val (name, count) : counts) { }        // the same, with inferred types
```
`(x)` with one value is just `x` in parentheses, not a tuple.

## Arrays
```
//  [1, 2, 3]
val     arr = [1, 2, 3];
Int32[]:  arr = [1, 2, 3];
val     arr = 1..3;     // ranges are inclusive on both ends

// [0, 1, 2, 3]
val     arr = ..3;      // a range without a start begins at 0

// [0, 1, 2]
val     arr = 0..<3;    // ..< leaves out the end: 0..<n has n values
val     arr = ..<3;     // the same

// first element
arr[0]
// second element
arr[1]

// last element
arr[-1]
// second last element
arr[-2]
```
Indexing with `[]` outside `-size .. size - 1` panics (see errors.md).
Use `.get(index)` for an `Option` instead.
`.indices()` gives every valid index, `0..<size()`: `for (Int32: i : arr.indices())`. Lists and text have it too.

### Slicing
Indexing with a range written in the brackets (`a..b`, `a..<b`, `..b`, `..<b` or `a..`) gives a new array with those elements.
Only that syntax slices: a variable holding a range is an array (`Int32[]`, or `Char[]` for `'a'..'z'`), and indexing with an array is a compile error. Both ends are included with `..`; `..<` leaves out the end.
`a..` (only inside `[]`) goes to the end.
```
val arr = [10, 20, 30, 40, 50];
arr[1..3];       // [20, 30, 40]
arr[..1];        // [10, 20]
arr[3..];        // [40, 50]
arr[1..<3];      // [20, 30]
"hello"[1..3];   // "ell": text slices by character
list[2..];       // a List is sliced the same way
```
- A slice is a copy: changing it does not change the original.
- A range end outside the array panics; an empty range (`3..2`) gives an empty slice.
- Negative indexes are not allowed in a slice; use `arr[(arr.size() - 2)..]`.

Arrays have:
```
.size(): Int32
.indices(): Int32[]               // 0..<size()
.get(Int32): Option<T>
.asList(): List<T>
```

## Union types
`A | B` is a value that is either an `A` or a `B`. Unions can be written anywhere a type can, or named with an alias:
```
Int32 | Text: id = 42;
id = "abc-42";                          // either member can be assigned

type Cell = Int64 | Float64 | Text;           // a named union
Cell[]: row = [1, 2.5, "x"];
(Int32 | Text)[]: ids = [1, "two"];       // parentheses group a union
```
An integer literal given to a union becomes its integer member (`1` in a `Cell` is an `Int64`).
With several integer members it is a compile error; add a suffix: `1i32`. A float literal likewise needs exactly one float member.
- A value of any member type can be used where the union is expected. A union of errors (`ParseError | IOError`, see errors.md) is the same feature.
- Only what every member has can be used directly: a function of a trait that every member implements, such as `toText()`,
  or `==` if every member is `Equatable`. Anything else needs narrowing first.
- Narrow with `is` (see control.md), or with a `switch` whose cases are types; the switch must cover every member, or have a `default`:
```
function describe(Cell: c): Text {
    if (c is Text: t) return "text {t}";
    return switch (c) {
        case Int64: n: { yield "integer {n}"; }
        case Float64: x: { yield "float {x}"; }
        case Text: t: { yield "text {t}"; }
    };
}
```
- Unions are flattened and unordered: `(A | B) | C` is `A | B | C`, and `A | B` is `B | A`. A repeated member counts once.
  A member that is a subclass of another member is absorbed: `IOError | NotFoundError` is `IOError`.
- `Void` and `Never` cannot be members. `Option<A | B>` is fine; for "a value or nothing", use `Option`, not a union.
- A union is not a class: it cannot be extended, implemented or constructed.

## Type aliases
`type` gives another name to a type. The alias and the type are the same, and can be mixed freely:
```
type Handler = Function<Request, Response>;
type <T> Pair = (T, T);

Handler: h = req -> render(req);
Pair<Int32>: p = (1, 2);
```
`distinct type` makes a new type with the same values, which does not mix with the original:
```
distinct type UserId = Int64;
distinct type OrderId = Int64;

val u = UserId(42);          // created by calling it
u.value;                     // 42: the Int64 inside
function find(UserId: id): Option<User> { }
find(u);                     // ok
find(42);                    // compile error: an Int64 is not a UserId
find(OrderId(42));           // compile error
```
- A distinct type gets `Equatable`, `Hashable`, `Comparable` and `ToText` from the original if it has them, comparing only with itself.
  It gets no other functions or operators; add them with `impl` or a trait (see traits.md).
- Aliases are declared at the top level of a module or in a class, like classes; `global` exports them.
- A distinct type is `Sendable` when the original is (see concurrency.md).
- An alias cannot refer to itself, directly or through other aliases.
- `type` and `distinct` are keywords only at the start of these declarations.
