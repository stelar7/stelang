# Default classes

These classes are imported into every module (see modules.md), along with the test function `assertThrows` (see Testing).

## Notation
```
Type.name(params): R      called on the type:      List.of(1, 2)
.name(params): R          called on an instance:   list.size()
.NAME: T                  a constant on the type:  Int32.MAX
```
- `throws E` after a signature means it returns a `Result<R, E>` (see errors.md).
- `T...` is a variable number of arguments (see functions.md).
- In the integer and float sections, `I` and `F` are the type itself (`Int32.MAX` is an `Int32`).
- `Self` is the type of the object a function is called on.
- Every built-in error class has a constructor taking a message: `ParseError("bad input")`.
- `predicate` is a `Function<T, Bool>`, `mapper` a `Function<T, U>`, `comparator` a `Function<T, T, Int32>`,
  `action` a `Function<T, Void>` and `supplier` a `Function<T>`.
- Built-in functions are `pure` (see functions.md) unless they do input or output, use time, randomness or threads,
  or change the object they are called on (such as `List.add`). Functions that take a `Function` (`map`, `filter`, `reduce`, ...)
  are pure when the function given is pure. Iterating a collection in a `for` loop is allowed in a pure function.
- Static functions of a generic type take the type's arguments after the function name: `List.empty<Int64>()`, `Map.empty<Text, Int32>()`.

## Errors
```
Error                          the base of all errors
IOError extends Error
NotFoundError extends IOError
EndOfFileError extends IOError
ParseError extends Error
HttpError extends Error
ArgumentError extends Error
NoMatchError extends Error     no enum value matches (see classes.md)
NoValueError extends Error     an empty Option was unwrapped with try (see errors.md)
Never                          no errors (see errors.md)
```
```
Error(Text: message)
.message(): Text
.cause(): Option<Error>
.wrap(Error: cause): Self         // the same type as the error it is called on
.suppressed(): Error[]            // errors from closing `use` values while this one was leaving (see errors.md)
```

## Result<T, E>
```
Result.ok(T: value): Result<T, E>
Result.ok(): Result<Void, E>
Result.err(E: error): Result<T, E>
.isOk(): Bool
.isErr(): Bool
.value(): T                       // panics if it holds an error
.error(): Option<E>
.valueOr(T: fallback): T
.map(Function<T, U>: mapper): Result<U, E>
```

## Option<T>
```
Option.of(T: value): Option<T>
Option.empty(): Option<T>
.isPresent(): Bool
.isEmpty(): Bool
.value(): T                       // panics if it is empty
.valueOr(T: fallback): T
.contains(T: value): Bool         // holds a value equal to value
.map(Function<T, U>: mapper): Option<U>
```

## Char
```
Char.of(UInt32: code): Option<Char>  // empty if code is not a valid code point
.isDigit(): Bool
.isLetter(): Bool
.isWhitespace(): Bool
.isUpperCase(): Bool
.isLowerCase(): Bool
.toUpperCase(): Char
.toLowerCase(): Char
.digitValue(): Option<Int32>        // '7' gives 7
```

## Bool
```
.toggle(): Bool                   // !this
```

