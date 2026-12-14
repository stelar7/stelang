# Modules and imports

## Modules
Every source file is a module. A module can contain any number of classes, enums, traits, type aliases, functions, consts,
`impl`s and `test` blocks.

### Module functions and consts
Functions and consts can be declared directly in a module, outside any class:
```
// text/stats.st7
global const VOWELS = "aeiou";

global pure function vowels(Text: s): Int64 {
    return s.chars().count(c -> VOWELS.contains("{c}"));
}

function helper() { }           // private to the module
```
- They are called by name inside the module, and imported by name like classes: `import vowels, VOWELS from "text/stats";`.
- A module function has no `this` and cannot be `static`, `open`, `abstract` or `override`; it can be `pure`, `async` and `generate`.
- Without `global`, a module function or const is private to its module.
- A module's classes, enums, traits, aliases, functions and consts share one namespace: two with the same name are a compile error.
  Overloaded module functions are allowed, as in classes.

A module is named by its path, with `/` as the separator and without the `.st7` extension:
- `"geometry/point"` is `geometry/point.st7`, relative to the source root
- `"./point"` and `"../util/text"` are relative to the importing file
- `"json:parser"` is the module `parser` of the dependency `json` (see project.md)

## Exports
Only classes, enums, traits, type aliases, functions and consts marked `global` can be imported by other modules.
An `impl` applies wherever both its trait and its type are visible (see traits.md); it is not imported by name.
Classes without `global` are private to their module, but visible to every class in it.
```
// geometry/point.st7
global data class Point(Int32: x, Int32: y);

class PointCache {      // only usable inside geometry/point.st7
}
```
Members of an imported class still follow the function rules in functions.md:
only `global` functions and properties can be used from outside the class.

## Imports
Imports come first in a file, before any declaration. An import names one or more classes, enums, traits, type aliases, functions or consts, or `*`.
```
// one class
import Point from "geometry/point";

// one class, under another name
import Point as GeoPoint from "geometry/point";

// several classes; each can have its own alias
import Point, Line as Segment, Circle from "geometry/shapes";

// every global declaration in the module
import * from "geometry/point";
```

### Name conflicts
These rules apply to every kind of declaration: classes, enums, traits, aliases, functions and consts.
- A declaration in the module, or a name imported by name, takes precedence over a name from `import *`.
- Two by-name imports (including two names in the same list), or a by-name import and a declaration in the module, with the same name are a compile error. Use `as` to rename one.
- Two `import *` providing the same name are a compile error only where that name is used.

Modules may import each other in a cycle.

## The default library
The classes in builtin.md (`System`, `Math`, `List`, `Map`, `Error` and so on)
are imported automatically into every module.
A declaration in the module, or an explicit import, with the same name takes precedence over them.
