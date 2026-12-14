# Grammar

The syntax in EBNF. `{ x }` is zero or more, `[ x ]` is optional, `|` separates alternatives,
and quoted text is literal. The other files describe what each construct means.

## Lexical
```ebnf
identifier   = letter , { letter | digit | "_" } ;          (* not a keyword *)
memberName   = identifier | keyword ;                      (* see below *)
letter       = "a".."z" | "A".."Z" | "_" ;
digit        = "0".."9" ;
hexDigit     = digit | "a".."f" | "A".."F" ;
anyChar      = ? any Unicode code point ? ;
newline      = ? a line feed, optionally after a carriage return ? ;
textChar     = ? any code point except '"', '\', '{', '}' and newline ? ;
charChar     = ? any code point except "'", '\' and newline ? ;

integer      = ( decimal | hex | binary ) , [ intSuffix ] ;
decimal      = digit , { digit | "_" } ;
hex          = "0x" , hexDigit , { hexDigit | "_" } ;
binary       = "0b" , ( "0" | "1" ) , { "0" | "1" | "_" } ;
intSuffix    = "i8" | "i16" | "i32" | "i64" | "u8" | "u16" | "u32" | "u64" ;
float        = decimal , "." , decimal , [ "f32" | "f64" ] ;
char         = "'" , ( charChar | escape | "\\'" ) , "'" ;     (* one code point *)

text         = '"' , { textChar | escape | interpolation } , '"'
             | '"""' , { anyChar | interpolation } , '"""' ;   (* raw: no escapes *)
interpolation = "{" , expression , "}" ;                    (* "{{" and "}}" are literal braces *)
escape       = "\" , ( "n" | "t" | "r" | "\" | '"' | "0" | "u{" , hexDigit , { hexDigit } , "}" ) ;

lineComment  = "//" , { anyChar } , newline ;
docComment   = "///" , { anyChar } , newline ;                (* attached to the next declaration *)
blockComment = "/*" , { anyChar } , "*/" ;
```

Keywords:
```
abstract as assert async await break case catch class const continue default defer do else
enum extends extern false final for from function global if impl import is open operator override panic
private protected pure return static super switch test then this throw throws trait true try unsafe val while yield
```
Some words are keywords only in one place, and ordinary identifiers elsewhere (so `map.get(key)` works):
- `get` and `set` inside a property's braces
- `field` and `value` inside an accessor
- `in` and `out` before a type parameter's name
- `data` before `class`, and `generate` before `function`
- `type` and `distinct` at the start of a type alias
- `use` at the start of a statement, before `val` or a type
- `_` in a destructuring, `case` or `is` pattern, where it matches anything (it is never an identifier)

Any word, keywords included, can be a **member name**: after `.` or `?.`, and as the name of a function or
property declared in a class, enum or trait (`Enum.from(...)`, `path.open()`, `static function default()`).
Module functions and consts use ordinary identifiers.
Local variables, parameters and types cannot use keywords as names.

## Modules
```ebnf
module       = { import } , { topDecl } ;

import       = "import" , ( "*" | importName , { "," , importName } ) , "from" , text , ";" ;
importName   = identifier , [ "as" , identifier ] ;

topDecl      = { annotation } , ( classDecl | enumDecl | traitDecl | implDecl | testDecl | aliasDecl
                               | moduleFunction | constDecl ) ;
moduleFunction = [ "global" ] , [ "pure" ] , [ "async" ] , [ "generate" ] ,
               "function" , [ typeParams ] , identifier , parameters , returnType , block ;
annotation   = "@" , identifier , [ "(" , [ arguments ] , ")" ] ;
testDecl     = [ "async" ] , "test" , text , block ;
```