## Text
```
.at(Int32: index): Option<Char>                 // the character at index; negative counts from the end
.chars(): Char[]
.indices(): Int32[]                             // 0..<size()
s[Int32: index]: Char                           // panics outside -size .. size - 1
Text.of(Char...: chars): Text                 // text.of('a', 'b') is "ab"
.contains(Text: part): Bool
.startsWith(RegEx: pattern): Bool
.endsWith(RegEx: pattern): Bool
.equalsIgnoreCase(Text: other): Bool
.indexOf(Text: part): Option<Int32>             // empty if not found
.replace(Text: part, Text: with): Text        // every occurrence
.reverse(): Text
.repeat(Int32: times): Text
.substring(Int32: start): Text
.substring(Int32: start, Int32: end): Text        // end is exclusive; indexes are clamped to the text
.size(): Int32                                  // in characters (Unicode code points)
.stretch(Int32: length): Text                   // repeats or cuts the text to exactly length characters
.split(RegEx: separator): Text[]
.split(Text: separator): Text[]               // split at an exact text: "a|b".split("|")
.words(): Text[]                              // split at runs of whitespace, without empty parts
.paragraphs(): Text[]                         // split at blank lines
.ints(): List<Int64>                            // every whole number in the text, with its sign: "x=-3, y=4" gives [-3, 4];
                                              // panics if one does not fit in an Int64
.lines(): Text[]                              // split at line breaks ("\n" or "\r\n")
.join(Text[]: parts): Text                    // ", ".join(["a", "b"]) is "a, b"
.trim(): Text
.toUpperCase(): Text
.toLowerCase(): Text
.toTitleCase(): Text
.toBytes(): UInt8[]                              // UTF-8
Text.fromBytes(UInt8[]: bytes): Text throws ParseError
.padLeft(Int32: length, Text: fill): Text      // "7".padLeft(3, "0") is "007"
.padRight(Int32: length, Text: fill): Text
.parseInt(): Int64 throws ParseError
.parseFloat(): Float64 throws ParseError
```

## Integers (Int8, Int16, Int32, Int64, UInt8, UInt16, UInt32, UInt64)
```
I.MAX: I
I.MIN: I
I(x): I                        // conversion, wraps (see type.md)
I.checked(x): Option<I>        // conversion, empty if it does not fit
.bitCount(): Int32               // number of 1 bits
.leadingZeroBits(): Int32
.trailingZeroBits(): Int32
.highestOneBit(): I
.rotateLeft(Int32: bits): I
.rotateRight(Int32: bits): I
.sign(): Int32                   // -1, 0 or 1
.toHex(): Text
.toOctal(): Text
.toBinary(): Text
```

## Floats (Float32, Float64)
```
F.INFINITY: F
F.NAN: F
F.MAX: F
F.MIN: F                       // the most negative finite value
F(x): F                        // conversion
.isInfinite(): Bool
.isNaN(): Bool
.toHex(): Text
.format(Int32: decimals): Text   // rounded to that many decimals: 3.14159.format(2) is "3.14"
.formatScientific(Int32: decimals): Text    // 1234.5.formatScientific(2) is "1.23e3"
F.zeros(Int32: count): F[]       // an array of count zeros
```
Converting a float to text with `ToText` (in interpolation or `+`) gives the shortest text that reads back as the same value:
`0.1` gives `"0.1"`, and `1.0` gives `"1.0"`.

## Class instances
```
.typeName(): Text              // the name of the instance's class
```

## Enum
```
Enum.from(object): Enum throws NoMatchError   // see classes.md
Enum.values(): Enum[]
.name(): Text
.ordinal(): Int32
```
For an enum with data, `.name()` is the value's name (`"Circle"`) and `.ordinal()` its position; there is no `values()` or `from`.

## System
```
System.output(Text: line)                 // writes a line to standard output
System.error(Text: line)                  // writes a line to standard error
System.input(): Option<Text>              // the next line of standard input; empty at the end
System.millis(): Int64                      // milliseconds since the epoch
System.exit(Int32: code)                    // ends the program
System.args(): Text[]                     // the program's arguments
System.env(Text: name): Option<Text>      // an environment variable
System.envAll(): Map<Text, Text>          // every environment variable
```

## Process
```
Process.run(Text: command, Text...: args): ProcessResult throws IOError    // runs it and waits for it to end
Process.runAsync(Text: command, Text...: args): Task<Result<ProcessResult, IOError>>

// ProcessResult
.code(): Int32                              // the exit code
.output(): Text                           // what it wrote to standard output
.errorOutput(): Text                      // what it wrote to standard error
```

