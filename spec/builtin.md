# Default classes

These classes are imported into every module (see modules.md), along with the test function `assertThrows` (see Testing).

## Notation
```
Type.name(params): R      called on the type:      List.of(1, 2)
.name(params): R          called on an instance:   list.size()
.NAME: T                  a constant on the type:  i32.MAX
```
- `throws E` after a signature means it returns a `Result<R, E>` (see errors.md).
- `T...` is a variable number of arguments (see functions.md).
- In the integer and float sections, `I` and `F` are the type itself (`i32.MAX` is an `i32`).
- `Self` is the type of the object a function is called on.
- Every built-in error class has a constructor taking a message: `ParseError("bad input")`.
- `predicate` is a `Function<T, bool>`, `mapper` a `Function<T, U>`, `comparator` a `Function<T, T, i32>`,
  `action` a `Function<T, void>` and `supplier` a `Function<T>`.
- Built-in functions are `pure` (see functions.md) unless they do input or output, use time, randomness or threads,
  or change the object they are called on (such as `List.add`). Functions that take a `Function` (`map`, `filter`, `reduce`, ...)
  are pure when the function given is pure. Iterating a collection in a `for` loop is allowed in a pure function.
- Static functions of a generic type take the type's arguments after the function name: `List.empty<i64>()`, `Map.empty<text, i32>()`.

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
Error(text: message)
.message(): text
.cause(): Option<Error>
.wrap(Error: cause): Self         // the same type as the error it is called on
.suppressed(): Error[]            // errors from closing `use` values while this one was leaving (see errors.md)
```

## Result<T, E>
```
Result.ok(T: value): Result<T, E>
Result.ok(): Result<void, E>
Result.err(E: error): Result<T, E>
.isOk(): bool
.isErr(): bool
.value(): T                       // panics if it holds an error
.error(): Option<E>
.valueOr(T: fallback): T
.map(Function<T, U>: mapper): Result<U, E>
```

## Option<T>
```
Option.of(T: value): Option<T>
Option.empty(): Option<T>
.isPresent(): bool
.isEmpty(): bool
.value(): T                       // panics if it is empty
.valueOr(T: fallback): T
.contains(T: value): bool         // holds a value equal to value
.map(Function<T, U>: mapper): Option<U>
```

## char
```
char.of(u32: code): Option<char>  // empty if code is not a valid code point
.isDigit(): bool
.isLetter(): bool
.isWhitespace(): bool
.isUpperCase(): bool
.isLowerCase(): bool
.toUpperCase(): char
.toLowerCase(): char
.digitValue(): Option<i32>        // '7' gives 7
```

## bool
```
.toggle(): bool                   // !this
```

## text
```
.at(i32: index): Option<char>                 // the character at index; negative counts from the end
.chars(): char[]
.indices(): i32[]                             // 0..<size()
s[i32: index]: char                           // panics outside -size .. size - 1
text.of(char...: chars): text                 // text.of('a', 'b') is "ab"
.contains(text: part): bool
.startsWith(RegEx: pattern): bool
.endsWith(RegEx: pattern): bool
.equalsIgnoreCase(text: other): bool
.indexOf(text: part): Option<i32>             // empty if not found
.replace(text: part, text: with): text        // every occurrence
.reverse(): text
.repeat(i32: times): text
.substring(i32: start): text
.substring(i32: start, i32: end): text        // end is exclusive; indexes are clamped to the text
.size(): i32                                  // in characters (Unicode code points)
.stretch(i32: length): text                   // repeats or cuts the text to exactly length characters
.split(RegEx: separator): text[]
.split(text: separator): text[]               // split at an exact text: "a|b".split("|")
.words(): text[]                              // split at runs of whitespace, without empty parts
.paragraphs(): text[]                         // split at blank lines
.ints(): List<i64>                            // every whole number in the text, with its sign: "x=-3, y=4" gives [-3, 4];
                                              // panics if one does not fit in an i64
