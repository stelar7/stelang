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
`<=>` cannot be chained, since its result is not a `bool`. `===` and `!==` cannot be chained either.

## Arithmetic

Arithmetic operators wrap on overflow (two's complement).

```
+ Addition; with a text on either side, joins the two as text (see type.md)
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

## Ternary
```
condition ? a : b    // a if condition is true, otherwise b
```
The condition follows the truthiness rules in type.md.
When the condition is a `Result`, the ternary can unwrap it and handle its errors with `catch` (see errors.md):
```
val doubled = parse(s) as n ? n * 2 catch (ParseError: e) -1 : 0;
```
Ternaries nest to the right: `a ? b : c ? d : e` is `a ? b : (c ? d : e)`.

## Precedence
From highest to lowest. Binary operators of equal precedence are left-associative,
except assignment, which is right-associative.
```
1.  ()  []  .  x++  x--                 call, index, member, postfix
2.  ++x  --x  +x  -x  !  try  assert    prefix / unary (`try` and `assert` unwrap the first Result in the chain after them, see errors.md)
3.  *  /  %
4.  +  -
5.  <<  >>
6.  &
7.  ^
8.  |
9.  ..                                   range
10. <  <=  >  >=  ==  !=  <=>  ===  !== comparison (chainable, see above; `<=>`, `===` and `!==` are not)
11. &&
12. ||
13. ? :                                  ternary (its `catch` handlers belong to it, see errors.md)
14. catch                                (see errors.md; handlers right after `try`/`assert` belong to them)
15. =  +=  -=  *=  /=  %=  &&=  ||=  &=  |=  ^=  <<=  >>=
```

## Operator overloading
Operators can be defined on your own classes with the following syntax:
```
operator + (MyClass: left, OtherClass: right): i32 {
    return left.some_field + right.other_field;
}
```
Overloadable: `+ - * / % & | ^ << >>` and unary `- !`.
Compound assignments use the matching binary operator; they cannot be overloaded separately.
Comparison and equality operators come from the `Comparable` and `Equatable` traits instead (see traits.md).