## Math
`F` is `Float32` or `Float64`; integers of up to 32 bits are converted to `Float64` (see type.md). Convert wider ones explicitly: `Float64(x)`.
```
Math.PI: Float64
Math.TAU: Float64
Math.E: Float64

Math.sin(F: a): F
Math.cos(F: a): F
Math.tan(F: a): F
Math.asin(F: a): F
Math.acos(F: a): F
Math.atan(F: a): F
Math.atan2(F: y, F: x): F
Math.hypot(F: a, F: b): F

Math.abs(N: a): N              // N extends Numeric (see traits.md)
Math.ceil(F: a): F
Math.floor(F: a): F
Math.round(F: a): F
Math.max(N: first, N...: rest): N
Math.min(N: first, N...: rest): N
Math.sign(N: a): Int32

Math.log(F: a): F
Math.exp(F: a): F
Math.pow(F: base, F: exponent): F
Math.sqrt(F: a): F
Math.cbrt(F: a): F
```

## Random
```
Random.int64(): Int64                         // any Int64
Random.int64(Int64: min, Int64: max): Int64       // between min and max, inclusive
Random.float64(): Float64                         // from 0.0 up to, not including, 1.0
Random.float64(Float64: min, Float64: max): Float64       // from min up to, not including, max
Random.bool(): Bool
Random.text(Int32: length): Text            // letters and digits

Random.int64s(Int64: min, Int64: max): Stream<Int64>    // an endless stream
Random.float64s(): Stream<Float64>
Random.bools(): Stream<Bool>
```

## Read-only views
`ReadList<out T>`, `ReadSet<out T>` and `ReadMap<K, out V>` are read-only views. A `List<T>` is a `ReadList<T>`,
a `Set<T>` a `ReadSet<T>` and a `Map<K, V>` a `ReadMap<K, V>`; the views are also `Iterable`.
```
function total(ReadList<Float64>: values): Float64 { }      // promises not to change the list
total(List.of(1.5, 2.5));                            // a List<Float64> is a ReadList<Float64>
```
- A view has every function of its collection that does not change it: `get`, `[]` reads and slices, `first`, `size`,
  `contains`, `filter`, `map`, `asList` and so on. Functions that change it (`add`, `put`, `remove`, `[]=`, ...) are missing.
- Views are covariant (`out`), so a `ReadList<Circle>` can be passed as a `ReadList<Shape>`.
  Functions that only read a `T` and never store it are allowed despite `out`: `contains`, `indexOf`, `hasValue`, `getOr`,
  `containsAll`, and the set operations (`union`, `intersection`, `difference`, `isSubsetOf`).
- A view does not copy: whoever holds the `List` itself can still change it, and the view sees the change.
  For a copy that cannot change, use `.asList()` and keep it private, or a data class.
- A view is `Sendable` only if nothing can change the collection behind it; the compiler cannot know this, so views are not `Sendable`.
  Send a copy instead.

## List<T>
```
List.of(T...: values): List<T>
List.empty(): List<T>

list[Int32: index]: T                       // read; panics outside -size .. size - 1, like arrays
list[Int32: index] = T: value               // write
list[a..b], list[a..<b], list[..b], list[..<b], list[a..]: List<T>   // a slice: a new List (see type.md)
.indices(): Int32[]                         // 0..<size()

.add(T...: values)
.addAll(List<T>: other)
.remove(Int32: index): Option<T>            // the removed value
.retain(List<T>: keep)                    // removes every value not in keep

.get(Int32: index): Option<T>
.first(): Option<T>
.last(): Option<T>
.indexOf(T: value): Option<Int32>
.contains(T...: values): Bool             // true if it contains all of them
.containsAll(List<T>: other): Bool
.size(): Int32
.isEmpty(): Bool

.filter(predicate): List<T>
.map(Function<T, U>: mapper): List<U>
.forEach(action)
.reduce(U: start, Function<U, T, U>: combine): U
.distinct(): List<T>
.sort(comparator): List<T>                // a sorted copy; the list itself is unchanged
.sort(): List<T>                          // T must be Comparable
.sublist(Int32: start, Int32: end): List<T>   // end is exclusive

.asStream(): Stream<T>
.asArray(): T[]
```
`contains`, `indexOf` and `distinct` need `T` to be `Equatable`.