.lines(): text[]                              // split at line breaks ("\n" or "\r\n")
.join(text[]: parts): text                    // ", ".join(["a", "b"]) is "a, b"
.trim(): text
.toUpperCase(): text
.toLowerCase(): text
.toTitleCase(): text
.toBytes(): u8[]                              // UTF-8
text.fromBytes(u8[]: bytes): text throws ParseError
.padLeft(i32: length, text: fill): text      // "7".padLeft(3, "0") is "007"
.padRight(i32: length, text: fill): text
.parseInt(): i64 throws ParseError
.parseFloat(): f64 throws ParseError
```

## Integers (i8, i16, i32, i64, u8, u16, u32, u64)
```
I.MAX: I
I.MIN: I
I(x): I                        // conversion, wraps (see type.md)
I.checked(x): Option<I>        // conversion, empty if it does not fit
.bitCount(): i32               // number of 1 bits
.leadingZeroBits(): i32
.trailingZeroBits(): i32
.highestOneBit(): I
.rotateLeft(i32: bits): I
.rotateRight(i32: bits): I
.sign(): i32                   // -1, 0 or 1
.toHex(): text
.toOctal(): text
.toBinary(): text
```

## Floats (f32, f64)
```
F.INFINITY: F
F.NAN: F
F.MAX: F
F.MIN: F                       // the most negative finite value
F(x): F                        // conversion
.isInfinite(): bool
.isNaN(): bool
.toHex(): text
.format(i32: decimals): text   // rounded to that many decimals: 3.14159.format(2) is "3.14"
.formatScientific(i32: decimals): text    // 1234.5.formatScientific(2) is "1.23e3"
F.zeros(i32: count): F[]       // an array of count zeros
```
Converting a float to text with `ToText` (in interpolation or `+`) gives the shortest text that reads back as the same value:
`0.1` gives `"0.1"`, and `1.0` gives `"1.0"`.

## Class instances
```
.typeName(): text              // the name of the instance's class
```

## Enum
```
Enum.from(object): Enum throws NoMatchError   // see classes.md
Enum.values(): Enum[]
.name(): text
.ordinal(): i32
```
For an enum with data, `.name()` is the value's name (`"Circle"`) and `.ordinal()` its position; there is no `values()` or `from`.

## System
```
System.output(text: line)                 // writes a line to standard output
System.error(text: line)                  // writes a line to standard error
System.input(): Option<text>              // the next line of standard input; empty at the end
System.millis(): i64                      // milliseconds since the epoch
System.exit(i32: code)                    // ends the program
System.args(): text[]                     // the program's arguments
System.env(text: name): Option<text>      // an environment variable
System.envAll(): Map<text, text>          // every environment variable
```

## Process
```
Process.run(text: command, text...: args): ProcessResult throws IOError    // runs it and waits for it to end
Process.runAsync(text: command, text...: args): Task<Result<ProcessResult, IOError>>

// ProcessResult
.code(): i32                              // the exit code
.output(): text                           // what it wrote to standard output
.errorOutput(): text                      // what it wrote to standard error
```

## Math
`F` is `f32` or `f64`; integers of up to 32 bits are converted to `f64` (see type.md). Convert wider ones explicitly: `f64(x)`.
```
Math.PI: f64
Math.TAU: f64
Math.E: f64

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
Math.sign(N: a): i32

Math.log(F: a): F
Math.exp(F: a): F
Math.pow(F: base, F: exponent): F
Math.sqrt(F: a): F
Math.cbrt(F: a): F
```

## Random
```
Random.i64(): i64                         // any i64
Random.i64(i64: min, i64: max): i64       // between min and max, inclusive
Random.f64(): f64                         // from 0.0 up to, not including, 1.0
Random.f64(f64: min, f64: max): f64       // from min up to, not including, max
Random.bool(): bool
Random.text(i32: length): text            // letters and digits

Random.i64s(i64: min, i64: max): Stream<i64>    // an endless stream
Random.f64s(): Stream<f64>
Random.bools(): Stream<bool>
```

## Read-only views
`ReadList<out T>`, `ReadSet<out T>` and `ReadMap<K, out V>` are read-only views. A `List<T>` is a `ReadList<T>`,
a `Set<T>` a `ReadSet<T>` and a `Map<K, V>` a `ReadMap<K, V>`; the views are also `Iterable`.
```
function total(ReadList<f64>: values): f64 { }      // promises not to change the list
total(List.of(1.5, 2.5));                            // a List<f64> is a ReadList<f64>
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

list[i32: index]: T                       // read; panics outside -size .. size - 1, like arrays
list[i32: index] = T: value               // write
list[a..b], list[a..<b], list[..b], list[..<b], list[a..]: List<T>   // a slice: a new List (see type.md)
.indices(): i32[]                         // 0..<size()

.add(T...: values)
.addAll(List<T>: other)
.remove(i32: index): Option<T>            // the removed value
.retain(List<T>: keep)                    // removes every value not in keep

.get(i32: index): Option<T>
.first(): Option<T>
.last(): Option<T>
.indexOf(T: value): Option<i32>
.contains(T...: values): bool             // true if it contains all of them
.containsAll(List<T>: other): bool
.size(): i32
.isEmpty(): bool

