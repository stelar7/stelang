# stelang specification

| File | Contents |
|------|----------|
| [tour.md](tour.md) | a tour of the language: Advent of Code 2024, days 1 to 10 |
| [type.md](type.md) | primitive types, text, `Char`, numbers and conversions, truthiness, equality, tuples, arrays, slicing, unions, type aliases |
| [variables.md](variables.md) | typed, `val` and `const` declarations, compile-time values, `static assert` |
| [operators.md](operators.md) | operators, precedence, compound assignment, ternary, operator overloading |
| [control.md](control.md) | `if`, `is`, loops, labels, `then`, `switch`, patterns |
| [functions.md](functions.md) | functions, default and named arguments, variable arguments, `global` / `static` / `pure`, generators, lambdas, `Function` types and references |
| [classes.md](classes.md) | classes, constructors, properties, inheritance, data classes, generics, bounds and variance, enums, enums with data, nested classes |
| [traits.md](traits.md) | traits, `impl`, deriving, extending existing types, built-in traits |
| [errors.md](errors.md) | `Result`, `Option`, `throws`, handlers, `try`, `catch`, `defer`, `use`, `assert`, panics |
| [modules.md](modules.md) | modules, exports and imports |
| [concurrency.md](concurrency.md) | garbage collection, async/await, async generators, threads, channels |
| [ffi.md](ffi.md) | `extern` functions, `unsafe`, pointers and native memory |
| [testing.md](testing.md) | `test` blocks |
| [docs.md](docs.md) | doc comments and annotations |
| [project.md](project.md) | the project file, dependencies and versions |
| [style.md](style.md) | naming, formatting and file layout |
| [builtin.md](builtin.md) | the default library |
| [grammar.md](grammar.md) | the grammar in EBNF |

Examples are fragments: statements belong inside a function, and functions inside a class or module.
Examples that declare the same name twice in a row show alternatives; each line stands on its own.

## Programs
A program is compiled from one module, its entry module, and the modules it imports.
Source files end in `.st7`.

The program starts at a function `main` of the entry module: a module function, or a `static function main` in one of its classes.
There must be exactly one, or one marked `@main` (see docs.md). It takes no parameters (use `System.args()` for the command line), and has one of these forms (with `static` in a class):
```
function main()                     // exits with code 0
function main(): Int32                // exits with the returned code
function main() throws E            // an error is printed, and the program exits with code 1
function main(): Int32 throws E
```
Any of these can also be `async` (see concurrency.md).
A panic prints its message and a stack trace, and exits with a non-zero code (see errors.md).

## Example
Counts the words in the files given on the command line.
```
// word_count.st7
import WordCounter, WordTally from "./word_counter";

class WordCount {
    static function main(): Int32 {
        val files = System.args();
        if (files.size() == 0) {
            System.error("usage: wordcount <file>...");
            return 2;
        }

        val counter = WordCounter();
        for (Text: file : files) {
            counter.addFile(file) catch (NotFoundError: e) {
                System.error("no such file: {file}");
            } catch (e) {
                System.error("cannot read {file}: {e.message()}");
            };
        }

        for (WordTally: entry : counter.top(10)) {
            System.output("{entry.count}\t{entry.word}");
        }
        return 0;
    }
}
```
```
// word_counter.st7
global class WordCounter {
    Map<Text, Int32>: counts = Map.empty();

    global function addFile(Text: path) throws IOError {
        // both opening the file and reading a line can fail; else handles both
        for (Text: line : Io.parse(path).lines()) {
            for (Text: word : line.toLowerCase().split(RegEx("[^a-z']+"))) {
                if (word.size() > 0) {
                    counts.put(word, counts.getOr(word, 0) + 1);
                }
            }
        } else (e) {
            throw e;
        }
    }

    global function top(Int32: n): List<WordTally> {
        return counts.keys().asList()
            .map(word -> WordTally(word, counts.getOr(word, 0)))
            .sort((a, b) -> b.count <=> a.count)
            .sublist(0, Math.min(n, counts.size()));
    }
}

global class WordTally {
    global Text: word { get; }
    global Int32: count { get; }

    WordTally(Text: word, Int32: count) {
        this.word = word;
        this.count = count;
    }
}
```
