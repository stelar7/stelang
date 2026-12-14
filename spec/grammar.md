# Grammar

The syntax in EBNF. `{ x }` is zero or more, `[ x ]` is optional, `|` separates alternatives,
and quoted text is literal. The other files describe what each construct means.

## Lexical
```ebnf
identifier   = letter , { letter | digit | "_" } ;          (* not a keyword *)
letter       = "a".."z" | "A".."Z" | "_" ;

integer      = ( decimal | hex | binary ) , [ intSuffix ] ;
decimal      = digit , { digit | "_" } ;
hex          = "0x" , hexDigit , { hexDigit | "_" } ;
binary       = "0b" , ( "0" | "1" ) , { "0" | "1" | "_" } ;
intSuffix    = "i8" | "i16" | "i32" | "i64" | "u8" | "u16" | "u32" | "u64" ;
float        = decimal , "." , decimal , [ "f32" | "f64" ] ;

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
enum extends false final for from function global if impl import open operator override panic
private protected pure return static switch test then throw throws trait true try val while yield
```
Some words are keywords only in one place, and ordinary identifiers elsewhere (so `map.get(key)` works):
- `get` and `set` inside a property's braces
- `field` and `value` inside an accessor
- `in` and `out` before a type parameter's name
- `_` in a destructuring pattern

## Modules
```ebnf
module       = { import } , { declaration } ;

import       = "import" , ( "*" | importName , { "," , importName } ) , "from" , text , ";" ;
importName   = identifier , [ "as" , identifier ] ;

declaration  = { annotation } , ( classDecl | enumDecl | traitDecl | implDecl | testDecl ) ;
annotation   = "@" , identifier , [ "(" , [ arguments ] , ")" ] ;
testDecl     = [ "async" ] , "test" , text , block ;
```

## Declarations
```ebnf
classDecl    = [ "global" ] , [ "open" | "abstract" ] , "class" , [ typeParams ] , identifier ,
               [ "extends" , type ] , classBody ;
classBody    = "{" , { member } , "}" ;

enumDecl     = [ "global" ] , "enum" , identifier , [ "extends" , type ] ,
               "{" , enumValue , { "," , enumValue } , ";" , { member } , "}" ;
enumValue    = identifier , [ "(" , [ arguments ] , ")" ]   (* arguments for the enum's constructor *)
             | identifier , parameters ;                      (* a value with its own fields *)

traitDecl    = [ "global" ] , "trait" , [ typeParams ] , identifier , [ "extends" , type , { "," , type } ] ,
               "{" , { traitFunction } , "}" ;
traitFunction = [ "static" ] , "function" , [ typeParams ] , identifier , parameters , returnType ,
               ( ";" | block )
             | property ;

implDecl     = "impl" , type , "for" , type , "{" , { function | property } , "}" ;

member       = { annotation } , memberDecl ;
memberDecl   = field | property | constDecl | constructor | function | operatorDecl
             | [ visibility ] , ( classDecl | enumDecl | traitDecl ) ;   (* nested *)
field        = [ "protected" ] , type , ":" , identifier , [ "=" , expression ] , ";" ;
constDecl    = "const" , identifier , "=" , expression , { "," , identifier , "=" , expression } , ";" ;
constructor  = [ "protected" ] , identifier , parameters , [ throwsClause ] , ( ";" | block ) ;
                                                            (* the identifier is the class name *)
function     = [ visibility ] , [ "static" ] , [ inheritance ] , [ "pure" ] , [ "async" ] ,
               "function" , [ typeParams ] , identifier , parameters , returnType , ( block | ";" ) ;
                                                            (* ";" only for abstract functions *)
property     = [ visibility ] , [ "static" ] , [ inheritance ] , type , ":" , identifier ,
               "{" , accessor , [ accessor ] , "}" , [ "=" , expression , ";" ] ;
accessor     = [ "global" | "protected" | "private" ] , ( "get" | "set" ) , ( ";" | block ) ;
visibility   = "global" | "protected" ;                     (* private when omitted *)
inheritance  = "open" | "abstract" | "override" | "final" , "override" ;
operatorDecl = "operator" , operatorSymbol , parameters , returnType , block ;
operatorSymbol = "+" | "-" | "*" | "/" | "%" | "&" | "|" | "^" | "<<" | ">>" | "!" | "[]" | "[]=" ;

parameters   = "(" , [ parameter , { "," , parameter } ] , ")" ;
parameter    = type , [ "..." ] , ":" , identifier ;
returnType   = [ ":" , type ] , [ throwsClause ] ;
throwsClause = "throws" , type , { "," , type } ;

typeParams   = "<" , typeParam , { "," , typeParam } , ">" ;
typeParam    = [ "in" | "out" ] , identifier , [ "extends" , type , { "&" , type } ] ;
```

## Types
```ebnf
type         = baseType , { "[" , "]" } ;
baseType     = identifier , [ typeArgs ]                    (* i32, text, List<i32>, MyClass *)
             | "(" , type , "," , type , { "," , type } , ")"   (* a tuple *)
             | qualified ;                                  (* DbError.TIMEOUT, only in handlers *)
typeArgs     = "<" , typeArg , { "," , typeArg } , ">" ;
typeArg      = type , [ "..." ]                             (* "..." only in Function<...> *)
             | "pure" , type                                (* pure Function<...> *)
             | type , { "|" , type } ;                      (* unions, only as an error type *)
qualified    = identifier , "." , identifier ;
```

