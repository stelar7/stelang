# Doc comments and annotations

## Doc comments
A comment starting with `///` documents the declaration right after it:
a class, enum, trait, type alias, function, property, field, const, enum value or test.
Several `///` lines in a row form one doc comment. The text is Markdown.
```
/// A point on a 2D grid.
global class Point {
    /// The horizontal position, from the left edge.
    global i32: x { get; }

    /// Returns the distance to `other`, in grid steps.
    ///
    /// - `other`: the point to measure to
    global function distance(Point: other): i32 { ... }
}
```
A `///` comment that is not followed by a declaration is a compile warning.
Tools such as documentation generators and editors read doc comments; the compiler only attaches them.

## Annotations
An annotation starts with `@` and comes before a declaration, after its doc comment.
Some annotations take arguments in parentheses.
```
/// Use `distance` instead.
@deprecated("use distance")
global function dist(Point: other): i32 { ... }
```

The language has a fixed set of annotations; programs cannot define their own.

| Annotation | On | Meaning |
|------------|----|---------|
| `@deprecated(text: reason)` | any declaration | using it gives a compile warning with the reason |
| `@ignore(text: reason)` | `test` | the test is not run, and is reported as ignored |
| `@timeout(i32: seconds)` | `test` | the test fails if it runs longer |
| `@inline` | function | asks the compiler to inline calls to it; a hint only |
| `@allow(text: warning)` | any declaration | turns off a named compile warning inside it |
| `@main` | static function | marks the entry point, when a module has more than one class with `main` |
| `@json(text: name)` | field, data class parameter | the member name used by derived `ToJson` and `FromJson` (see builtin.md) |

An annotation on a declaration it does not apply to is a compile error.