## Declarations
```ebnf
classDecl    = [ "global" ] , [ "open" | "abstract" ] , "class" , [ typeParams ] , identifier ,
               [ "extends" , type ] , classBody
             | [ "global" ] , "data" , "class" , [ typeParams ] , identifier , parameters ,
               ( classBody | ";" ) ;
classBody    = "{" , { member } , "}" ;

enumDecl     = [ "global" ] , "enum" , identifier , [ "extends" , type ] ,
               "{" , enumValue , { "," , enumValue } , ";" , { member } , "}" ;
enumValue    = { annotation } , identifier , [ "(" , [ arguments ] , ")" ]   (* arguments for the enum's constructor *)
             | { annotation } , identifier , parameters ;     (* a value with its own fields *)

traitDecl    = [ "global" ] , "trait" , [ typeParams ] , identifier , [ "extends" , type , { "," , type } ] ,
               "{" , { traitFunction } , "}" ;
traitFunction = { annotation } , [ "static" ] , [ "pure" ] , [ "async" ] , "function" , [ typeParams ] , memberName , parameters , returnType ,
               ( ";" | block )
             | { annotation } , property ;

aliasDecl    = [ "global" ] , [ "distinct" ] , "type" , [ typeParams ] , identifier , "=" , type , ";" ;

implDecl     = "impl" , type , "for" , type ,
               ( "{" , { { annotation } , ( function | property ) } , "}" | ";" ) ;   (* ";" derives it *)

member       = { annotation } , memberDecl ;
memberDecl   = field | property | constDecl | constructor | function | operatorDecl | externDecl | staticAssert
             | [ "protected" ] , ( classDecl | enumDecl | traitDecl | aliasDecl ) ;   (* nested; private unless global or protected *)
field        = [ "protected" ] , type , ":" , identifier , [ "=" , expression ] , ";" ;
staticAssert = "static" , "assert" , "(" , expression , "," , expression , ")" , ";" ;
constDecl    = [ "global" ] , "const" , identifier , "=" , expression , { "," , identifier , "=" , expression } , ";" ;
constructor  = [ "protected" ] , identifier , parameters , [ throwsClause ] , ( ";" | block ) ;
                                                            (* the identifier is the class name *)
function     = [ visibility ] , [ "static" ] , [ inheritance ] , [ "pure" ] , [ "async" ] , [ "generate" ] ,
               "function" , [ typeParams ] , memberName , parameters , returnType , ( block | ";" ) ;
                                                            (* ";" only for abstract functions *)
property     = [ visibility ] , [ "static" ] , [ inheritance ] , type , ":" , memberName ,
               "{" , accessor , [ accessor ] , "}" , [ "=" , expression , ";" ] ;
accessor     = [ "global" | "protected" | "private" ] , ( "get" | "set" ) , ( ";" | block ) ;
visibility   = "global" | "protected" ;                     (* private when omitted *)
inheritance  = "open" | "abstract" | "override" | "final" , "override" ;
externDecl   = [ visibility ] , "extern" , text , "static" , "function" , memberName , parameters , returnType , ";" ;
operatorDecl = "operator" , operatorSymbol , parameters , returnType , block ;
operatorSymbol = "+" | "-" | "*" | "/" | "%" | "&" | "|" | "^" | "<<" | ">>" | "!" | "[]" | "[]=" ;

parameters   = "(" , [ parameter , { "," , parameter } ] , ")" ;
parameter    = { annotation } , type , [ "..." ] , ":" , identifier , [ "=" , expression ] ;   (* a default *)
returnType   = [ ":" , type ] , [ throwsClause ] ;
throwsClause = "throws" , type , { "," , type } ;

typeParams   = "<" , typeParam , { "," , typeParam } , ">" ;
typeParam    = [ "in" | "out" ] , identifier , [ "extends" , type , { "&" , type } ] ;
```

## Types
```ebnf
type         = unionMember , { "|" , unionMember } ;          (* a union: see type.md *)
unionMember  = [ "pure" ] , baseType , { "[" , "]" } ;     (* "pure" only before Function<...> *)
baseType     = identifier , [ typeArgs ]                    (* Int32, Text, List<Int32>, MyClass *)
             | "(" , type , "," , type , { "," , type } , ")"   (* a tuple *)
             | "(" , type , ")"                             (* grouping: (Int32 | Text)[] *)
             | qualified ;                                  (* a nested type: Crypto.Base64 *)
typeArgs     = "<" , typeArg , { "," , typeArg } , ">" ;
typeArg      = type , [ "..." ] ;                           (* "..." only in Function<...> *)
qualified    = identifier , "." , identifier , { "." , identifier } , [ typeArgs ] ;
```

