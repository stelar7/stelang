# Operators

## Comparison
```
==  Equal
!=  Not equal
>   Left greater than right
>=  Left greater than or equal to right
<   Left less than right
<=  Left less than or equal to right
<=> Comparison (-1 if left is less, 0 if equal, 1 if greater)
=== Same object (identity)
!== Not the same object
```
`==` and `!=` use the `Equatable` trait; the ordering operators and `<=>` use `Comparable` (see traits.md).
`===` and `!==` are only allowed on class instances and arrays (see type.md).

##### Chained Comparison
Comparisons can be chained. A chain is evaluated pairwise on adjacent operands,
and every operand is evaluated at most once:
```
a < b < c    // (a < b) && (b < c)
a != b != c  // (a != b) && (b != c); a and c may still be equal
a == b == c
a > b > c
a >= b >= c
a <= b <= c
```
`<=>` cannot be chained, since its result is not a `Bool`. `===` and `!==` cannot be chained either.

## Arithmetic

Integer arithmetic **panics on overflow**: when the result does not fit in the type (see errors.md).
This includes `++`, `--`, unary `-` (on the most negative value), and converting a negative value with unary `-` to an unsigned type.
For arithmetic that should wrap around (two's complement), use the wrapping operators:
```
+%  -%  *%       wrapping add, subtract, multiply
+%= -%= *%=      their compound forms

255u8 + 1u8      // panics
255u8 +% 1u8     // 0
```
Float arithmetic never panics: it follows IEEE 754 (overflow gives infinity).

```
+ Addition; with a Text on either side, joins the two as Text (see type.md)
- Subtraction
* Multiply
/ Divide (integer division truncates toward zero; integer division by 0 panics)
% Remainder (has the sign of the left operand; by 0 panics)
```

```
Unary + and - are prefix operators that bind tighter than any binary operator:

+5    // 5
-5    // -5
a * -5  // a * (-5)
```

```
Increment and decrement work on variables only (not on `const`):

++i prefix increment: increments i, then yields the new value
i++ postfix increment: yields the old value, then increments i
--i prefix decrement
i-- postfix decrement

{
    val i = 0;
    val j = i++ + 3;
    // j == 3 (0 + 3), i == 1

    j = ++i + 3;
    // i == 2, j == 5 (2 + 3)
}
```
Modifying a variable more than once in the same expression (e.g. `i = i++ + 3`) is a compile error.

## Logic
```
&& And (short-circuit)
|| Or  (short-circuit)
!  Not
```

## Bitwise
```
& And
| Or
^ Xor

<< Shift left
>> Shift right

// shifts always shift in 0s
```

## Assignment
```
= Set
```

The arithmetic, logic and bitwise operators have a compound form `op=`,
where `a op= b` means `a = a op b` (and `a` is evaluated only once):
```
a += b   // a = a + b
a -= b   // a = a - b
a *= b   // a = a * b
a /= b   // a = a / b
a %= b   // a = a % b

a &&= b  // a = a && b
a ||= b  // a = a || b

a &= b   // a = a & b
a |= b   // a = a | b
a ^= b   // a = a ^ b
a <<= b  // a = a << b
a >>= b  // a = a >> b
```
Comparison operators have no compound form.

Assignment is a statement, not an expression: `if (a = b)` is a compile error.

## Option operators
`?.` and `?:` work on `Option` values (see errors.md):
```
a?.b        // if a holds a value, a.value().b, as an Option; otherwise an empty Option
a ?: b      // a's value if it holds one, otherwise b
```
```
Option<User>: user = users.first();
val city = user?.address?.city ?: "unknown";
// user?.address is an Option<Address>; ?.city gives an Option<text>; ?: gives a text
```
- If the member after `?.` is itself an `Option`, the result is not nested: `a?.b` gives an `Option<U>`, never an `Option<Option<U>>`.
- `a?.f(x)` calls `f` only if `a` holds a value; the arguments are only evaluated then.
- `a ?: b` is the same as `a catch b`; `b` is only evaluated if `a` is empty.
- `?.` and `?:` only work on `Option`. For a `Result`, use `catch`.

## Ternary
```
condition ? a : b    // a if condition is true, otherwise b
```
The condition follows the truthiness rules in type.md. A ternary takes no error handlers of its own; a `catch` after it applies to the ternary's value.
Ternaries nest to the right: `a ? b : c ? d : e` is `a ? b : (c ? d : e)`.

## Precedence
From highest to lowest. Binary operators of equal precedence are left-associative, except `?:` and the ternary, which are right-associative.
Assignment is a statement, not an operator (see below).
```
1.  ()  []  .  ?.  x++  x--             call, index, member, optional member, postfix
2.  ++x  --x  +x  -x  !  try  assert  await   prefix / unary (`try`, `assert` and `await` apply to the whole chain after them, see errors.md)
3.  *  /  %  *%
4.  +  -  +%  -%
5.  <<  >>
6.  &
7.  ^
8.  |
9.  ..  ..<                              range (`..<` leaves out the end)
10. <  <=  >  >=  ==  !=  <=>  ===  !== comparison (chainable, see above; `<=>`, `===` and `!==` are not)
    is                                   pattern test (see control.md); not chainable
11. &&
12. ||
12a. ?:                                 Option fallback (right-associative)
13. ? :                                  ternary
14. catch                                (see errors.md; handlers right after `try`/`return` belong to them)
15. =  +=  -=  *=  /=  %=  +%=  -%=  *%=  &&=  ||=  &=  |=  ^=  <<=  >>=
```

## Operator overloading
Operators are defined in a class body, with the following syntax. At least one parameter must be of that class.
Operators have no visibility modifier: they can be used wherever their class is visible.
```
global class Money {
    global Int64: cents { get; }

    Money(Int64: cents) { this.cents = cents; }

    operator + (Money: left, Money: right): Money {
        return Money(left.cents + right.cents);
    }
}
```
Overloadable: `+ - * / % & | ^ << >>` and unary `- !`. The wrapping operators cannot be overloaded.

### Index operators
`operator []` defines reading with `x[...]`, and `operator []=` defines writing with `x[...] = value`.
They take the object first, then one or more indexes; `[]=` takes the new value last.
```
global class Grid {
    Float64[]: cells;
    global Int32: width { get; }

    Grid(Int32: width, Int32: height) {
        this.width = width;
        cells = Float64.zeros(width * height);
    }

    operator [] (Grid: grid, Int32: x, Int32: y): Float64 {
        return grid.cells[y * grid.width + x];
    }

    operator []= (Grid: grid, Int32: x, Int32: y, Float64: value) {
        grid.cells[y * grid.width + x] = value;
    }
}

val g = Grid(3, 3);
g[1, 2] = 5.0;
g[1, 2] += 1.0;      // reads with [], then writes with []=
g[1, 2];             // 6.0
```
- A class can define several index operators with different index types.
- An index operator cannot fail; to report a missing index, return an `Option` from a function such as `get`.
- A class with `[]` but no `[]=` is read-only through indexes.
Compound assignments use the matching binary operator; they cannot be overloaded separately.
Comparison and equality operators come from the `Comparable` and `Equatable` traits instead (see traits.md).