## Stream<T>
A stream is a sequence of values computed as they are read. It can be read once.
```
Stream.of(T...: values): Stream<T>
Stream.generate(supplier): Stream<T>      // endless

.filter(predicate): Stream<T>
.map(Function<T, U>: mapper): Stream<U>
.peek(action): Stream<T>                  // runs action on each value as it passes
.distinct(): Stream<T>
.sorted(comparator): Stream<T>
.sorted(): Stream<T>                      // T must be Comparable
.take(Int32: count): Stream<T>
.skip(Int32: count): Stream<T>

.forEach(action)
.reduce(U: start, Function<U, T, U>: combine): U
.count(): Int64
.first(): Option<T>
.min(comparator): Option<T>
.max(comparator): Option<T>
.min(): Option<T>                         // T must be Comparable
.max(): Option<T>
.all(predicate): Bool
.any(predicate): Bool
.none(predicate): Bool
.isEmpty(): Bool
.asList(): List<T>
```

## Set<T>
`T` must be `Hashable` and `Equatable` (see traits.md). A set holds each value at most once, in no particular order.
```
Set.of(T...: values): Set<T>
Set.empty(): Set<T>

.add(T: value): Bool                      // true if it was not there yet
.addAll(Iterable<T>: values)
.remove(T: value): Bool                   // true if it was there
.contains(T: value): Bool
.size(): Int32
.isEmpty(): Bool

.union(Set<T>: other): Set<T>
.intersection(Set<T>: other): Set<T>
.difference(Set<T>: other): Set<T>        // the values not in other
.isSubsetOf(Set<T>: other): Bool

.filter(predicate): Set<T>
.map(Function<T, U>: mapper): Set<U>      // U must be Hashable and Equatable
.forEach(action)
.asList(): List<T>
.asStream(): Stream<T>
```
`Set` is `Iterable`, `Equatable` (same values) and `ToText` (`{1, 2, 3}`). It is invariant, like `List`.

## Map<K, V>
`K` must be `Hashable` and `Equatable` (see traits.md).
```
Map.of((K, V)...: entries): Map<K, V>     // Map.of(("a", 1), ("b", 2))
Map.empty(): Map<K, V>

.get(K: key): Option<V>
.getOr(K: key, V: fallback): V
.put(K: key, V: value): Option<V>         // the value it replaced
.putAll(Map<K, V>: other)
.putIfAbsent(K: key, V: value): Bool      // true if it was added
.putIfPresent(K: key, V: value): Bool     // true if it was replaced
.update(K: key, V: initial, Function<V, V>: change): V   // change(the value, or initial if missing); stores and returns it
.getOrPut(K: key, Function<V>: create): V // the value, adding create() first if missing
.remove(K: key): Option<V>

.hasKey(K: key): Bool
.hasValue(V: value): Bool
.isEmpty(): Bool
.size(): Int32
.keys(): Set<K>
.values(): List<V>
.entries(): List<(K, V)>
```

## Json
A `Json` value is an object, array, text, number, boolean or `null` value of a JSON document.
JSON's `null` exists only inside `Json`; reading it with `as...` gives an empty `Option`.
```
Json.parse(Text: source): Json throws ParseError
Json.read(Path: file): Json throws IOError, ParseError
Json.empty(): Json                        // an empty object, {}

.get(Text: key): Option<Json>             // a member of an object
.at(Int32: index): Option<Json>             // an element of an array
.set(Text: key, Json: value)
.isNull(): Bool

.asText(): Option<Text>
.asInt(): Option<Int64>
.asFloat(): Option<Float64>
.asBool(): Option<Bool>
.asArray(): Option<Json[]>
.asMap(): Option<Map<Text, Json>>

.toText(): Text
.write(Path: file) throws IOError

// deriving (see traits.md)
Json.from(T: value): Json                 // T must implement ToJson
.as<T>(): T throws ParseError             // T must implement FromJson
```
```
trait ToJson {
    function toJson(): Json;
}
trait FromJson {
    static function fromJson(Json: json): Self throws ParseError;
}
```
Numbers, `Bool`, `Char` (as a one-character string), `Text`, arrays, `List`, `Set` (as an array), `Map<Text, V>` (as an object)
and `Option` (empty as `null`) implement both, when their elements do.
Both can be derived from a class's fields (see traits.md):
```
global data class User(Text: name, Int32: age, @json("e-mail") Option<Text>: email);
impl ToJson for User;
impl FromJson for User;

val u = try Json.parse("{{\"name\": \"Ada\", \"age\": 36}}").as<User>();   // email is empty
Json.from(u).toText();     // {"name": "Ada", "age": 36, "e-mail": null}
```
- Each field is an object member with the field's name, or the name in `@json("...")`.
- Reading: unknown members are ignored. A missing or `null` member gives an empty `Option` field, or the parameter's default;
  otherwise it is a `ParseError` naming the member.