## Statements
```ebnf
block        = "{" , { statement } , "}" , { catchHandler } ;

statement    = block
             | varDecl , ";" | constDecl
             | "use" , varDecl , ";"                       (* closed when the block ends *)
             | "unsafe" , block
             | staticAssert
             | ifStatement | whileStatement | doWhileStatement | forStatement | switchStatement
             | "return" , [ expression ] , ";"
             | "throw" , expression , ";"
             | "yield" , expression , ";"
             | "break" , [ identifier ] , ";" | "continue" , [ identifier ] , ";"
             | identifier , ":" , ( whileStatement | doWhileStatement | forStatement )   (* a label *)
             | "defer" , [ deferFilter ] , ( block | expression , ";" )
             | "panic" , "(" , expression , ")" , ";"
             | assignment , ";"
             | expression , ";" ;

varDecl      = type , ":" , identifier , [ "=" , expression ]
             | "val" , identifier , "=" , expression
             | destructure , "=" , expression ;

destructure  = "val" , "(" , namePart , { "," , namePart } , ")"
             | "(" , typedPart , { "," , typedPart } , ")" ;
namePart     = identifier | "_" | "(" , namePart , { "," , namePart } , ")" ;
typedPart    = type , ":" , identifier | "_" | "(" , typedPart , { "," , typedPart } , ")" ;

assignment   = target , assignOp , expression ;
target       = postfix ;                                    (* a variable, field or index *)
assignOp     = "=" | "+=" | "-=" | "*=" | "/=" | "%=" | "+%=" | "-%=" | "*%=" | "&&=" | "||="
             | "&=" | "|=" | "^=" | "<<=" | ">>=" ;

condition    = expression , [ "as" , identifier ] ;

ifStatement  = "if" , "(" , condition , ")" , statement ,
               { "else" , "if" , "(" , condition , ")" , statement } ,
               [ "else" , statement | elseHandlers ] ;

whileStatement = "while" , "(" , condition , ")" , statement , [ elseHandlers ] , [ "then" , block ] ;
doWhileStatement = "do" , block , "while" , "(" , expression , ")" , [ "then" , block ] , [ ";" ] ;

forStatement = "for" , [ "await" ] , "(" , forHeader , ")" , statement , [ elseHandlers ] , [ "then" , block ] ;
forHeader    = [ varDecl | assignment ] , ";" , [ condition ] , ";" , [ assignment | expression ]
             | forVariable , ":" , expression ;
forVariable  = type , ":" , identifier
             | "val" , identifier                          (* the element type, inferred *)
             | destructure ;

switchStatement = switch , [ elseHandlers ] ;
switch       = "switch" , "(" , condition , ")" , "{" , { case } , [ default ] , "}" , { catchHandler } ;
case         = "case" , pattern , [ "if" , expression ] , ":" , block ;
pattern      = simplePattern , { "|" , simplePattern } ;
simplePattern = "_"
             | "val" , identifier
             | type , ":" , identifier
             | "(" , pattern , "," , pattern , { "," , pattern } , ")"     (* a tuple *)
             | "(" , pattern , ")"                                        (* grouping *)
             | ( identifier | qualified ) , "(" , [ pattern , { "," , pattern } ] , ")"
                                                         (* an enum value with data, or a data class *)
             | type                                                       (* a type test *)
             | shift                                                      (* a value *)
             | [ shift ] , rangeOp , shift ;                              (* a range: ..3, 1..5, 0..<n *)
default      = "default" , ":" , block ;

elseHandlers = elseHandler , { elseHandler } ;
elseHandler  = "else" , "(" , [ type , ":" ] , identifier , ")" , block
             | "else" , block ;                             (* untyped, unnamed; must be last *)

catchHandler = "catch" , "(" , [ type , ":" ] , identifier , ")" , block
             | "catch" , block
             | "catch" , shift ;                            (* a fallback value; must be last *)

deferFilter  = "(" , [ type , ":" ] , identifier , ")" ;
```

## Expressions
From lowest to highest precedence. Binary operators are left-associative unless noted.
```ebnf
expression   = lambda | catchExpr ;

lambda       = lambdaParams , "->" , ( expression | block ) ;
lambdaParams = identifier
             | "(" , [ lambdaParam , { "," , lambdaParam } ] , ")" ;
lambdaParam  = [ type , [ "..." ] , ":" ] , identifier , [ "..." ]
             | "(" , namePart , "," , namePart , { "," , namePart } , ")"      (* a tuple, taken apart *)
             | "(" , typedPart , "," , typedPart , { "," , typedPart } , ")" ;

catchExpr    = ternary , { catchHandler } ;
ternary      = elvis , [ "?" , ternary , ":" , ternary ] ;           (* right-associative *)
elvis        = logicalOr , [ "?:" , elvis ] ;                 (* right-associative *)
logicalOr    = andExpr , { "||" , andExpr } ;
andExpr      = comparison , { "&&" , comparison } ;
comparison   = range , ( { compareOp , range } | "is" , simplePattern ) ;   (* chains; see operators.md *)
compareOp    = "==" | "!=" | "<" | "<=" | ">" | ">=" | "<=>" | "===" | "!==" ;
range        = bitOr , [ rangeOp , bitOr ] | rangeOp , bitOr ;
rangeOp      = ".." | "..<" ;                              (* "..<" excludes the end *)
bitOr        = bitXor , { "|" , bitXor } ;
bitXor       = bitAnd , { "^" , bitAnd } ;
bitAnd       = shift , { "&" , shift } ;
shift        = additive , { ( "<<" | ">>" ) , additive } ;
additive     = multiplicative , { ( "+" | "-" | "+%" | "-%" ) , multiplicative } ;
multiplicative = unary , { ( "*" | "/" | "%" | "*%" ) , unary } ;
unary        = ( "+" | "-" | "!" | "++" | "--" | "try" | "assert" | "await" ) , unary
             | postfix ;
postfix      = primary , { ( "." | "?." ) , memberName , [ typeArgs ]
                         | "." , decimal                    (* a tuple element: t.0 *)
                         | "(" , [ arguments ] , ")"
                         | "[" , expression , { "," , expression } , "]"
                         | "[" , bitOr , ".." , "]"           (* a slice to the end *)
                         | "++" | "--" } ;
arguments    = argument , { "," , argument } ;
argument     = [ identifier , ":" ] , expression , [ "..." ] ;   (* a named argument *)

primary      = literal
             | identifier , [ typeArgs ]
             | "this" | "super"
             | "(" , expression , ")"
             | "(" , expression , "," , expression , { "," , expression } , ")"    (* a tuple *)
             | "[" , [ expression , { "," , expression } ] , "]"
             | switch , [ elseHandlers ]
             | "assert" , "(" , expression , "," , expression , ")" ;

literal      = integer | float | char | text | "true" | "false" ;
```

