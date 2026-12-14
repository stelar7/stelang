# Style

Conventions for stelang code. The compiler does not enforce them; a formatter and linter should.

## Naming
| What | Style | Example |
|------|-------|---------|
| classes, enums, traits, type aliases | PascalCase | `HttpClient`, `UserId` |
| functions, properties, fields, locals, parameters | camelCase | `parseDigit`, `maxSize` |
| consts and enum values | UPPER_SNAKE_CASE | `MAX_SIZE`, `Color.DARK_RED` |
| values of an enum with data | PascalCase, like constructors, with or without fields | `Shape.Circle(1.0)`, `Shape.Empty` |
| type parameters | one capital letter, or PascalCase | `T`, `K`, `V`, `Element` |
| modules and directories | lowercase, `_` between words | `geometry/point_cache.st7` |
| test names | a sentence | `test "parses an empty list" { }` |

- Acronyms are written as words: `HttpError`, `parseJson`, not `HTTPError`.
- Functions returning `Bool` read as questions: `isEmpty()`, `hasNext()`, `contains(x)`.
- Error classes end in `Error`: `ConfigError`.

## Formatting
- Indent with 4 spaces. Lines are at most 120 characters.
- Opening braces go on the same line: `if (x) {`. `else`, `catch` and `then` go on the line of the closing brace: `} else {`.
- Bodies of `if`, `for` and `while` use braces, except a single short statement on the same line: `if (done) return;`.
- One space around binary operators, after commas, and after `:` in declarations: `Int32: count = 0`.
  No space before `:` in a declaration, and none inside parentheses or brackets.
- Named arguments: `connect(host, port: 8080)`.
- Prefer `val` when the type is clear from the value; write the type when it is not.

## File layout
In this order, separated by blank lines:
1. imports, sorted by module path, `import *` last
2. module consts, then the module's main declarations: its `global` class, named like the file in PascalCase
   (`point_cache.st7` holds `PointCache`), or its `global` functions
3. other classes, enums, traits and private module functions
4. `impl`s
5. `test` blocks

Inside a class: consts, then fields and properties, then constructors, then functions (`global` first), then operators,
then nested types.

## Documentation
Every `global` declaration has a `///` doc comment (see docs.md). The first sentence says what it does;
`@deprecated` says what to use instead.