.filter(predicate): List<T>
.map(Function<T, U>: mapper): List<U>
.forEach(action)
.reduce(U: start, Function<U, T, U>: combine): U
.distinct(): List<T>
.sort(comparator): List<T>                // a sorted copy; the list itself is unchanged
.sort(): List<T>                          // T must be Comparable
.sublist(i32: start, i32: end): List<T>   // end is exclusive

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
.take(i32: count): Stream<T>
.skip(i32: count): Stream<T>

.forEach(action)
.reduce(U: start, Function<U, T, U>: combine): U
.count(): i64
.first(): Option<T>
.min(comparator): Option<T>
.max(comparator): Option<T>
.min(): Option<T>                         // T must be Comparable
.max(): Option<T>
.all(predicate): bool
.any(predicate): bool
.none(predicate): bool
.isEmpty(): bool
.asList(): List<T>
```

## Set<T>
`T` must be `Hashable` and `Equatable` (see traits.md). A set holds each value at most once, in no particular order.
```
Set.of(T...: values): Set<T>
Set.empty(): Set<T>

.add(T: value): bool                      // true if it was not there yet
.addAll(Iterable<T>: values)
.remove(T: value): bool                   // true if it was there
.contains(T: value): bool
.size(): i32
.isEmpty(): bool

.union(Set<T>: other): Set<T>
.intersection(Set<T>: other): Set<T>
.difference(Set<T>: other): Set<T>        // the values not in other
.isSubsetOf(Set<T>: other): bool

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
.putIfAbsent(K: key, V: value): bool      // true if it was added
.putIfPresent(K: key, V: value): bool     // true if it was replaced
.update(K: key, V: initial, Function<V, V>: change): V   // change(the value, or initial if missing); stores and returns it
.getOrPut(K: key, Function<V>: create): V // the value, adding create() first if missing
.remove(K: key): Option<V>

.hasKey(K: key): bool
.hasValue(V: value): bool
.isEmpty(): bool
.size(): i32
.keys(): Set<K>
.values(): List<V>
.entries(): List<(K, V)>
```

## Json
A `Json` value is an object, array, text, number, boolean or `null` value of a JSON document.
JSON's `null` exists only inside `Json`; reading it with `as...` gives an empty `Option`.
```
Json.parse(text: source): Json throws ParseError
Json.read(Path: file): Json throws IOError, ParseError
Json.empty(): Json                        // an empty object, {}

.get(text: key): Option<Json>             // a member of an object
.at(i32: index): Option<Json>             // an element of an array
.set(text: key, Json: value)
.isNull(): bool

.asText(): Option<text>
.asInt(): Option<i64>
.asFloat(): Option<f64>
.asBool(): Option<bool>
.asArray(): Option<Json[]>
.asMap(): Option<Map<text, Json>>

.toText(): text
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
Numbers, `bool`, `char` (as a one-character string), `text`, arrays, `List`, `Set` (as an array), `Map<text, V>` (as an object)
and `Option` (empty as `null`) implement both, when their elements do.
Both can be derived from a class's fields (see traits.md):
```
global data class User(text: name, i32: age, @json("e-mail") Option<text>: email);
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
Io.parse(text: path): Path

.read(): text throws IOError                  // the whole file as text
.readBytes(): u8[] throws IOError
.lines(): Stream<Result<text, IOError>> throws IOError
.open(): Reader throws IOError
.openWriter(): Writer throws IOError          // replaces the file
.write(text: content) throws IOError          // replaces the file
.write(u8[]: bytes) throws IOError            // raw bytes: 255 is written as the byte 11111111
.delete() throws IOError
.rename(text: to) throws IOError              // moves the file to the given path
.exists(): bool

.parent(): Option<Path>
.resolve(text: child): Path
.filename(): text
.extension(): Option<text>                    // "txt" for "notes.txt"

.isDirectory(): bool
.list(): List<Path> throws IOError            // the entries of a directory
.walk(): Stream<Path> throws IOError          // every file and directory below this one
.createDirectory() throws IOError             // and any missing parents
```

### Reader
```
.readBool(): bool throws IOError
.readBytes(i32: count): u8[] throws IOError
.readI32(): i32 throws IOError
.readI64(): i64 throws IOError
.readText(i32: bytes): text throws IOError    // reads that many bytes as UTF-8
.readText(): text throws IOError              // the rest of the file
.readLine(): text throws IOError              // without its line break; EndOfFileError at the end
.close() throws IOError                       // Reader is Closeable<IOError>
```