## Statements
```ebnf
block        = "{" , { statement } , "}" , { catchHandler } ;

statement    = block
             | declaration-statement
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

declaration-statement
             = declaration , ";" | constDecl ;
declaration  = type , ":" , identifier , [ "=" , expression ]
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

forStatement = "for" , "(" , forHeader , ")" , statement , [ elseHandlers ] , [ "then" , block ] ;
forHeader    = [ declaration | assignment ] , ";" , [ condition ] , ";" , [ assignment | expression ]
             | forVariable , ":" , expression ;
forVariable  = type , ":" , identifier
             | destructure ;

switchStatement = switch , [ elseHandlers ] ;
switch       = "switch" , "(" , condition , ")" , "{" , { case } , [ default ] , "}" , { catchHandler } ;
case         = "case" , pattern , [ "if" , expression ] , ":" , block ;
pattern      = simplePattern , { "|" , simplePattern } ;
simplePattern = "_"
             | "val" , identifier
             | type , ":" , identifier
             | "(" , pattern , "," , pattern , { "," , pattern } , ")"     (* a tuple *)
             | qualified , "(" , [ pattern , { "," , pattern } ] , ")"     (* an enum value with data *)
             | type                                                       (* a type test *)
             | shift ;                                                    (* a value *)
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
lambdaParam  = [ type , [ "..." ] , ":" ] , identifier , [ "..." ] ;

catchExpr    = ternary , { catchHandler } ;
ternary      = orExpr , [ "?" , expression , ":" , expression ] ;      (* right-associative *)
orExpr       = elvis ;
elvis        = logicalOr , [ "?:" , elvis ] ;                 (* right-associative *)
logicalOr    = andExpr , { "||" , andExpr } ;
andExpr      = comparison , { "&&" , comparison } ;
comparison   = range , { compareOp , range } ;              (* chains; see operators.md *)
compareOp    = "==" | "!=" | "<" | "<=" | ">" | ">=" | "<=>" | "===" | "!==" ;
range        = bitOr , [ ".." , bitOr ] | ".." , bitOr ;
bitOr        = bitXor , { "|" , bitXor } ;
bitXor       = bitAnd , { "^" , bitAnd } ;
bitAnd       = shift , { "&" , shift } ;
shift        = additive , { ( "<<" | ">>" ) , additive } ;
additive     = multiplicative , { ( "+" | "-" | "+%" | "-%" ) , multiplicative } ;
multiplicative = unary , { ( "*" | "/" | "%" | "*%" ) , unary } ;
unary        = ( "+" | "-" | "!" | "++" | "--" | "try" | "assert" | "await" ) , unary
             | postfix ;
postfix      = primary , { ( "." | "?." ) , identifier , [ typeArgs ]
                         | "." , decimal                    (* a tuple element: t.0 *)
                         | "(" , [ arguments ] , ")"
                         | "[" , expression , { "," , expression } , "]"
                         | "++" | "--" } ;
arguments    = argument , { "," , argument } ;
argument     = expression , [ "..." ] ;

primary      = literal
             | identifier , [ typeArgs ]
             | "(" , expression , ")"
             | "(" , expression , "," , expression , { "," , expression } , ")"    (* a tuple *)
             | "[" , [ expression , { "," , expression } ] , "]"
             | switch , [ elseHandlers ]
             | "assert" , "(" , expression , "," , expression , ")" ;

literal      = integer | float | text | "true" | "false" ;
```

## Notes on ambiguities
These are resolved by the rules below, not by the grammar alone.

1. **Generic `<`.** After an identifier, `<` starts type arguments only if the identifier names a generic class,
   trait or function; otherwise it is less-than. This needs the names in scope while parsing.
2. **Lambdas.** A `(` starts lambda parameters if the matching `)` is followed by `->`. Otherwise it is a parenthesized expression.
3. **`else (`.** After an `if`, `while`, `for` or `switch`, `else (` followed by `identifier )` or `type : identifier )`
   and then `{` is an error handler. An `else` branch whose statement starts with `(` must be wrapped in braces.
4. **`catch` after `}`.** A `catch` after the closing brace of a block or `switch` belongs to that block or `switch`
   (see errors.md). To catch a `Result` a `switch` expression yields, wrap the switch in parentheses.
5. **`try` and `assert`.** Their operand is the whole `postfix` chain after them; they unwrap the first `Result` or `Option` in it.
   `catch` handlers directly after a `try` expression belong to the `try`.
   `await` takes the same operand: `try await f()` awaits `f()`, then unwraps the `Result` the task gives.
6. **`as`.** `as` is only allowed at the top level of a `condition`: around the whole condition expression.
   In a `catchHandler` or `import` it is part of those rules instead.
7. **Case patterns.** In a `case`, a top-level `|` separates alternatives. Write `(a | b)` for a bitwise or.
   A bare name is read as a type if it names a type, and as a value to compare with otherwise; it never binds a variable.
   `Name(...)` is an enum value pattern if `Name` is an enum value with data, and a value (a call) otherwise.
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
12. **`assert`.** `assert x` checks a `bool` condition, or unwraps a `Result` or `Option` (see errors.md).
    `assert(a, b)` with two arguments adds a message or an error to throw; `assert(a)` is the one-argument form in parentheses.
