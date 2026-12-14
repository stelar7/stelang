# Projects

A project is a directory with a `project.toml` file at its root. It names the project, where its sources are,
and the other projects it depends on.
```toml
[project]
name = "wordcount"          # lowercase letters, digits and "-"
version = "1.2.0"           # major.minor.patch
source = "src"              # the source root (see modules.md); default "src"
entry = "main"              # the entry module, for programs (see README.md); omit for a library

[dependencies]
json = "2.1"                                          # from the package registry
geometry = { git = "https://example.com/geometry.git", version = "1.0" }
shared = { path = "../shared" }                        # another project on disk

[test-dependencies]
fixtures = { path = "../fixtures" }                    # only visible in test blocks
```

## Importing from a dependency
A module path that starts with a dependency's name and `:` is looked up in that dependency's source root:
```
import Parser from "json:parser";           // src/parser.st7 in the json project
import Point from "geometry:shapes/point";
```
- Paths without `:` are modules of the project itself.
- Only `global` classes, enums, traits, type aliases, functions and consts of a dependency can be imported, as for any module.
- A test dependency can be imported like any other, but its names can only be used inside `test` blocks.
- A project's own dependencies are not visible to the projects that depend on it, unless they list them too.

## Versions
Versions follow semantic versioning. A requirement `"2.1"` accepts `2.1.0` and any later `2.x.y`;
`"=2.1.4"` accepts only that version.
- When two dependencies need the same project, one version that satisfies both is chosen.
  If there is none, it is a build error.
- The chosen versions are written to `project.lock`, which should be kept with the sources.
  Later builds use the locked versions until a dependency is added, removed or updated.
