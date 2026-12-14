# Classes

A class marked `global` can be imported by other modules (see modules.md).

Class bodies contain only declarations (fields, properties, consts, constructors, functions, operators,
and nested classes, enums, traits and type aliases).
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
A constructor can be used wherever its class is visible, unless it is marked `protected`: then only subclasses can call it.
Constructors take no other visibility modifier.
A constructor can fail with `throws`; calling it then gives a `Result` (see errors.md).
```
class Point {
    Int32: x;
    Int32: y;

    Point(Int32: x, Int32: y) {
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
    global Text: owner { get; set; }                  // anyone can read and change it
    global Int64: balance { get; private set; }         // anyone can read it; only Account can change it
    global Text: id { get; } = Random.text(8);        // read-only, with an initial value

    Account(Text: owner) {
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

### Read-only fields
Fields can always be changed by their class (except in enums, whose fields are read-only). For a value that is set once and never changes, use a property with only `get;`.
Without `global`, it is private, like a field:
```
class Session {
    Text: token { get; }                      // private and read-only: a read-only field
    global Int64: created { get; } = System.millis();

    Session(Text: token) {
        this.token = token;                   // ok: in the constructor
    }

    function refresh() {
        token = "new";                        // compile error: token has no set
    }
}
```

### Accessors with bodies
`get` and `set` can have bodies. In a `set`, `value` is the new value;
in either, `field` is the value stored by the property.
```
global class Temperature {
    global Float64: celsius {
        get;
        set {
            assert(value >= -273.15, "below absolute zero");
            field = value;
        }
    } = 0.0;

    global Float64: fahrenheit {                  // computed: stores nothing, so it has no `field`
        get { return celsius * 9 / 5 + 32; }
        set { celsius = (value - 32) * 5 / 9; }
    }
}
```
- A property that uses `field`, or has an accessor without a body, stores a value; one that does neither is computed.
- Accessors cannot fail: a property's type cannot be a `Result`, and accessors cannot `throw`.
  Use a function for something that can fail.
- An accessor's visibility can be `global`, `protected` or `private`, and cannot be wider than the property's.
- Properties can be `static`: `global static Int32: instances { get; private set; }`.
- A trait can require a property: `Int32: size { get; }` (see traits.md).

## Inheritance
A class can extend one other class. Classes are closed by default:
only a class marked `open` or `abstract` can be extended.
```
global open class Shape {
    global Text: name { get; }

    Shape(Text: name) {
        this.name = name;
    }

    global open function area(): Float64 {
        return 0.0;
    }

    global function describe(): Text {
        return "{name} with area {area()}";
    }
}

global class Circle extends Shape {
    Float64: radius;

    Circle(Float64: radius) {
        super("circle");
        this.radius = radius;
    }

    global override function area(): Float64 {
        return Math.PI * radius * radius;
    }
}

Shape: s = Circle(1.0);
s.area();        // 3.14..., the Circle version
s.describe();    // "circle with area 3.14..."
```

### Overriding
- Only `open` functions and properties can be overridden, and the overriding one must be marked `override`.
  An `override` is itself open; mark it `final override` to stop further overriding.
- The override must have the same parameters. Its return type can be a subtype of the original's,
  and if the original `throws`, the override can only throw errors the original's error type accepts.
- The override cannot be less visible than the original. `static` functions cannot be overridden.
- `super.name(...)` calls the parent's version.

### Constructors
A constructor first calls a parent constructor with `super(...)`, before anything else.
If it does not, the parent's constructor without parameters is called; if there is none, it is a compile error.
A parent constructor that can fail is called as `try super(...)`.

### Visibility
A subclass can use its parent's `global` members.
Members marked `protected` can be used by the class and its subclasses, but not by other classes.
Private members are only visible in the class that declares them.
`protected` can be used on functions, properties, fields, constructors and nested classes.

### Abstract classes
An `abstract` class cannot be created directly, only extended.
It can declare `abstract` functions and properties, which have no body and must be overridden in every class that is not abstract.
```
global abstract class Animal {
    global abstract function sound(): Text;

    global function speak(): Text {
        return "it says {sound()}";
    }
}

global class Dog extends Animal {
    global override function sound(): Text { return "woof"; }
}

