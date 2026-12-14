# Control flow

Conditions accept any value; it is converted to `Bool` by the truthiness rules in type.md.

## if
```
if (condition) {}
else if (condition) {}
else {}


const B = true;
if (B)

const X = 1, Y = 2, Z = 3;
if (X < Y < Z)

val items = List.of(1, 2);
if (items.first() as first)     // an Option, see errors.md

// unwrap a Result (see errors.md)
if (parse(s) as num) {}
else (e) {}
```

### is
`value is pattern` tests one pattern (see [Patterns](#patterns)) and gives a `Bool`.
Variables the pattern binds can be used where the test is known to be true.
```
if (shape is Shape.Circle(val r)) {
    System.output("a circle of radius {r}");
}

if (animal is Dog: d && d.isGoodBoy()) { }       // the right side of && sees d

while (next() is Token.Word(val w)) { words.add(w); }

val isOrigin = point is (0, 0);                  // no bindings: a plain Bool
```
- Bindings are in scope in the rest of an `&&` chain after the test, and in the `if` or `while` body when the test is the whole condition
  or part of an `&&` chain in it. They are not in scope in an `else`, or after `||` or `!`.
- A guard cannot follow the pattern; use `&&` instead.
- A top-level `|` in the pattern must be in parentheses: `c is (Color.RED | Color.BLUE)`.
- To unwrap an `Option` or `Result`, use `as` (see errors.md); `is` does not unwrap them.

## for
```
for (initialization; comparison; increment) {}
then {}

for (Type: t : container) {}    // container is anything Iterable (see traits.md)
then {}

for (val t : container) {}      // the same, with t's type inferred from the container


for (val i = 0; i < 100; i++)
for (Int32: i : Stream.of(1, 2, 3))
for (Int32: i : 1..100)
for (Char: c : "Some text")
for (val c : "Some text")                                    // c is a Char
for ((Text: key, Text: value) : Map.of(("key", "value")))   // destructuring a tuple, see type.md

val myList = List.of(MyClass());
for (MyClass: o : myList)


for (val i = 0; i < 100; i++)
{
    // some stuff
} then {
    System.output("Done counting to " + i);
    // prints "Done counting to 100"
}

for (val i = 0; i < 100; i++)
{
    if (i > 50) break;
} then {
    System.output("We stopped at " + i + " this time");
    // prints "We stopped at 51 this time"
}
```

## while
```
while (comparison) {}
then {}

do {} while (comparison)
then {}


while (true) {}
while (i++ < b) {}

do { a++; } while (a < b);
```

### Special keywords in FOR and WHILE
```
// continue;
Stops the current iteration, and goes on to the next one

// break;
Exits the loop
```

### Labels
A loop can be given a label, written before it with a colon. `break` and `continue` can then name the loop they apply to,
so an inner loop can stop or continue an outer one.
```
outer: for (Int32: row : 0..9) {
    for (Int32: col : 0..9) {
        if (grid[row][col] == target) {
            found = (row, col);
            break outer;            // leaves both loops
        }
        if (grid[row][col] < 0) continue outer;   // goes on to the next row
    }
}
```
- Without a label, `break` and `continue` apply to the innermost loop.
- A label is only visible inside its loop, and must not repeat the label of an enclosing loop.
- When `break outer` leaves several loops, the `then` block of each loop it leaves runs, innermost first.

`for` and `while` loops can unwrap `Result`s and handle their errors with `else (Type: e)` after the body (see errors.md).

### Special keywords after FOR and WHILE
```
// then {}
Always runs after the loop ends (normally or by break),
and has access to the variables declared in the loop header.
```


## switch
Cases are tested from top to bottom and only the first matching case runs.
There is no fallthrough.

A case matches when:
- the case is a value, and it equals the subject (`==`)
- the case is a type, and the subject is an instance of it (or implements it, for a trait)
- the case is a `RegEx`, the subject is `Text`, and the whole text matches the pattern
- the case is `a | b`, and either `a` or `b` matches
- the case is a pattern, and the subject has its shape (see [Patterns](#patterns))

```
switch (condition) {
    case expected: {
        // code
    }

    // without a default, a switch statement does nothing when no case matches
    // (a switch over an enum must still cover every value)
    default: {
        // code
    }
}


// cases are tried in order, and only the first that matches runs
val a = "test";
switch (a) {
    case "test" | "demo": {
        System.output("a constant");
    }

    case RegEx("t.*"): {
        System.output("starts with t");
    }

    case Text: {
        System.output("any other text");     // covers everything left; a case after it would be a compile error
    }
}


val c = 2;
switch (c) {
    case ..3: {
        // a range matches the values it contains: 0 to 3
    }

    case 4..9: {
    }
}

// type cases are useful when the subject's type is a trait
ToText: v = 5;
switch (v) {

    // an Int32 or an Int64
    case Int32 | Int64: {
        System.output("an integer: {v}");
    }

    // an Float32 or an Float64
    case Float32 | Float64: {
        System.output("a float: {v}");
    }
}
```

### Patterns
A case label can be a pattern, which checks the shape of the subject and takes it apart into new variables.
```
_                       matches anything
42, "text"              a value: matches if equal (==)
..3, 1..5, 0..<5, 'a'..'z'  a range: matches the integers or chars it contains
Int32                     a type: matches values of that type (or subclass, or trait implementation)
val name                matches anything, and names it
Int32: name               matches values of that type, and names them as that type
(p1, p2, ...)           a tuple: matches if each element matches its pattern
Shape.Circle(p1)        an enum value with data: matches that value, and its fields against the patterns
Point(p1, p2)           a data class: matches instances, and their fields against the patterns
p1 | p2                 either pattern (both sides must bind the same names, with the same types)
```
New variables are always introduced with `val` or `Type:`; a bare name is a value to compare with.
```
val limit = 10;
switch (point) {
    case (0, 0):                  { System.output("origin"); }
    case (val x, 0):              { System.output("on the x axis at {x}"); }
    case (limit, val y):          { System.output("at the limit, y = {y}"); }   // limit is compared, not bound
    case (val x, val y) if x == y: { System.output("on the diagonal"); }
    default:                      { System.output("somewhere else"); }
}
```
- A pattern can be followed by a **guard**, `if condition`: the case only matches if the condition is also true.
  The guard can use the pattern's variables.
- Variables from a pattern are in scope in the guard and the case's block.
- A switch is checked for coverage: over an enum, every value must be covered, and over a union every member type
  (guarded cases do not count), unless there is a `default`. A switch expression must always be covered (see "switch as an expression" below).
- A case that can never match, because earlier cases cover everything it would match, is a compile error.

When the subject is a `Result`, the cases match its value and `else (Type: e)` handlers
after the cases handle its error (see errors.md).

### switch as an expression
A switch can be used as a value. A case gives its value with `yield`.
`return` inside a case always returns from the enclosing function.
A switch expression must have a `default` case, or cases that cover every possible value (such as every value of an enum), so that it always yields a value.
```
val b = switch (a) {
    case "test": {
        yield "b value";
    }
    default: {
        yield "other";
    }
};
```