- Enums are written as their value's name. A value with data is an object with a `"type"` member for its name, and a member per field.
- A derived `FromJson` needs a constructor that takes every field (a data class has one).

## Io
```
// Path
Io.parse(Text: path): Path

.read(): Text throws IOError                  // the whole file as text
.readBytes(): UInt8[] throws IOError
.lines(): Stream<Result<Text, IOError>> throws IOError
.open(): Reader throws IOError
.openWriter(): Writer throws IOError          // replaces the file
.write(Text: content) throws IOError          // replaces the file
.write(UInt8[]: bytes) throws IOError            // raw bytes: 255 is written as the byte 11111111
.delete() throws IOError
.rename(Text: to) throws IOError              // moves the file to the given path
.exists(): Bool

.parent(): Option<Path>
.resolve(Text: child): Path
.filename(): Text
.extension(): Option<Text>                    // "txt" for "notes.txt"

.isDirectory(): Bool
.list(): List<Path> throws IOError            // the entries of a directory
.walk(): Stream<Path> throws IOError          // every file and directory below this one
.createDirectory() throws IOError             // and any missing parents
```

### Reader
```
.readBool(): Bool throws IOError
.readBytes(Int32: count): UInt8[] throws IOError
.readI32(): Int32 throws IOError
.readI64(): Int64 throws IOError
.readText(Int32: bytes): Text throws IOError    // reads that many bytes as UTF-8
.readText(): Text throws IOError              // the rest of the file
.readLine(): Text throws IOError              // without its line break; EndOfFileError at the end
.close() throws IOError                       // Reader is Closeable<IOError>
```

### Writer
```
.write(Text: content) throws IOError          // as UTF-8
.write(UInt8[]: bytes) throws IOError
.flush() throws IOError
.close() throws IOError                       // Writer is Closeable<IOError>; flushes first
```

## Http
```
// Url
Http.create(Text: url): Url throws ParseError

.get(): Response throws HttpError
.head(): Response throws HttpError
.delete(): Response throws HttpError
.options(): Response throws HttpError
.trace(): Response throws HttpError
.post(Text: contentType, Text: body): Response throws HttpError
.put(Text: contentType, Text: body): Response throws HttpError
.patch(Text: contentType, Text: body): Response throws HttpError
.websocket(): WebSocket throws HttpError

// Response
.code(): Int32
.bytes(): UInt8[]
.text(): Text
.headers(): Map<Text, Text>

// WebSocket
.isOpen(): Bool
.send(Text: message) throws HttpError
.onMessage(Function<Text, Void>: handler)
.close() throws HttpError
```

## Vectors
`N` extends `Numeric` (see traits.md).
```
Vector2<N>(N: x, N: y)
Vector3<N>(N: x, N: y, N: z)
Vector4<N>(N: x, N: y, N: z, N: w)

.x(): N
.y(): N
.z(): N           // Vector3 and Vector4
.w(): N           // Vector4
.length(): Float64
```
Vectors support `+`, `-`, and `*` and `/` by a number.

