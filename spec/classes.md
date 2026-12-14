# Classes

A class marked `global` can be imported by other modules (see modules.md).

Class bodies contain only declarations (fields, consts, constructors, functions and operators).
Statements must be inside a function.

```
class MyClass {
    function myFunction() {
        System.output("Hello World!");
    }
}
```

## Constructors
A constructor is declared with the class name and has no return type.
A class without a constructor gets a default one without parameters.
An instance is created by calling the class name.
A constructor can fail with `throws`; calling it then gives a `Result` (see errors.md).
```
class Point {
    i32: x;
    i32: y;

    Point(i32: x, i32: y) {
        this.x = x;
        this.y = y;
    }
}

val p = Point(1, 2);
```

## Properties
A property is a value with `get` and `set` accessors.
Unlike fields, properties can be `global`, and each accessor can have its own visibility.

### Auto properties
With `get;` and `set;` and no bodies, the property stores its value itself.
```
global class Account {
    global text: owner { get; set; }                  // anyone can read and change it
    global i64: balance { get; private set; }         // anyone can read it; only Account can change it
    global text: id { get; } = Random.text(8);        // read-only, with an initial value

    Account(text: owner) {
        this.owner = owner;
        this.balance = 0;
    }
}

val a = Account("Ada");
a.owner = "Ada Lovelace";    // ok
a.balance;                   // 0
a.balance = 100;             // compile error: the setter is private
```
A property without a `set` can only be assigned in an initializer or in a constructor.

### Accessors with bodies
`get` and `set` can have bodies. In a `set`, `value` is the new value;
in either, `field` is the value stored by the property.
```
global class Temperature {
    global f64: celsius {
        get;
        set {
            assert(value >= -273.15, "below absolute zero");
            field = value;
        }
    } = 0.0;

    global f64: fahrenheit {                  // computed: stores nothing, so it has no `field`
        get { return celsius * 9 / 5 + 32; }
        set { celsius = (value - 32) * 5 / 9; }
    }
}
```
- A property that uses `field`, or has an accessor without a body, stores a value; one that does neither is computed.
- Accessors cannot fail: a property's type cannot be a `Result`, and accessors cannot `throw`.
  Use a function for something that can fail.
- An accessor's visibility can be `global` or `private`, and cannot be wider than the property's.
- Properties can be `static`: `global static i32: instances { get; private set; }`.
- A trait can require a property: `i32: size { get; }` (see traits.md).

## Generics
Classes can have generic parameters, declared between `class` and the name.
When a generic type is used, the arguments come after the name.
```
class <X, Y> MyClass
{
    function add(X: x, Y: y)
    {
        return x + y;
    }
}

MyClass<i32, i32>: m = MyClass();
```

### Bounds
A generic parameter can be limited to a class and its subclasses with `extends`.
Inside the class or function, the parameter can be used as that class.
```
class <T extends Shape> Canvas {
    function draw(T: shape) {
        shape.render();       // ok: every T is a Shape
    }
}

Canvas<Circle>: c = Canvas();   // ok if Circle extends Shape
Canvas<text>: t = Canvas();     // compile error: text does not extend Shape
```
A bound can also be a trait, and several bounds are joined with `&`: `<T extends Shape & ToText>` (see traits.md).
A parameter without a bound accepts any type.

### Type arguments
Type arguments are usually inferred. They can be given explicitly after the name:
`Canvas<Circle>()`, `parse<i32>(s)`.
A `<` after a name is read as type arguments only when that name is a generic class or function;
otherwise it is the less-than operator.

Generic types are kept at runtime, so a type parameter can be used wherever a type is tested:
in `switch` cases, and in error handlers (see errors.md).

## Enums

Enums are classes with a fixed set of instances (their values).
Enum values are constants: their fields cannot be changed.

The parameters of an enum constructor are stored as read-only fields with the same name.

```
enum MyEnum {
    A, B, C, D;
}

enum MyEnum2 {
    A(2), B(5), C(8), D(10);
    MyEnum2(i32: value);
}

enum MyEnum3 {
    A(RegEx("abc")), B(RegEx("ace")), C(RegEx("test")), D(RegEx("abcd"));
    MyEnum3(RegEx: value);
}

enum MyEnum4 {
    A(2), B(5), C(8), D(2);
    MyEnum4(i32: value);
}
```

An enum can extend another enum. It inherits the parent's values,
and its own values continue the parent's ordinals.
```
// E.ordinal() == 4
enum MyEnum5 extends MyEnum4 {
    E(2), F(5), G(8), H(2);
}

enum MyEnum6 extends MyEnum4 {
    E("asd"), F("asd"), G("asd"), H("ASd");

    MyEnum6(text: value)
    {
        super(2);
    }
}
```

### Enum.from
`from(object)` returns the first value (in declaration order) that matches, and throws `NoMatchError` if none does:
1. If the enum has constructor parameters: the first value whose first parameter equals the object.
   A `RegEx` parameter matches a `text` object if the whole text matches the pattern.
2. Otherwise, or if nothing matched in 1: the value whose ordinal equals the object.
3. Otherwise it throws `NoMatchError` (see errors.md).

```
class UseEnum {
    function test() {
        // a reference to the enum value
        MyEnum.A;
        MyEnum2.A;

        // read from the enum value
        MyEnum.A.ordinal();  // the index of the value in the enum
        MyEnum2.A.value;     // the constructor parameter named value

        // look up a value; assert panics if nothing matches
        assert MyEnum.from(2);         // MyEnum.C, by ordinal
        assert MyEnum2.from(8);        // MyEnum2.C, by parameter
        assert MyEnum3.from("test");   // MyEnum3.C, by RegEx
        assert MyEnum4.from(2);        // MyEnum4.A, the first of A and D, which both match
        assert MyEnum2.from(3);        // MyEnum2.D, no parameter matches, so by ordinal

        // a fallback when nothing matches
        val e = MyEnum2.from(99) catch MyEnum2.A;
    }
}
```

### Enums as errors
An enum can extend `Error` (or a class extending it); its values are then errors.
See errors.md.

### Handlers in classes
Field and `const` initializers handle their own errors with `catch` or `assert`. See errors.md.
