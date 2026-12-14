# Control flow

Conditions accept any value; it is converted to `bool` by the truthiness rules in type.md.

## if
```
if (condition) {}
else if (condition) {}
else {}


const b = true;
if (b)

const x = 1, y = 2, z = 3;
if (x < y < z)

const items = List.of(1, 2);
if (items.first() as first)     // an Option, see errors.md

// unwrap a Result (see errors.md)
if (parse(s) as num) {}
else (e) {}
```

## for
```
for (initialization; comparison; increment) {}
then {}

for (Type: t : container) {}    // container is anything Iterable (see traits.md)
then {}


for (val i = 0; i < 100; i++)
for (i32: i : Stream.of(1, 2, 3))
for (i32: i : 1..100)
for (text: c : "Some text")
for ((text: key, text: value) : Map.of(("key", "value")))   // destructuring a tuple, see type.md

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
- the case is a `RegEx`, the subject is `text`, and the whole text matches the pattern
- the case is `a | b`, and either `a` or `b` matches

```
switch (condition) {
    case test: {
        // code
    }

    // default is added automatically if not specified
    default: {
        // code
    }
}


// these all match, but only the first will run
val a = "test";
switch (a) {
    case "test": {
        System.output(a);
    }

    case text: {
        System.output(a);
    }

    case RegEx("test"): {
        System.output(a);
    }

    // text object or "test" constant
    case text | "test": {
        System.output(a);
    }
}


val c = ..3;
switch (c) {
    case ..3: {
        // this matches because it is the same value
    }

    case [0, 1, 2, 3]: {
        // this would also match, because it is the same value
    }
}

// type cases are useful when the subject's type is a trait
ToText: v = 5;
switch (v) {

    // an i32 or an i64
    case i32 | i64: {
        System.output("an integer: {v}");
    }

    // an f32 or an f64
    case f32 | f64: {
        System.output("a float: {v}");
    }
}
```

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
