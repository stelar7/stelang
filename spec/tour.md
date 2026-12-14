# A tour of stelang

This tour solves the first ten puzzles of [Advent of Code 2024](https://adventofcode.com/2024) in stelang.
Each section sums up the puzzle in a few words, shows a full solution, and points to the reference files
for the features it uses. The puzzle texts and inputs are on the Advent of Code site; each player gets their own input.

Every solution is its own program. It reads the input file named on the command line, and prints both answers.

## Reading the input
Every day starts the same way, so the shared code lives in one module:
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
- The `0` literals are `i64`s: an integer literal takes the type its context expects (see [type.md](type.md#integers)).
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

## A shared grid
Days 6, 8 and 10 are grid puzzles too, so Day 4's grid grows into a module of its own,
with a `Point` that has operators:
```
// aoc/grid.st7
global data class Point(i32: x, i32: y) {
    global const UP = Point(0, -1);
    global const NEIGHBOURS = [Point(0, -1), Point(1, 0), Point(0, 1), Point(-1, 0)];

    operator + (Point: a, Point: b): Point { return Point(a.x + b.x, a.y + b.y); }
    operator - (Point: a, Point: b): Point { return Point(a.x - b.x, a.y - b.y); }

    /// The direction a quarter turn clockwise from this one (y grows downwards).
    global function turnRight(): Point { return Point(-y, x); }
}

global class Grid {
    char[][]: cells { get; }
    global i32: width { get; }
    global i32: height { get; }

    Grid(text[]: rows) {
        cells = rows.asList().map(row -> row.chars()).asArray();
        width = rows[0].size();
        height = rows.size();
    }

    global function contains(Point: p): bool {
        return p.x >= 0 && p.x < width && p.y >= 0 && p.y < height;
    }

    /// The cell at p; panics outside the grid, like an array.
    operator [] (Grid: grid, Point: p): char { return grid.cells[p.y][p.x]; }
    operator []= (Grid: grid, Point: p, char: c) { grid.cells[p.y][p.x] = c; }

    /// The cell at p, or empty outside the grid.
    global function at(Point: p): Option<char> {
        return contains(p) ? Option.of(this[p]) : Option.empty();
    }

    /// Every point of the grid, row by row.
    global generate function points(): Point {
        for (i32: y : ..(height - 1)) {
            for (i32: x : ..(width - 1)) {
                yield Point(x, y);
            }
        }
    }

    global function find(char: c): List<Point> {
        return points().filter(p -> this[p] == c).asList();
    }
}
```
- `Point` is a data class with operators: `a + b` calls `operator +` (see [operators.md](operators.md#operator-overloading)).
  Its consts are data class instances, built by the compiler.
- `grid[p]` and `grid[p] = c` are index operators (see [operators.md](operators.md#index-operators)).
- `points()` is a generator method, and `filter` works on it lazily.

## Day 6: the guard's walk
The input is a map with obstacles (`#`) and a guard (`^`) facing up. The guard walks forward, and turns right
whenever an obstacle is straight ahead. **Part 1:** count the cells the guard visits before leaving the map.
**Part 2:** count the cells where one new obstacle would trap the guard in a loop.
```
// day06.st7
import Grid, Point from "aoc/grid";
import Input from "aoc/input";

class Day06 {
    /// The cells the guard visits, or empty if the guard walks in a loop.
    static function walk(Grid: grid, Point: start): Option<Set<Point>> {
        val seen = Set.empty<(Point, Point)>();
        Point: position = start;
        Point: direction = Point.UP;
        while (grid.contains(position)) {
            if (!seen.add((position, direction))) return Option.empty();   // here before, facing the same way
            val ahead = position + direction;
            if (grid.at(ahead) == Option.of('#')) {
                direction = direction.turnRight();
            } else {
                position = ahead;
            }
        }
        return Option.of(seen.map(step -> step.0));
    }

    static function main() throws IOError {
        val grid = Grid(try Input.lines());
        val start = assert grid.find('^').first();
        val path = assert walk(grid, start);

        i32: loops = 0;
        for (Point: p : path) {
            if (p == start) continue;
            grid[p] = '#';                              // try an obstacle here...
            if (walk(grid, start).isEmpty()) loops++;
            grid[p] = '.';                              // ...and take it away again
        }
        System.output("part 1: {path.size()}");
        System.output("part 2: {loops}");
    }
}
```
- `walk` returns an `Option` for "no answer": the guard loops. `assert` unwraps one that must have a value,
  and panics otherwise (see [errors.md](errors.md#assert)).
- `seen.add` returns `false` for a value already in the set, which is how a loop is found.
- `step.0` is the first element of a tuple. `Set.map` needs `Point` to be `Hashable`, which a data class is.
- Only cells on the original path can change it, so part 2 tries just those.

## Day 7: bridge repair
Each line is a target and some numbers: `190: 10 19`. **Part 1:** add up the targets that can be made by putting
`+` or `*` between the numbers, worked out left to right. **Part 2:** also allow `||`, which joins two numbers' digits (`12 || 345` is `12345`).
```
// day07.st7
import Input from "aoc/input";

data class Equation(i64: target, i64[]: numbers);

class Day07 {
    static pure function solvable(Equation: e, bool: concat = false): bool {
        return reach(e, 1, e.numbers[0], concat);
    }

    static pure function reach(Equation: e, i32: next, i64: value, bool: concat): bool {
        if (value > e.target) return false;             // values never shrink
        if (next == e.numbers.size()) return value == e.target;
        val n = e.numbers[next];
        return reach(e, next + 1, value + n, concat)
            || reach(e, next + 1, value * n, concat)
            || concat && reach(e, next + 1, join(value, n), concat);
    }

    static pure function join(i64: a, i64: b): i64 {
        i64: shift = 10;
        while (shift <= b) shift *= 10;
        return a * shift + b;
    }

    static async function main() throws IOError, ParseError {
        val equations = List.empty<Equation>();
        for (text: line : try Input.lines()) {
            val parts = line.split(RegEx(": "));
            equations.add(Equation(try parts[0].parseInt(), (try Input.numbers(parts[1])).asArray()));
        }

        val part1 = equations.filter(e -> solvable(e)).map(e -> e.target).reduce(0i64, (sum, t) -> sum + t);

        // part 2 is slower: check every equation on the thread pool at once
        val checks = equations.map(e -> Task.spawn(() -> solvable(e, concat: true) ? e.target : 0i64));
        val part2 = (await Task.all(checks)).reduce(0i64, (sum, t) -> sum + t);

        System.output("part 1: {part1}");
        System.output("part 2: {part2}");
    }
}
```
- `main` is `async`, so it can `await` (see [concurrency.md](concurrency.md)).
- `Task.spawn` runs each check on a thread pool. What its lambda captures must be `Sendable`: `Equation` is a data class of numbers
  and an array, which is copied for the task (see [concurrency.md](concurrency.md#sharing)).
- `Task.all` waits for all the checks, and gives their results in order.
- `solvable(e)` uses the default `concat = false`; `filter(e -> solvable(e))` needs a lambda, since a reference to `solvable`
  would take both parameters (see [functions.md](functions.md#function-references)).
- `0i64` is an `i64` literal, so `reduce` adds `i64`s.

## Day 8: antennas
The map has antennas, each marked with a letter or digit for its frequency. **Part 1:** for every pair of antennas with the same frequency,
the points in line with both, twice as far from one as from the other, are antinodes; count the distinct antinodes on the map.
**Part 2:** every point in line with a pair, at any whole multiple of their distance, is an antinode, including the antennas themselves.
```
// day08.st7
import Grid, Point from "aoc/grid";
import Input from "aoc/input";

class Day08 {
    static function antinodes(Grid: grid, Map<char, List<Point>>: antennas, bool: harmonics): i32 {
        val found = Set.empty<Point>();
        for ((_, List<Point>: group) : antennas) {
            for (Point: a : group) {
                for (Point: b : group) {
                    if (a == b) continue;
                    val step = a - b;
                    if (harmonics) {
                        Point: p = a;
                        while (grid.contains(p)) {
                            found.add(p);
                            p += step;
                        }
                    } else if (grid.contains(a + step)) {
                        found.add(a + step);
                    }
                }
            }
        }
        return found.size();
    }

    static function main() throws IOError {
        val grid = Grid(try Input.lines());
        val antennas = Map.empty<char, List<Point>>();
        for (Point: p : grid.points()) {
            val frequency = grid[p];
            if (frequency == '.') continue;
            antennas.putIfAbsent(frequency, List.empty());
            (assert antennas.get(frequency)).add(p);
        }
        System.output("part 1: {antinodes(grid, antennas, harmonics: false)}");
        System.output("part 2: {antinodes(grid, antennas, harmonics: true)}");
    }
}
```
- A `Map` is `Iterable` as `(key, value)` tuples; `_` skips the key (see [type.md](type.md#destructuring)).
- `p += step` uses `Point`'s `operator +` (see [operators.md](operators.md#operator-overloading)).
- `char` is `Hashable`, so it can be a map key.

## Day 9: disk fragmenter
The input is one line of digits that alternate between a file's length and a gap's length; files are numbered from 0.
**Part 1:** move single blocks from the end of the disk into the leftmost gaps until there are no gaps between files,
then add up each block's position times its file number. **Part 2:** move whole files instead, highest number first,
each into the leftmost gap before it that is big enough, and compute the same checksum.
```
// day09.st7
import Input from "aoc/input";

data class Span(i32: start, i32: length);

class Day09 {
    /// One entry per block: the file number, or empty for free space.
    static function expand(text: map): List<Option<i32>> {
        val blocks = List.empty<Option<i32>>();
        for ((i32: i, char: c) : map.enumerate()) {
            val content = i % 2 == 0 ? Option.of(i / 2) : Option.empty();
            for (i32: n = 0; n < assert c.digitValue(); n++) {
                blocks.add(content);
            }
        }
        return blocks;
    }

    static function moveBlocks(List<Option<i32>>: disk): List<Option<i32>> {
        val blocks = disk[0..];                         // a copy
        i32: left = 0;
        i32: right = blocks.size() - 1;
        while (left < right) {
            if (blocks[left].isPresent()) {
                left++;
            } else if (blocks[right].isEmpty()) {
                right--;
            } else {
                blocks[left] = blocks[right];
                blocks[right] = Option.empty();
            }
        }
        return blocks;
    }

    static function moveFiles(text: map): List<Span> {
        val files = List.empty<Span>();                 // index = file number
        val gaps = List.empty<Span>();
        i32: position = 0;
        for ((i32: i, char: c) : map.enumerate()) {
            val length = assert c.digitValue();
            if (i % 2 == 0) files.add(Span(position, length)); else gaps.add(Span(position, length));
            position += length;
        }

        for (i32: id = files.size() - 1; id >= 0; id--) {
            val file = files[id];
            for (i32: g = 0; g < gaps.size(); g++) {
                val gap = gaps[g];
                if (gap.start >= file.start) break;
                if (gap.length >= file.length) {
                    files[id] = file.with(start: gap.start);
                    gaps[g] = Span(gap.start + file.length, gap.length - file.length);
                    break;
                }
            }
        }
        return files;
    }

    static function main() throws IOError {
        val map = try Input.content();

        i64: part1 = 0;
        for ((i32: position, Option<i32>: block) : moveBlocks(expand(map)).enumerate()) {
            if (block as id) part1 += i64(position) * id;
        }

        i64: part2 = 0;
        for ((i32: id, Span: file) : moveFiles(map).enumerate()) {
            for (i32: k = 0; k < file.length; k++) {
                part2 += i64(file.start + k) * id;
            }
        }
        System.output("part 1: {part1}");
        System.output("part 2: {part2}");
    }
}
```
- Free space is an empty `Option`, not a made-up number like -1 (see [errors.md](errors.md#option)).
  `if (block as id)` runs only for a block that holds a file.
- `disk[0..]` slices the whole list: a copy, so `moveBlocks` does not change its argument (see [type.md](type.md#slicing)).
- `file.with(start: gap.start)` copies a data class with one field changed (see [classes.md](classes.md#data-classes)).
- `i64(position)` widens before multiplying, so the product cannot overflow an `i32`; an overflow would panic (see [operators.md](operators.md#arithmetic)).

## Day 10: hiking trails
The map is a grid of heights from 0 to 9. A trail starts at a 0 and climbs by exactly 1 at each step up, down, left or right, ending at a 9.
**Part 1:** for each 0, count the 9s it can reach, and add those up. **Part 2:** for each 0, count the distinct trails from it instead.
```
// day10.st7
import Grid, Point from "aoc/grid";
import Input from "aoc/input";

class Day10 {
    /// The 9s reachable from p: one entry per trail, so a 9 can appear more than once.
    static function trailEnds(Grid: grid, Point: p): List<Point> {
        val height = assert grid[p].digitValue();
        if (height == 9) return List.of(p);

        val ends = List.empty<Point>();
        for (Point: step : Point.NEIGHBOURS) {
            val next = p + step;
            if (grid.contains(next) && grid[next].digitValue() == Option.of(height + 1)) {
                ends.addAll(trailEnds(grid, next));
            }
        }
        return ends;
    }

    static function main() throws IOError {
        val grid = Grid(try Input.lines());
        i32: score = 0;
        i32: rating = 0;
        for (Point: start : grid.find('0')) {
            val ends = trailEnds(grid, start);
            score += ends.distinct().size();
            rating += ends.size();
        }
        System.output("part 1: {score}");
        System.output("part 2: {rating}");
    }
}
```
- One recursive function answers both parts: the distinct ends give the score, and all of them the rating.
- `c.digitValue()` gives an `Option<i32>`, and `==` compares two `Option`s (see [builtin.md](builtin.md#char)).
- `&&` stops early, so `grid[next]` is only read inside the grid.

## Where next
- [README.md](README.md) lists every reference file.
- [errors.md](errors.md) covers what `try` and `catch` did here, and much more.
- [concurrency.md](concurrency.md) covers `async`, threads and channels, which Day 7 used to check equations in parallel.