Animal();       // compile error: Animal is abstract
Dog().speak();  // "it says woof"
```

### Inheritance and other features
- A subclass has every trait its parent implements (see traits.md), and can be used wherever the parent is expected.
- `switch` type cases and typed handlers match subclasses (see control.md and errors.md).
- Built-in classes are closed, except `Error` and the built-in errors (see builtin.md), which are open so that errors can extend them.

## Data classes
A `data class` declares its fields as parameters, and gets the rest written for it:
```
global data class Point(Int32: x, Int32: y);

global data class User(Text: name, Option<Text>: email) {
    global function display(): Text {
        return email.map(e -> "{name} <{e}>") ?: name;
    }
}

val p = Point(1, 2);
p.x;                        // 1
p == Point(1, 2);           // true
"{p}";                      // "Point(x: 1, y: 2)"
val (x, y) = p;             // destructuring, in field order
```
A data class gets:
- a constructor taking the fields in order
- each field as a read-only `global` property
- `Equatable`, `Hashable` and `ToText` from its fields (see [deriving](traits.md#deriving)),
  each only if every field implements it
- destructuring into a tuple of its fields, as in `val (x, y) = p`, and the pattern `Point(val x, val y)` in a `case` or `is`
- `.with(...)`: a copy with some fields changed, given only as named arguments (see functions.md): `p.with(x: 3)`.
  `with` is therefore reserved: a data class cannot have a field or member named `with`.

Rules:
- Its fields cannot be changed. To change one, create a changed copy: `p.with(x: p.x + 1)`.
- The parameters can have defaults: `data class Options(Bool: verbose = false, Int32: depth = 3);`
- The body may add functions, properties without storage, consts, operators and `impl`s elsewhere, but no fields and no other constructor.
- A data class is closed: it cannot be `open` or `abstract`, and cannot extend another class.
  It can be generic: `data class <T> Pair(T: first, T: second);`
- `data` is a keyword only before `class`.

## Generics
Classes can have generic parameters, declared between `class` and the name.
When a generic type is used, the arguments come after the name.
```
global class <T> Box {
    global T: value { get; set; }

    Box(T: value) {
        this.value = value;
    }
}

Box<Int32>: b = Box(5);
```

### Bounds
A generic parameter can be limited to a class and its subclasses with `extends`.
Inside the class or function, the parameter can be used as that class.
```
class <T extends Shape> Canvas {
    function draw(T: shape) {
        System.output(shape.describe());    // ok: every T is a Shape
    }
}

Canvas<Circle>: c = Canvas();   // ok if Circle extends Shape
Canvas<Text>: t = Canvas();     // compile error: text does not extend Shape
```
A bound can also be a trait, and several bounds are joined with `&`: `<T extends Shape & ToText>` (see traits.md).
A parameter without a bound accepts any type.

### Type arguments
Type arguments are usually inferred. They can be given explicitly after the name:
`Canvas<Circle>()`, `parse<Int32>(s)`. A static function of a generic class takes the class's type arguments
after the function's name: `List.empty<Int64>()`.
The first type arguments can be given and the rest inferred: `assertThrows<ParseError>(...)`.
A `<` after a name is read as type arguments only when that name is a generic class or function;
otherwise it is the less-than operator.

Generic types are kept at runtime, so a type parameter can be used wherever a type is tested:
in `switch` cases, and in error handlers (see errors.md).

### Variance
By default, a generic type is **invariant**: `Box<Circle>` is not a `Box<Shape>`, even though a `Circle` is a `Shape`.
Otherwise a `Box<Shape>` could be used to put a `Square` into a `Box<Circle>`.

A type parameter can be marked `out` or `in` where it is declared:
- `out T`: the class only gives out `T` values (return types, read-only properties).
  Then `C<Circle>` is a `C<Shape>`.
- `in T`: the class only takes in `T` values (parameters, write-only properties).
  Then `C<Shape>` is a `C<Circle>`.
```
global class <out T> Snapshot {
    T: item;
    Snapshot(T: item) { this.item = item; }
    global function get(): T { return item; }      // T only comes out: ok
}

Snapshot<Shape>: s = Snapshot<Circle>(Circle(1.0));   // ok

