# A tour of stelang

This tour solves the first five puzzles of [Advent of Code 2024](https://adventofcode.com/2024) in stelang.
Each section sums up the puzzle in a few words, shows a full solution, and points to the reference files
for the features it uses. The puzzle texts and inputs are on the Advent of Code site; each player gets their own input.

Every solution is its own program. It reads the input file named on the command line, and prints both answers.

## Reading the input
All five days start the same way, so the shared code lives in one module:
```
// aoc/input.st7
global class Input {
    /// The whole input file, named by the first command-line argument (default "input.txt").
    global static function content(): text throws IOError {
        val path = System.args().get(0) catch "input.txt";
        return (try Io.parse(path).read()).trim();
    }

    /// The input, one line at a time.
    global static function lines(): text[] throws IOError {
        return (try content()).lines();
    }

    /// The whole numbers in a line, split by the given separator (spaces by default).
    global static function numbers(text: line, RegEx: separator = RegEx(" +")): List<i64> throws ParseError {
        val result = List.empty<i64>();
        for (text: part : line.split(separator)) {
            result.add(try part.parseInt());
        }
        return result;
    }
}
```
- `global` makes the class and its functions usable from the day modules (see [modules.md](modules.md)).
- `throws IOError` is shorthand for a `Result` return type, and `try` passes an error on to the caller
  (see [errors.md](errors.md)). `catch "input.txt"` gives a fallback when there is no argument.
- `separator` has a default value, so callers can leave it out (see [functions.md](functions.md)).
- Each function is one sentence of `///` documentation (see [docs.md](docs.md)).

## Day 1: two lists
The input is two columns of numbers. **Part 1:** sort both columns, pair them up in order,
and add up the distances between each pair. **Part 2:** for each number in the left column,
multiply it by how often it appears in the right column, and add those up.
```
// day01.st7
import Input from "aoc/input";

class Day01 {
    static function solve(text[]: lines): (i64, i64) throws ParseError {
        val left = List.empty<i64>();
        val right = List.empty<i64>();
        for (text: line : lines) {
            val pair = try Input.numbers(line);
            left.add(pair[0]);
            right.add(pair[1]);
        }

        i64: distance = 0;
        for ((i64: a, i64: b) : left.sort().zip(right.sort())) {
            distance += Math.abs(a - b);
        }

        val counts = Map.empty<i64, i64>();
        for (i64: n : right) {
            counts.put(n, counts.getOr(n, 0) + 1);
        }
        i64: similarity = 0;
        for (i64: n : left) {
            similarity += n * counts.getOr(n, 0);
        }

        return (distance, similarity);
    }

    static function main() throws IOError, ParseError {
        val (part1, part2) = try solve(try Input.lines());
        System.output("part 1: {part1}");
        System.output("part 2: {part2}");
    }
}

test "a small made-up input" {
    val (part1, part2) = try Day01.solve(["3 4", "1 3", "2 5"]);
    assert(part1 == 6);       // |1 - 3| + |2 - 4| + |3 - 5|
    assert(part2 == 3);       // only 3 appears on the right, once
}
```
- `zip` pairs two `Iterable`s, and the loop takes each `(a, b)` tuple apart (see [traits.md](traits.md#iterable), [type.md](type.md#destructuring)).
- `solve` returns a tuple of both answers, and `val (part1, part2)` unpacks it.
- `Map.getOr` gives a default for a missing key; `Map.get` would give an `Option` (see [builtin.md](builtin.md#mapk-v)).
- The `0` literals are `i32`, and convert to `i64` because every `i32` fits (see [type.md](type.md#conversions)).
- `test` blocks sit next to the code and can use the module's private classes (see [testing.md](testing.md)).

## Day 2: safe reports
Each line is a report: a list of levels. A report is **safe** if the levels only go up or only go down,
and each step changes by 1 to 3. **Part 1:** count the safe reports. **Part 2:** also count a report as safe
if removing any one level makes it safe.
```
// day02.st7
import Input from "aoc/input";

class Day02 {
    static pure function isSafe(i64[]: levels): bool {
        val direction = Math.sign(levels[1] - levels[0]);
        if (direction == 0) return false;
        for (i32: i = 1; i < levels.size(); i++) {
            val step = levels[i] - levels[i - 1];
            if (Math.sign(step) != direction || Math.abs(step) > 3) return false;
        }
        return true;
    }

    /// Every copy of levels with one level left out.
    static generate function withOneRemoved(i64[]: levels): i64[] {
        for (i32: i : ..(levels.size() - 1)) {
            val copy = levels.asList();
            copy.remove(i);
            yield copy.asArray();
        }
    }

    static function main() throws IOError, ParseError {
        val reports = List.empty<i64[]>();
        for (text: line : try Input.lines()) {
            reports.add((try Input.numbers(line)).asArray());
        }

        val part1 = reports.filter(isSafe).size();
        val part2 = reports.filter(r -> isSafe(r) || withOneRemoved(r).any(isSafe)).size();
        System.output("part 1: {part1}");
        System.output("part 2: {part2}");
    }
}
```
- `pure` promises `isSafe` has no side effects; the compiler checks it (see [functions.md](functions.md#pure)).
- `withOneRemoved` is a generator: it makes each copy only when `any` asks for the next one, and `any` stops at the first safe copy
  (see [functions.md](functions.md#generators)).
- `filter(isSafe)` and `any(isSafe)` pass the function itself, without a lambda (see [functions.md](functions.md#function-references)).
- `..(levels.size() - 1)` is the range of indexes, from 0, with both ends included (see [type.md](type.md#arrays)).

## Day 3: corrupted memory
The input is noisy text containing instructions like `mul(2,4)`. **Part 1:** add up the products of every valid `mul(a,b)`,
where `a` and `b` have 1 to 3 digits. **Part 2:** `do()` and `don't()` turn later `mul`s on and off; add up only the enabled ones.
```
// day03.st7
import Input from "aoc/input";

enum Instruction {
    Mul(i64: a, i64: b),
    Do,
    Dont;
}

class Day03 {
    const PATTERN = RegEx("""mul\((\d{{1,3}}),(\d{{1,3}})\)|do\(\)|don't\(\)""");

    static function parse(text: memory): List<Instruction> throws ParseError {
        val program = List.empty<Instruction>();
        for (Match: m : PATTERN.findAll(memory)) {
            program.add(switch (m.text()) {
                case "do()":    { yield Instruction.Do; }
                case "don't()": { yield Instruction.Dont; }
                default:        { yield Instruction.Mul(try m.groups()[0].parseInt(), try m.groups()[1].parseInt()); }
            });
        }
        return program;
    }

    static pure function run(List<Instruction>: program, bool: conditionals = false): i64 {
        i64: sum = 0;
        bool: enabled = true;
        for (Instruction: instruction : program) {
            switch (instruction) {
                case Instruction.Mul(val a, val b): { if (enabled) sum += a * b; }
                case Instruction.Do:                { enabled = true; }
                case Instruction.Dont:              { enabled = !conditionals; }
            }
        }
        return sum;
    }

    static function main() throws IOError, ParseError {
        val program = try parse(try Input.content());
        System.output("part 1: {run(program)}");
        System.output("part 2: {run(program, conditionals: true)}");
    }
}
```
- `Instruction` is an enum with data: `Mul` carries two numbers, and the `switch` takes them apart with `val a, val b`
  (see [classes.md](classes.md#enums-with-data), [control.md](control.md#patterns)).
  The switch covers every value, so it needs no `default`.
- `PATTERN` is a `const`, so the compiler builds and checks the regular expression (see [variables.md](variables.md#compile-time-values)).
  It is written as raw text (`"""..."""`), so `\(` needs no escaping, but `{` still starts interpolation: `{{1,3}}` is the literal `{1,3}`
  (see [type.md](type.md)).
- A `switch` is an expression here: each case gives its value with `yield` (see [control.md](control.md#switch-as-an-expression)).
- `run(program, conditionals: true)` names the argument, so the call says what `true` means (see [functions.md](functions.md)).

## Day 4: word search
The input is a grid of letters. **Part 1:** count every `XMAS` in the grid: across, down, diagonal and backwards.
**Part 2:** count every `X` made of two diagonal `MAS`es (either way round) crossing at their `A`.
```
// day04.st7
import Input from "aoc/input";

data class Step(i32: dx, i32: dy);

class Grid {
    text[]: rows { get; }
    global i32: width { get; }
    global i32: height { get; }

    Grid(text[]: rows) {
        this.rows = rows;
        width = rows[0].size();
        height = rows.size();
    }

    /// The letter at (x, y), or empty outside the grid.
    global function at(i32: x, i32: y): Option<char> {
        if (x < 0 || x >= width || y < 0 || y >= height) return Option.empty();
        return Option.of(rows[y][x]);
    }
}

class Day04 {
    const DIRECTIONS = [Step(1, 0), Step(-1, 0), Step(0, 1), Step(0, -1),
                        Step(1, 1), Step(1, -1), Step(-1, 1), Step(-1, -1)];

    static function spells(Grid: grid, text: word, i32: x, i32: y, Step: step): bool {
        for ((i32: i, char: c) : word.enumerate()) {
            if (grid.at(x + step.dx * i, y + step.dy * i) != Option.of(c)) return false;
        }
        return true;
    }

    static function isCross(Grid: grid, i32: x, i32: y): bool {
        if (grid.at(x, y) != Option.of('A')) return false;
        val down = text.of(grid.at(x - 1, y - 1) catch '.', grid.at(x + 1, y + 1) catch '.');
        val up = text.of(grid.at(x - 1, y + 1) catch '.', grid.at(x + 1, y - 1) catch '.');
        return down is ("MS" | "SM") && up is ("MS" | "SM");
    }

    static function main() throws IOError {
        val grid = Grid(try Input.lines());
        i64: words = 0;
        i32: crosses = 0;
        for (i32: y : ..(grid.height - 1)) {
            for (i32: x : ..(grid.width - 1)) {
                words += DIRECTIONS.filter(step -> spells(grid, "XMAS", x, y, step)).count();
                if (isCross(grid, x, y)) crosses++;
            }
        }
        System.output("part 1: {words}");
        System.output("part 2: {crosses}");
    }
}
```
- `Step` is a data class: one line gives a constructor, read-only properties, `==` and `toText()` (see [classes.md](classes.md#data-classes)).
  Data class instances can be consts, so `DIRECTIONS` is built by the compiler.
- `rows` is a property with only `get;` and no `global`: a private, read-only field (see [classes.md](classes.md#read-only-fields)).
- `rows[y][x]` is a `char`, and `'A'` is a char literal (see [type.md](type.md#char)).
  Iterating a text gives its `char`s, and `enumerate()` adds their indexes.
- `at` returns an `Option` instead of a sentinel value; `catch '.'` gives a fallback for an empty one (see [errors.md](errors.md)).
- `down is ("MS" | "SM")` tests a pattern with two alternatives (see [control.md](control.md#is)).

## Day 5: print queue
The input has two parts, separated by a blank line: rules like `47|53` (page 47 must come before page 53),
then updates: lists of pages like `75,47,61,53,29`. **Part 1:** add up the middle page of every update that follows the rules.
**Part 2:** put each update that breaks the rules in the right order, and add up their middle pages.
```
// day05.st7
import Input from "aoc/input";

class Day05 {
    static function main() throws IOError, ParseError {
        val (rulesText, updatesText) = split(try Input.content());

        val rules = Set.empty<(i64, i64)>();
        for (text: line : rulesText.lines()) {
            val pages = try Input.numbers(line, RegEx("\\|"));
            rules.add((pages[0], pages[1]));
        }
        val order = (i64: a, i64: b) -> rules.contains((a, b)) ? -1 : rules.contains((b, a)) ? 1 : 0;

        i64: part1 = 0;
        i64: part2 = 0;
        for (text: line : updatesText.lines()) {
            val pages = try Input.numbers(line, RegEx(","));
            val sorted = pages.sort(order);
            val middle = sorted[sorted.size() / 2];
            if (sorted == pages) {
                part1 += middle;
            } else {
                part2 += middle;
            }
        }
        System.output("part 1: {part1}");
        System.output("part 2: {part2}");
    }

    /// The text before and after the first blank line.
    static function split(text: input): (text, text) {
        val parts = input.split(RegEx("\\r?\\n\\r?\\n"));
        return (parts[0], parts[1]);
    }
}
```
- The rules go in a `Set` of tuples: tuples are `Hashable` and `Equatable` already (see [traits.md](traits.md#built-in-traits)).
- `order` is a lambda; its type is inferred as `Function<i64, i64, i32>`, and `sort` uses it as the comparator.
  It reads `rules` from the enclosing function (see [functions.md](functions.md#capture)).
- `sorted == pages` compares two lists element by element (see [type.md](type.md#equality)).
- The ternaries nest to the right: `c1 ? -1 : c2 ? 1 : 0` (see [operators.md](operators.md#ternary)).
- `"\\|"` is a backslash and a bar in normal text: escapes are processed, unlike in raw text (see Day 3).

## Where next
- [README.md](README.md) lists every reference file.
- [errors.md](errors.md) covers what `try` and `catch` did here, and much more.
- [concurrency.md](concurrency.md) shows how to solve several days at once with `async` and `Task.all`.
