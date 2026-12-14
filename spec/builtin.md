# Default classes

Argument names in these lists: `int` is any integer type, `float` any float type,
`a...` means any number of arguments.

`predicate` is a `Function<T, bool>`, `function` a `Function<T, U>`, `comparator` a `Function<T, T, i32>`
and `supplier` a `Function<T>` (see functions.md).

Functions that can fail are marked with `throws` and their error types;
they return a `Result` (see errors.md).
Built-in errors: `Error`, `IOError`, `NotFoundError extends IOError`, `EndOfFileError extends IOError`, `Never` (no errors; see errors.md), `ParseError`, `HttpError`, `ArgumentError`, `NoMatchError` (no enum value matches, see classes.md).

## Result
```
<T, E>
.ok(value)
.err(error)
.isOk()
.isErr()
.value()
.error()
.valueOr(default)
.map(function)
```

## Error
```
.message()
.cause()
.wrap(Error)
```


## bool
```
.toggle()
.TRUE
.FALSE
```

## text
```
.at(int)
.concat(text)
.contains(text)
.endsWith(RegEx)
.equalsIgnoreCase(text)
.format(text...)
.indexOf(text)
.replace(text, text)
.reverse()
.repeat(int)            // repeats the text int times
.substring(int)
.substring(int, int)
.startsWith(RegEx)
.size()
.stretch(int)           // repeats the text untill its int characters long (might also shorten it)
.split(RegEx)
.trim()
.toUpperCase()
.toLowerCase()
.toTitleCase()
```

## Integers (i8, i16, i32, i64)
```
.MAX
.MIN
.oneBits()
.bitCount()
.leadingZeroBits()
.trailingZeroBits()
.toHex()
.toOctal()
.toBinary()
.highestOneBit()
.sign()
.rotateLeft(int)
.rotateRight(int)
```

## Floats (f32, f64)
```
.INFINITY
.NaN
.isInfinite()
.isNaN()
.toHex()
.toOctal()
.toBinary()
```

## Class
```
.type()
```

## Enum
```
.name()
.ordinal()
.from(object)   throws NoMatchError
```

## System
```
.output(text)
.outputFormat(text, a...)

.input()

.millis()
```
## Math
```
.PI
.TAU
.E

.asin(a)
.acos(a)
.atan(a)
.atan2(y, x)
.sin(a)
.cos(a)
.tan(a)
.hypot(a, b)

.abs(a)
.ceil(a)
.floor(a)
.round(a)

.max(a...)
.min(a...)

.sign(a)

.log(a)
.exp(a)

.pow(a, b)

.sqrt(a)
.cbrt(a)
```

## Random
```
.num()          // random i64 between i64.MIN and i64.MAX
.numP()         // random number between 0 and i64.MAX
.numN()         // random number between i64.MIN and -1
.numP(max)      // random number between 0 and max
.numN(min)      // random number between min and -1
.num(min, max)  // random number between min and max

.nums()         // infinite stream of numbers 
.numsP()
.numsN()
.numsP(max)
.numsN(min)
.nums(min, max)


.text()
.text(length)

.texts()
.texts(length)


.float()
.floatP()
.floatN()
.floatP(max)
.floatN(min)
.float(min, max)

.floats()
.floatPs()
.floatNs()
.floatPs(max)
.floatNs(min)
.floats(min, max)


.bool()
.bools()
```

## List
```
<Type>
.add(a...)
.addAll(list)

.contains(a...)            // true if it contains all of a
.containsAll(list)

.of(a...)

.distinct()
.filter(predicate)
.map(function)
.forEach(function)
.reduce(start_value, function)

.get(index)
.index(object)

.isEmpty()
.remove(index)
.retain(list)

.size()

.sort(comparator)
.sublist(from, to)

.asStream()
.asArray()
```

