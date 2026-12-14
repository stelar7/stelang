# Modules and imports

## Modules
Every source file is a module. A module can contain any number of classes, enums, traits, type aliases, `impl`s and `test` blocks.

A module is named by its path, with `/` as the separator and without the `.st7` extension:
- `"geometry/point"` is `geometry/point.st7`, relative to the source root
- `"./point"` and `"../util/text"` are relative to the importing file
- `"json:parser"` is the module `parser` of the dependency `json` (see project.md)

## Exports
Only classes, enums, traits and type aliases marked `global` can be imported by other modules.
An `impl` applies wherever both its trait and its type are visible (see traits.md); it is not imported by name.
Classes without `global` are private to their module, but visible to every class in it.
```
// geometry/point.st7
global data class Point(i32: x, i32: y);

class PointCache {      // only usable inside geometry/point.st7
}
```
Members of an imported class still follow the function rules in functions.md:
only `global` functions and properties can be used from outside the class.

## Imports
Imports come first in a file, before any class. An import names one or more classes, enums, traits or type aliases, or `*`.
```
// one class
import Point from "geometry/point";

// one class, under another name
import Point as GeoPoint from "geometry/point";

// several classes; each can have its own alias
import Point, Line as Segment, Circle from "geometry/shapes";

// every global class, enum, trait and type alias in the module
import * from "geometry/point";
```

### Name conflicts
- A class declared in the module, or imported by name, takes precedence over a name from `import *`.
- Two by-name imports (including two names in the same list), or a by-name import and a class in the module, with the same name are a compile error. Use `as` to rename one.
- Two `import *` providing the same name are a compile error only where that name is used.

Modules may import each other in a cycle.

## The default library
The classes in builtin.md (`System`, `Math`, `List`, `Map`, `Error` and so on)
are imported automatically into every module.
A class declared in the module, or an explicit import, with the same name takes precedence over them.