global class <out T> Broken {
    global function set(T: item) { }               // compile error: T goes in
}
```
The compiler checks that `out` parameters are only used in output positions and `in` parameters only in input positions.
A private field of type `T` does not count, since nothing outside the class can write to it, and neither do constructors.
Built-in types also allow a few functions that only read a `T` they are given, never storing it, such as `Option.valueOr(T)`, `Option.contains(T)`
and the read-only views' `contains` (see builtin.md).

Variance of the built-in types:

| Type | Variance |
|------|----------|
| `Option<out T>`, `Stream<out T>`, `Iterator<out T>`, `Iterable<out T>` | out |
| `Result<out T, out E>` | out in both |
| `Function<in A..., out R>` | in for parameters, out for the result |
| `Equatable<in T>`, `Comparable<in T>` | in |
| `List<T>`, `Map<K, V>`, arrays | invariant |

So a `List<Circle>` is not a `List<Shape>`, but `list.asStream()` gives a `Stream<Circle>`, which is a `Stream<Shape>`.

## Enums

Enums are classes with a fixed set of instances (their values).
Enum values are constants: their fields cannot be changed.

The parameters of an enum constructor are stored as read-only `global` properties with the same name,
so `MyEnum2.A.value` can be read from anywhere the enum is visible.
An enum without its own constructor uses its parent enum's constructor.

```
enum MyEnum {
    A, B, C, D;
}

enum MyEnum2 {
    A(2), B(5), C(8), D(10);
    MyEnum2(Int32: value);
}

enum MyEnum3 {
    A(RegEx("abc")), B(RegEx("ace")), C(RegEx("test")), D(RegEx("abcd"));
    MyEnum3(RegEx: value);
}

enum MyEnum4 {
    A(2), B(5), C(8), D(2);
    MyEnum4(Int32: value);
}
```

An enum can extend another enum. It inherits the parent's values,
and its own values continue the parent's ordinals. Enums can always be extended by enums; they need no `open`.
Other classes cannot extend an enum.
```
// E.ordinal() == 4
enum MyEnum5 extends MyEnum4 {
    E(2), F(5), G(8), H(2);
}

enum MyEnum6 extends MyEnum4 {
    E("asd"), F("asd"), G("asd"), H("ASd");

    MyEnum6(Text: label)        // a new name: `value` is already a property, from MyEnum4
    {
        super(2);
    }
}
```

### Enums with data
A value can declare its own fields, in parentheses with types. Each use of such a value creates a new instance
that carries its own data; the enum is then a choice between a fixed set of shapes, each with its own data.
```
global enum Shape {
    Circle(Float64: radius),
    Rect(Float64: width, Float64: height),
    Empty;

    global function area(): Float64 {
        return switch (this) {
            case Shape.Circle(val r): { yield Math.PI * r * r; }
            case Shape.Rect(val w, val h): { yield w * h; }
            case Shape.Empty: { yield 0.0; }
        };
    }
}

val shapes = [Shape.Circle(1.0), Shape.Rect(2.0, 3.0), Shape.Empty];
val c = Shape.Circle(2.0);
c.radius;        // 2.0: a value's fields are read-only global properties
```
- A value with fields is created by calling it: `Shape.Circle(1.0)`. A value without fields, like `Shape.Empty`, is a single constant.
- An enum's values either all take arguments for a shared enum constructor (as in `MyEnum2` above), or each declare their own fields, as here.
  The two styles cannot be mixed in one enum.
- Values with fields are `Equatable` when all their fields are: same value and equal fields.
- An enum with data cannot be extended, and has no `from` or `values()`.
- A `switch` over an enum, with data or not, must cover every value, or have a `default` (see control.md).
  Its cases can take the data apart with patterns.

### Enum.from
`from(object)` returns the first value (in declaration order) that matches, and throws `NoMatchError` if none does:
1. If the enum has constructor parameters: the first value whose first parameter equals the object.
   A `RegEx` parameter matches a `Text` object if the whole text matches the pattern.
2. Otherwise, or if nothing matched in 1: the value whose ordinal equals the object.
3. Otherwise it throws `NoMatchError` (see errors.md).

```
class UseEnum {
    function demo() {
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

## Nested classes
A class, enum, trait or type alias can be declared inside a class. It is used through the outer class's name.
```
global class Crypto {
    global class Base64 {
        global static function encode(UInt8[]: input): Text { ... }
    }

    class Table { ... }          // private: only usable inside Crypto
}

Crypto.Base64.encode(bytes);
```
- A nested class is private to the outer class unless it is `global`, and `protected` makes it visible to subclasses too.
- A nested class has no outer instance: it is like any other class, only named and scoped inside the outer one.
- The outer class and its nested classes can use each other's private members.

### Enums as errors
An enum can extend `Error` (or a class extending it); its values are then errors.
See errors.md.

### Handlers in classes
Field and `static` property initializers handle their own errors with `catch` or `assert`. See errors.md.
