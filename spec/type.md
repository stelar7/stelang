# Types

## Primitives
```
i8  i16  i32  i64     signed integers
f32  f64              floating point
bool
text
null
T[]                   array of T
Result<T, E>          a T or an error E (see errors.md)
```

## Comments
```
// line comment

/* block
   comment */
```

### text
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

### Integers
```
Integers are signed two's complement numbers of the width in their name:
i8 (8 bits), i16, i32, i64.
An integer literal without other type information is an i32;
if it does not fit in an i32 it is an i64.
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
```

Integers are never converted implicitly between widths if the value could be lost:
`i32` to `i64` is implicit, `i64` to `i32` requires a cast.

### Floats
```
Floats are IEEE 754 numbers: f32 (single precision) and f64 (double precision).
A float literal is an f64 unless the context requires an f32.
```

```
32.5
5.0000001
86546412.6549684316574
```

### bool
```
A truthy or falsy value. Any value can be used where a bool is expected:

TRUE;
- true
- Any number greater than 0
- Any object that is not null (including empty text and empty arrays),
  except a Result holding an error
- A Result holding a value (whatever the value is)

FALSE;
- false
- Any number 0 or below (including -0.0)
- NaN
- null
- A Result holding an error
```

### null
```
Special value denoting emptiness;
null
```

### Array
```
//  [1, 2, 3]
val     arr = [1, 2, 3];
i32[]:  arr = [1, 2, 3];
val     arr = 1..3;     // ranges are inclusive on both ends

// [0, 1, 2, 3]
val     arr = ..3;      // a range without a start begins at 0

// first element
arr[0]
// second element
arr[1]

// last element
arr[-1]
// second last element
arr[-2]
```
Indexing outside `-size .. size - 1` panics (see errors.md).

Arrays have:
```
.size(): i32
.asList(): List<T>
```