## Time
```
// TimeField, an enum
NANO, MICRO, MILLI, SECOND, MINUTE, HOUR, DAY, WEEK, MONTH, YEAR

// Instant: a point in time
Instant.EPOCH: Instant
Instant.now(): Instant
Instant.ofEpochMillis(Int64: millis): Instant
.epochMillis(): Int64
.epochSeconds(): Int64
.plus(Duration: d): Instant
.minus(Duration: d): Instant
.until(Instant: other): Duration

// DateTime: a date and time in the local time zone
DateTime.now(): DateTime
DateTime.of(Instant: instant): DateTime
.get(TimeField: field): Int32
.with(TimeField: field, Int32: value): DateTime throws ArgumentError
.plus(TimeField: field, Int64: amount): DateTime
.minus(TimeField: field, Int64: amount): DateTime
.toInstant(): Instant

// Duration
Duration.ZERO: Duration
Duration.of(TimeField: field, Int64: amount): Duration
.as(TimeField: field): Int64                    // whole units
.plus(Duration: d): Duration
.minus(Duration: d): Duration
.multiplied(Float64: factor): Duration
.divided(Float64: divisor): Duration
.negated(): Duration
```
`Instant`, `DateTime` and `Duration` are `Comparable`.

## RegEx
```
RegEx.create(Text: pattern): RegEx throws ParseError
RegEx(Text: pattern): RegEx        // the pattern must be a constant: checked at compile time

.matches(Text: input): Bool        // the whole input matches
.find(Text: input): Option<Match>  // the first match anywhere in the input
.findAll(Text: input): List<Match> // every match, in order, without overlaps
.pattern(): Text

// Match
.text(): Text
.groups(): Text[]                  // the capture groups, from group 1; "" for a group that did not match
```

## Crypto
```
// nested classes of Crypto (see classes.md)
Crypto.A1Z26.encode(Text: input): Text                    // "abc" -> "1-2-3"
Crypto.A1Z26.decode(Text: input): Text throws ParseError
Crypto.Base64.encode(UInt8[]: input): Text
Crypto.Base64.decode(Text: input): UInt8[] throws ParseError
Crypto.Caesar.encode(Text: input, Int32: shift): Text
Crypto.Caesar.decode(Text: input, Int32: shift): Text
Crypto.Vigenere.encode(Text: input, Text: key): Text
Crypto.Vigenere.decode(Text: input, Text: key): Text
```

## Testing
Only available in `test` blocks (see testing.md).
```
assertThrows<E>(Function<Result<T, Error>>: attempt): E
    // E extends Error; T is any type, inferred. Fails the test unless attempt gives an error of type E
```

## Concurrency
See concurrency.md.
```
// Task<T>
Task.all(List<Task<T>>: tasks): Task<List<T>>     // waits for all
Task.any(List<Task<T>>: tasks): Task<T>           // the first to finish; the rest are cancelled
Task.sleep(Duration: d): Task<Void>
Task.spawn(Function<T>: work): Task<T>            // runs work on a thread pool; captures must be Sendable
.cancel()
.isDone(): Bool
.isCancelled(): Bool
.detach()                                         // lets the task run without being awaited

// Thread<T>
Thread.start(Function<T>: work): Thread<T>
.join(): T

// Channel<T>
Channel<T>()                                      // unbuffered
Channel<T>(Int32: capacity)
.send(T: value)                                   // panics if the channel is closed
.receive(): Option<T>                             // empty once closed and drained
.close()

// Mutex<T>
Mutex<T>(T: value)
.lock(Function<T, R>: critical): R

// Atomic<T>, for integers and Bool
Atomic<T>(T: value)
.get(): T
.set(T: value)
.add(T: amount): T                                // returns the new value
.compareAndSet(T: expected, T: value): Bool
```
Every `Io` and `Http` function that waits for input or output has an `Async` version that returns a `Task`:
`readAsync()`, `readBytesAsync()`, `writeAsync(...)`, `getAsync()`, `postAsync(...)` and so on.