## Notes on ambiguities
These are resolved by the rules below, not by the grammar alone.

1. **Generic `<`.** After an identifier, `<` starts type arguments only if the identifier names a generic class,
   trait or function; otherwise it is less-than. This needs the names in scope while parsing. Inside type arguments, `>>` closes two lists: `List<Option<Int32>>`.
2. **Lambdas.** A `(` starts lambda parameters if the matching `)` is followed by `->`. Otherwise it is a parenthesized expression.
3. **`else (`.** After an `if`, `while`, `for` or `switch`, `else (` followed by `identifier )` or `type : identifier )`
   and then `{` is an error handler. An `else` branch whose statement starts with `(` must be wrapped in braces.
4. **`catch` after `}`.** A `catch` after the closing brace of a block or `switch` belongs to that block or `switch`
   (see errors.md). To catch a `Result` a `switch` expression yields, wrap the switch in parentheses.
5. **`try` and `assert`.** Their operand is the whole `postfix` chain after them; they unwrap every `Result` and `Option` in it.
   `await` takes the same operand, and waits for the first `Task` in it; the rest of the chain works on the task's value.
   `catch` handlers directly after a `try` expression, or after `return expression`, belong to the `try` or `return`.
   `try await f().g()` awaits `f()`, then unwraps the `Result` the task gives and any `Result` from `.g()`.
6. **`as`.** `as` is only allowed at the top level of a `condition`: around the whole condition expression.
   In a `catchHandler` or `import` it is part of those rules instead.
7. **Case patterns.** In a `case` or after `is`, `|` separates alternatives, also inside parentheses: `x is ("MS" | "SM")`.
   When both sides are types, the alternatives are the same as a union type. To compare with a bitwise or,
   compute it outside the pattern: `val mask = a | b;`, then `case mask:`.
   A bare name is read as a type if it names a type, and as a value to compare with otherwise; it never binds a variable.
   `Name(...)` is a pattern that takes the value apart if `Name` is an enum value with data or a data class,
   and a value (a call) otherwise. After `is`, the same rules apply.
   A union type with a binding needs parentheses: `case (Int32 | Text): v:`.
   In the middle of a ternary, `x is T : name` would be ambiguous with the `:` of the ternary:
   the `:` always ends the middle operand, so write `c ? (x is T: v) : y`.
   In `case p if cond:`, the `if` starts a guard.
8. **Labels and declarations.** `name :` followed by `for`, `while` or `do` is a label.
   Otherwise, a statement that starts with `type :` is a declaration. Since no expression can be followed by `:`
   at the start of a statement, this needs no lookahead beyond the type.
9. **Text interpolation.** Inside a text literal, `{` starts an expression that ends at the matching `}`.
   The lexer tracks nesting, so `"{map.get("a") catch 0}"` is one literal.
10. **Tuples and destructuring.** `(a, b)` with a comma is a tuple; `(a)` is a parenthesized expression.
    A statement that starts with `(` and whose matching `)` is followed by `=` is a destructuring declaration.
    In a `for` header, `(` followed by `type :` or `_` starts destructuring.
11. **Statement-only assignment.** Assignment is not an expression, so `=` never appears inside an expression.
12. **`assert`.** `assert x` checks a `Bool` condition, or unwraps a `Result` or `Option` (see errors.md).
    `assert(a, b)` with two arguments adds a message or an error to throw; `assert(a)` is the one-argument form in parentheses.
13. **Named arguments.** In an argument list, `identifier :` at the start of an argument names it.
    No expression starts with `identifier :`, so this needs one token of lookahead.