## Stream
```
<Type>
.allMatches(predicate)
.anyMatches(predicate)
.noneMatches(predicate)

.count()

.distinct()
.filter(predicate)
.map(function)
.forEach(function)
.reduce(start_value, function)
.sorted(comparator)

.generate(supplier)
.of(a...)

.peek()
.first()
.isEmpty()
.min(comparator)
.max(comparator)

.limit(count)
.skip(count)

.toList()
```

## Map
```
<Key, Value>
.of(key, value, key, value...)   // alternating keys and values

.get(key)
.getDefault(key, default)

.put(key, value)
.putAll(map)

.hasKey(key)
.hasValue(value)

.isEmpty()

.keys()
.values()

.putIfPresent(key, value)
.putIfAbsent(key, value)

.remove(key)
```

## Json
```
.parse(text)   throws ParseError
.read(path)    throws IOError, ParseError

.get(text)
.set(text, value)

.asText()
.asInt()
.asFloat()
.asBool()
.asArray()
.asMap()

.toText()

.write(path)
```


## IO
```
// Path
.parse(text)

.write(text)  throws IOError
.write(i8[])  throws IOError   // writes the numbers as binary, so 255 is written as the raw byte 11111111
.read()       throws IOError   // the whole file as text
.open()       throws IOError   // a RandomAccessReader
.delete()     throws IOError
.rename(text) throws IOError   // moves the file to the given path
.lines()      throws IOError   // a Stream of the file's lines; each line is a Result<text, IOError>

.parent()
.resolve(text)
.filename()
```

#### RandomAccessReader
```
// every read throws IOError
.close()
.readBoolean()
.readBytes(int)
.readInt()
.readText(int)  // read int bytes of text
.readText()     // reads the rest of the reader as text
.readLine()     // the next line without its line break; EndOfFileError at the end
```

## HTTP
```
// URL
.create(text)

.connect()
.delete()
.get()
.head()
.options()
.patch(text, text)
.put(text, text)
.post(text, text)
.trace()

.websocket()

// every request above throws HttpError

// URLConnection
.responseCode()
.responseBytes()
.responseText()
.headers()

// Websocket
.state()
.close()
.send(text)
.onMessage(function)
```

## Vectors
```
// Vector2
<X, Y>
.x()
.y()


// Vector3
<X, Y, Z>
.x()
.y()
.z()

// Vector4
<X, Y, Z, W>
.x()
.y()
.z()
.w()
```


## Time
```
// DateTime
.now()
.of(instant)
.ofEpoch(i64)

.get(field)
.set(field, value)
.plus(field, value)
.minus(field, value)

.isBefore(datetime)
.isBefore(instant)
.isAfter(datetime)
.isAfter(instant)


// Instant
.EPOCH
.now()

.epochMillis()
.epochSeconds()

.set(field, value)
.plus(field, value)
.minus(field, value)


// Duration
.ZERO
.of(field, value)
.as(field)

.nanos()
.millis()
.seconds()
.hours()
.days()

.set(field, value)
.plus(field, value)
.minus(field, value)
.multiplied(f64)
.divided(f64)
.negated()


// TimeField
MICRO
NANO
MILLI
SECOND
MINUTE
HOUR
DAY
WEEK
MONTH
YEAR
CENTURY
MILLENNIA
FOREVER
```


## RegEx
```
.create(text)   throws ParseError
RegEx(text)            // with a constant pattern: checked at compile time, not fallible

.groups()
.matches()
.pattern()
```


## Crypto
```
// Each cipher has .encode and .decode, both returning text
Crypto.A1Z26.encode(text)           // "abc" -> "1-2-3"
Crypto.A1Z26.decode(text)
Crypto.Base64.encode(text)
Crypto.Base64.decode(text)
Crypto.Caesar.encode(text, int)     // int is the shift
Crypto.Caesar.decode(text, int)
Crypto.Vigenere.encode(text, text)  // second text is the key
Crypto.Vigenere.decode(text, text)
```
