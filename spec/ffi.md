# Native calls

stelang can call functions in C libraries. Declaring them is safe; calling them, and touching raw memory,
is only allowed inside an `unsafe` block.

## extern functions
An `extern` function is declared in a class, with the library it comes from and no body:
```
global class LibC {
    global extern "c" static function strlen(Pointer<u8>: s): u64;
    global extern "c" static function abs(i32: n): i32;
    global extern "m" static function cbrt(f64: x): f64;
}
```
- The text is the library name, without platform prefixes or extensions: `"m"` is `libm.so`, `libm.dylib` or `m.dll`.
  `"c"` is the C standard library.
- Libraries are loaded when the program starts. A missing library or function ends the program with an error before `main` runs.
- `extern` functions are always `static`, cannot be generic, `pure`, `async` or fail, and cannot have defaults or variable arguments.

## unsafe
```
global static function cubeRoot(f64: x): f64 {
    unsafe {
        return LibC.cbrt(x);
    }
}
```
- Calling an `extern` function, and every use of a `Pointer` other than passing it on, must be inside an `unsafe` block.
- `unsafe` is a promise from the programmer that the native code is used correctly. The compiler checks nothing inside native code:
  a mistake there can crash the program or corrupt memory, and is not a panic.
- An `unsafe` block is an ordinary block otherwise: it can contain any statement, and takes handlers like any block.
- A function containing `unsafe` code is not `unsafe` itself: wrap native calls in a safe function, and keep the `unsafe` block small.
- `pure` functions cannot contain `unsafe` blocks.

## Types
Only these types can be parameters or results of an `extern` function:

| stelang | C |
|---------|---|
| `i8` `i16` `i32` `i64` | `int8_t` `int16_t` `int32_t` `int64_t` |
| `u8` `u16` `u32` `u64` | `uint8_t` `uint16_t` `uint32_t` `uint64_t` |
| `f32` `f64` | `float` `double` |
| `bool` | `bool` (`_Bool`) |
| `void` (result only) | `void` |
| `Pointer<T>` | `T*`, where `T` is one of the types above, or `Pointer<...>` |
| `Option<Pointer<T>>` | a pointer that may be `NULL`: `NULL` is the empty `Option` |

Text, arrays, classes and lambdas cannot cross the boundary directly; copy them through `Native` memory.
A C function that never returns `NULL` can be declared to return `Pointer<T>`; one that may must return `Option<Pointer<T>>`.

## Pointers and native memory
Native memory is not managed by the garbage collector: what is allocated must be freed.
```
Native.allocate<T>(i64: count): Pointer<T>        // uninitialized; panics if out of memory
Native.free(Pointer<T>: pointer)
Native.fromText(text: value): Pointer<u8>         // a NUL-terminated UTF-8 copy; free it afterwards
Native.toText(Pointer<u8>: value): text throws ParseError   // reads up to the NUL
Native.fromArray(T[]: values): Pointer<T>         // a copy
Native.toArray(Pointer<T>: pointer, i64: count): T[]        // a copy

pointer[i64: index]: T                            // read
pointer[i64: index] = T: value                    // write
pointer.offset(i64: count): Pointer<T>
```
```
global static function length(text: s): u64 {
    unsafe {
        use val native = NativeText(s);           // freed when the block ends
        return LibC.strlen(native.pointer);
    }
}
```
- There is no bounds checking on pointers.
- A `Pointer` is not `Sendable`, `Equatable` or `Hashable`.
- `Native` and `Pointer` are in the default library, but every use of them except passing a pointer on needs `unsafe`.
- `extern` and `unsafe` are keywords.

`NativeText` above is a user class: a `Closeable<Never>` that calls `Native.fromText` in its constructor and `Native.free` in `close()`.
Wrapping native memory in a `Closeable` and declaring it with `use` (see errors.md) is the usual way to make sure it is freed.

Callbacks from C into stelang, C structs and variadic C functions are not supported.