### Writer
```
.write(text: content) throws IOError          // as UTF-8
.write(u8[]: bytes) throws IOError
.flush() throws IOError
.close() throws IOError                       // Writer is Closeable<IOError>; flushes first
```

## Http
```
// Url
Http.create(text: url): Url throws ParseError

.get(): Response throws HttpError
.head(): Response throws HttpError
.delete(): Response throws HttpError
.options(): Response throws HttpError
.trace(): Response throws HttpError
.post(text: contentType, text: body): Response throws HttpError
.put(text: contentType, text: body): Response throws HttpError
.patch(text: contentType, text: body): Response throws HttpError
.websocket(): WebSocket throws HttpError

// Response
.code(): i32
.bytes(): u8[]
.text(): text
.headers(): Map<text, text>

// WebSocket
.isOpen(): bool
.send(text: message) throws HttpError
.onMessage(Function<text, void>: handler)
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
.length(): f64
```
Vectors support `+`, `-`, and `*` and `/` by a number.

## Time
```
// TimeField, an enum
NANO, MICRO, MILLI, SECOND, MINUTE, HOUR, DAY, WEEK, MONTH, YEAR

// Instant: a point in time
Instant.EPOCH: Instant
Instant.now(): Instant
Instant.ofEpochMillis(i64: millis): Instant
.epochMillis(): i64
.epochSeconds(): i64
.plus(Duration: d): Instant
.minus(Duration: d): Instant
.until(Instant: other): Duration

// DateTime: a date and time in the local time zone
DateTime.now(): DateTime
DateTime.of(Instant: instant): DateTime
.get(TimeField: field): i32
.with(TimeField: field, i32: value): DateTime throws ArgumentError
.plus(TimeField: field, i64: amount): DateTime
.minus(TimeField: field, i64: amount): DateTime
.toInstant(): Instant

// Duration
Duration.ZERO: Duration
Duration.of(TimeField: field, i64: amount): Duration
.as(TimeField: field): i64                    // whole units
.plus(Duration: d): Duration
.minus(Duration: d): Duration
.multiplied(f64: factor): Duration
.divided(f64: divisor): Duration
.negated(): Duration
```
`Instant`, `DateTime` and `Duration` are `Comparable`.

## RegEx
```
RegEx.create(text: pattern): RegEx throws ParseError
RegEx(text: pattern): RegEx        // the pattern must be a constant: checked at compile time

.matches(text: input): bool        // the whole input matches
.find(text: input): Option<Match>  // the first match anywhere in the input
.findAll(text: input): List<Match> // every match, in order, without overlaps
.pattern(): text

// Match
.text(): text
.groups(): text[]                  // the capture groups, from group 1; "" for a group that did not match
```

## Crypto
```
// nested classes of Crypto (see classes.md)
Crypto.A1Z26.encode(text: input): text                    // "abc" -> "1-2-3"
Crypto.A1Z26.decode(text: input): text throws ParseError
Crypto.Base64.encode(u8[]: input): text
Crypto.Base64.decode(text: input): u8[] throws ParseError
Crypto.Caesar.encode(text: input, i32: shift): text
Crypto.Caesar.decode(text: input, i32: shift): text
Crypto.Vigenere.encode(text: input, text: key): text
Crypto.Vigenere.decode(text: input, text: key): text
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
Task.sleep(Duration: d): Task<void>
Task.spawn(Function<T>: work): Task<T>            // runs work on a thread pool; captures must be Sendable
.cancel()
.isDone(): bool
.isCancelled(): bool
.detach()                                         // lets the task run without being awaited

// Thread<T>
Thread.start(Function<T>: work): Thread<T>
.join(): T

// Channel<T>
Channel<T>()                                      // unbuffered
Channel<T>(i32: capacity)
.send(T: value)                                   // panics if the channel is closed
.receive(): Option<T>                             // empty once closed and drained
.close()

// Mutex<T>
Mutex<T>(T: value)
.lock(Function<T, R>: critical): R

// Atomic<T>, for integers and bool
Atomic<T>(T: value)
.get(): T
.set(T: value)
.add(T: amount): T                                // returns the new value
.compareAndSet(T: expected, T: value): bool
```
Every `Io` and `Http` function that waits for input or output has an `Async` version that returns a `Task`:
`readAsync()`, `readBytesAsync()`, `writeAsync(...)`, `getAsync()`, `postAsync(...)` and so on.
