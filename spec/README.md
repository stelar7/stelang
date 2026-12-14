# stelang specification

| File | Contents |
|------|----------|
| [type.md](type.md) | primitive types, text and interpolation, numbers and conversions, truthiness, equality, arrays |
| [variables.md](variables.md) | typed, `val` and `const` declarations |
| [operators.md](operators.md) | operators, precedence, compound assignment, ternary, operator overloading |
| [control.md](control.md) | `if`, loops, `then`, `switch` |
| [functions.md](functions.md) | functions, variable arguments, visibility, lambdas, `Function` types |
| [classes.md](classes.md) | classes, constructors, generics and bounds, enums |
| [traits.md](traits.md) | traits, `impl`, built-in traits |
| [errors.md](errors.md) | `Result`, `Option`, `throws`, handlers, `try`, `catch`, `defer`, `assert`, panics |
| [modules.md](modules.md) | modules, exports and imports |
| [builtin.md](builtin.md) | the default library |
| [grammar.md](grammar.md) | the grammar in EBNF |

## Programs
A program is compiled from one module, its entry module, and the modules it imports.
Source files end in `.st7`.

The program starts at a `pure function main` in a class of the entry module.
There must be exactly one. It takes no parameters (use `System.args()` for the command line), and has one of these forms:
```
pure function main()                       // exits with code 0
pure function main(): i32                  // exits with the returned code
pure function main() throws E              // an error is printed, and the program exits with code 1
pure function main(): i32 throws E
```
A panic prints its message and a stack trace, and exits with a non-zero code (see errors.md).

## Example
Counts the words in the files given on the command line.
```
// wordcount.st7
import WordCounter, WordTally from "./counter";

class WordCount {
    pure function main(): i32 {
        val files = System.args();
        if (files.size() == 0) {
            System.error("usage: wordcount <file>...");
            return 2;
        }

        val counter = WordCounter();
        for (text: file : files) {
            counter.addFile(file) catch (NotFoundError: e) {
                System.error("no such file: {file}");
            } catch (e) {
                System.error("cannot read {file}: {e.message()}");
            };
        }

        for (WordTally: entry : counter.top(10)) {
            System.output("{entry.getCount()}\t{entry.getWord()}");
        }
        return 0;
    }
}
```
```
// counter.st7
global class WordCounter {
    Map<text, i32>: counts = Map.empty();

    global function addFile(text: path) throws IOError {
        // both opening the file and reading a line can fail; else handles both
        for (text: line : IO.parse(path).lines()) {
            for (text: word : line.toLowerCase().split(RegEx("[^a-z']+"))) {
                if (word.size() > 0) {
                    counts.put(word, counts.getOr(word, 0) + 1);
                }
            }
        } else (e) {
            throw e;
        }
    }

    global function top(i32: n): List<WordTally> {
        return counts.keys()
            .map(word -> WordTally(word, counts.getOr(word, 0)))
            .sort((a, b) -> b.getCount() <=> a.getCount())
            .sublist(0, Math.min(n, counts.size()));
    }
}

global class WordTally {
    text: word;
    i32: count;

    WordTally(text: word, i32: count) {
        this.word = word;
        this.count = count;
    }

    global function getWord(): text { return word; }
    global function getCount(): i32 { return count; }
}
```
