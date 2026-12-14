# A tour of stelang

This tour solves the first ten puzzles of [Advent of Code 2024](https://adventofcode.com/2024) in stelang.
Each section sums up the puzzle in a few words, shows a full solution, and points to the reference files
for the features it uses. The puzzle texts and inputs are on the Advent of Code site; each player gets their own input.

Every solution is its own program. It reads the input file named on the command line, and prints both answers.

## Reading the input
Every day starts the same way, so the shared code lives in one module:
```
// aoc/input.st7

/// The whole input file, named by the first command-line argument (default "input.txt").
global function input(): Text throws IOError {
    val path = System.args().get(0) catch "input.txt";
    return try Io.parse(path).read().trim();
}

/// The input, one line at a time.
global function inputLines(): Text[] throws IOError {
    return try input().lines();
}
```
- Functions can live directly in a module; `global` lets other modules import them (see [modules.md](modules.md)).
- `throws IOError` is shorthand for a `Result` return type (see [errors.md](errors.md)).
  `try` unwraps every `Result` in the chain after it, and passes an error on to the caller:
  `try Io.parse(path).read().trim()` unwraps `read()`, then trims the text.
- `System.args().get(0)` is an `Option`; `catch "input.txt"` gives a fallback when there is no argument.
- Each function has one sentence of `///` documentation (see [docs.md](docs.md)).

## Day 1: two lists
The input is two columns of numbers. **Part 1:** sort both columns, pair them up in order,
and add up the distances between each pair. **Part 2:** for each number in the left column,
multiply it by how often it appears in the right column, and add those up.
```
// day01.st7
import inputLines from "aoc/input";

function solve(Text[]: lines): (Int64, Int64) {
    val left = List.empty<Int64>();
    val right = List.empty<Int64>();
    for (val line : lines) {
        val pair = line.ints();
        left.add(pair[0]);
        right.add(pair[1]);
    }

    val distance = left.sort().zip(right.sort()).map(((a, b)) -> Math.abs(a - b)).sum();
    val counts = right.countBy(n -> n);
    val similarity = left.map(n -> n * counts.getOr(n, 0)).sum();
    return (distance, similarity);
}

function main() throws IOError {
    val (part1, part2) = solve(try inputLines());
    System.output("part 1: {part1}");
    System.output("part 2: {part2}");
}

test "a small made-up input" {
    val (part1, part2) = solve(["3 4", "1 3", "2 5"]);
    assert(part1 == 6);       // |1 - 3| + |2 - 4| + |3 - 5|
    assert(part2 == 3);       // only 3 appears on the right, once
}
```
- `line.ints()` finds every number in a line, whatever separates them (see [builtin.md](builtin.md#text)).
- `zip` pairs two `Iterable`s, and `((a, b)) -> ...` is a lambda that takes each pair apart
  (see [traits.md](traits.md#iterable), [functions.md](functions.md#lambdas)).
- `sum()` and `countBy()` work on every `Iterable`: `countBy(n -> n)` maps each number to how often it appears.
- `solve` returns a tuple of both answers, and `val (part1, part2)` unpacks it (see [type.md](type.md#destructuring)).
- `test` blocks sit next to the code and can use the module's private functions (see [testing.md](testing.md)).

## Day 2: safe reports
Each line is a report: a list of levels. A report is **safe** if the levels only go up or only go down,
and each step changes by 1 to 3. **Part 1:** count the safe reports. **Part 2:** also count a report as safe
if removing any one level makes it safe.
```
// day02.st7
import inputLines from "aoc/input";

pure function isSafe(Int64[]: levels): Bool {
    val direction = Math.sign(levels[1] - levels[0]);
    if (direction == 0) return false;
    for (val i : 1..<levels.size()) {
        val step = levels[i] - levels[i - 1];
        if (Math.sign(step) != direction || Math.abs(step) > 3) return false;
    }
    return true;
}

/// Every copy of levels with one level left out.
generate function withOneRemoved(Int64[]: levels): Int64[] {
    for (val i : levels.indices()) {
        val copy = levels.asList();
        copy.remove(i);
        yield copy.asArray();
    }
}

function main() throws IOError {
    val reports = try inputLines().asList().map(line -> line.ints().asArray());
    System.output("part 1: {reports.count(isSafe)}");
    System.output("part 2: {reports.count(r -> isSafe(r) || withOneRemoved(r).any(isSafe))}");
}
```
- `pure` promises `isSafe` has no side effects; the compiler checks it (see [functions.md](functions.md#pure)).
- `1..<levels.size()` leaves out its end, and `indices()` gives every index of an array (see [type.md](type.md#arrays)).
- `withOneRemoved` is a generator: it makes each copy only when `any` asks for the next one, and `any` stops at the first safe copy
  (see [functions.md](functions.md#generators)).
- `count(isSafe)` and `any(isSafe)` pass the function itself, without a lambda (see [functions.md](functions.md#function-references)).

## Day 3: corrupted memory
The input is noisy text containing instructions like `mul(2,4)`. **Part 1:** add up the products of every valid `mul(a,b)`,
where `a` and `b` have 1 to 3 digits. **Part 2:** `do()` and `don't()` turn later `mul`s on and off; add up only the enabled ones.
```
// day03.st7
import input from "aoc/input";

enum Instruction {
    Mul(Int64: a, Int64: b),
    Do,
    Dont;
}

const PATTERN = RegEx("""mul\(\d{{1,3}},\d{{1,3}}\)|do\(\)|don't\(\)""");

function parse(Text: memory): List<Instruction> {
    return PATTERN.findAll(memory).map(m -> switch (m.text()) {
        case "do()":    { yield Instruction.Do; }
        case "don't()": { yield Instruction.Dont; }
        default: {
            val n = m.text().ints();
            yield Instruction.Mul(n[0], n[1]);
        }
    });
}

pure function run(List<Instruction>: program, Bool: conditionals = false): Int64 {
    Int64: sum = 0;
    Bool: enabled = true;
    for (val instruction : program) {
        switch (instruction) {
            case Instruction.Mul(val a, val b): { if (enabled) sum += a * b; }
            case Instruction.Do:                { enabled = true; }
            case Instruction.Dont:              { enabled = !conditionals; }
        }
    }
    return sum;
}

function main() throws IOError {
    val program = parse(try input());
    System.output("part 1: {run(program)}");
    System.output("part 2: {run(program, conditionals: true)}");
}
```
- `Instruction` is an enum with data: `Mul` carries two numbers, and the `switch` takes them apart with `val a, val b`
  (see [classes.md](classes.md#enums-with-data), [control.md](control.md#patterns)).
  The switch covers every value, so it needs no `default`.
- `PATTERN` is a module `const`, so the compiler builds and checks the regular expression (see [variables.md](variables.md#compile-time-values)).
  It is raw text (`"""..."""`), so `\(` needs no escaping, but `{` still starts interpolation: `{{1,3}}` is the literal `{1,3}`.
- A `switch` is an expression here, used as the lambda's body: each case gives its value with `yield` (see [control.md](control.md#switch-as-an-expression)).
- `run(program, conditionals: true)` names the argument, so the call says what `true` means (see [functions.md](functions.md)).

## A shared grid
Days 4, 6, 8 and 10 are grid puzzles, so the grid gets a module of its own, with a `Point` that has operators:
```
// aoc/grid.st7
global data class Point(Int32: x, Int32: y) {
    global const UP = Point(0, -1);
    global const NEIGHBOURS = [Point(0, -1), Point(1, 0), Point(0, 1), Point(-1, 0)];
    global const ALL_DIRECTIONS = [Point(0, -1), Point(1, -1), Point(1, 0), Point(1, 1),
                                   Point(0, 1), Point(-1, 1), Point(-1, 0), Point(-1, -1)];

    operator + (Point: a, Point: b): Point { return Point(a.x + b.x, a.y + b.y); }
    operator - (Point: a, Point: b): Point { return Point(a.x - b.x, a.y - b.y); }
    operator * (Point: p, Int32: k): Point { return Point(p.x * k, p.y * k); }

    /// The direction a quarter turn clockwise from this one (y grows downwards).
    global function turnRight(): Point { return Point(-y, x); }
}

global class Grid {
    Char[][]: cells { get; }
    global Int32: width { get; }
    global Int32: height { get; }

    Grid(Text[]: rows) {
        cells = rows.asList().map(row -> row.chars()).asArray();
        width = rows[0].size();
        height = rows.size();
    }

    global function contains(Point: p): Bool {
        return p.x >= 0 && p.x < width && p.y >= 0 && p.y < height;
    }

    /// The cell at p; panics outside the grid, like an array.
    operator [] (Grid: grid, Point: p): Char { return grid.cells[p.y][p.x]; }
    operator []= (Grid: grid, Point: p, Char: c) { grid.cells[p.y][p.x] = c; }

    /// The cell at p, or empty outside the grid.
    global function at(Point: p): Option<Char> {
        if (!contains(p)) return Option.empty();
        return this[p];                          // a Char becomes an Option<Char>
    }

    /// Every point of the grid, row by row.
    global generate function points(): Point {
        for (val y : 0..<height) {
            for (val x : 0..<width) {
                yield Point(x, y);
            }
        }
    }

    global function find(Char: c): List<Point> {
        return points().filter(p -> this[p] == c).asList();
    }
}
```
- `Point` is a data class: one line gives a constructor, read-only properties, `==`, hashing and `toText()`
  (see [classes.md](classes.md#data-classes)). Its consts are data class instances, built by the compiler.
- `a + b` calls `operator +`, and `grid[p]` and `grid[p] = c` are index operators (see [operators.md](operators.md#operator-overloading)).
- `cells` is a property with only `get;` and no `global`: a private, read-only field (see [classes.md](classes.md#read-only-fields)).
- `return this[p];` returns a `Char` where an `Option<Char>` is expected; it is wrapped automatically (see [errors.md](errors.md#option)).
- `points()` is a generator method, and `filter` works on it lazily.

## Day 4: word search
The input is a grid of letters. **Part 1:** count every `XMAS` in the grid: across, down, diagonal and backwards.
**Part 2:** count every `X` made of two diagonal `MAS`es (either way round) crossing at their `A`.
```
// day04.st7
import Grid, Point from "aoc/grid";
import inputLines from "aoc/input";

function spells(Grid: grid, Text: word, Point: start, Point: step): Bool {
    for (val (i, c) : word.enumerate()) {
        if (!grid.at(start + step * i).contains(c)) return false;
    }
    return true;
}

function isCross(Grid: grid, Point: p): Bool {
    if (!grid.at(p).contains('A')) return false;
    val down = Text.of(grid.at(p + Point(-1, -1)) catch '.', grid.at(p + Point(1, 1)) catch '.');
    val up = Text.of(grid.at(p + Point(-1, 1)) catch '.', grid.at(p + Point(1, -1)) catch '.');
    return down is ("MS" | "SM") && up is ("MS" | "SM");
}

function main() throws IOError {
    val grid = Grid(try inputLines());
    val words = grid.points().map(p -> Point.ALL_DIRECTIONS.count(step -> spells(grid, "XMAS", p, step))).sum();
    val crosses = grid.points().count(p -> isCross(grid, p));
    System.output("part 1: {words}");
    System.output("part 2: {crosses}");
}
```
- Iterating a text gives its `Char`s, and `enumerate()` adds their indexes. `'A'` is a char literal (see [type.md](type.md#char)).
- `grid.at(...).contains(c)` checks an `Option` holds a given value; outside the grid it is empty, so the word does not match.
- `catch '.'` gives a fallback for an empty `Option` (see [errors.md](errors.md)).
- `down is ("MS" | "SM")` tests a pattern with two alternatives (see [control.md](control.md#is)).

## Day 5: print queue
The input has two parts, separated by a blank line: rules like `47|53` (page 47 must come before page 53),
then updates: lists of pages like `75,47,61,53,29`. **Part 1:** add up the middle page of every update that follows the rules.
**Part 2:** put each update that breaks the rules in the right order, and add up their middle pages.
```
// day05.st7
import input from "aoc/input";

function main() throws IOError {
    val sections = try input().paragraphs();

    val rules = Set.empty<(Int64, Int64)>();
    for (val line : sections[0].lines()) {
        val pages = line.ints();
        rules.add((pages[0], pages[1]));
    }
    val order = (Int64: a, Int64: b) -> rules.contains((a, b)) ? -1 : rules.contains((b, a)) ? 1 : 0;

    Int64: part1 = 0;
    Int64: part2 = 0;
    for (val line : sections[1].lines()) {
        val pages = line.ints();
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
```
- `paragraphs()` splits the input at its blank line (see [builtin.md](builtin.md#text)).
- The rules go in a `Set` of tuples: tuples are `Hashable` and `Equatable` already (see [traits.md](traits.md#built-in-traits)).
- `order` is a lambda; its type is inferred as `Function<Int64, Int64, Int32>`, and `sort` uses it as the comparator.
  It reads `rules` from the enclosing function (see [functions.md](functions.md#capture)).
- `sort` gives a sorted copy, so `sorted == pages` compares the two lists element by element (see [type.md](type.md#equality)).
- The ternaries nest to the right: `c1 ? -1 : c2 ? 1 : 0` (see [operators.md](operators.md#ternary)).

## Day 6: the guard's walk
The input is a map with obstacles (`#`) and a guard (`^`) facing up. The guard walks forward, and turns right
whenever an obstacle is straight ahead. **Part 1:** count the cells the guard visits before leaving the map.
**Part 2:** count the cells where one new obstacle would trap the guard in a loop.
```
// day06.st7
import Grid, Point from "aoc/grid";
import inputLines from "aoc/input";

/// The cells the guard visits, or empty if the guard walks in a loop.
function walk(Grid: grid, Point: start): Option<Set<Point>> {
    val seen = Set.empty<(Point, Point)>();
    Point: position = start;
    Point: direction = Point.UP;
    while (grid.contains(position)) {
        if (!seen.add((position, direction))) return Option.empty();   // here before, facing the same way
        val ahead = position + direction;
        if (grid.at(ahead).contains('#')) {
            direction = direction.turnRight();
        } else {
            position = ahead;
        }
    }
    return seen.map(((p, _)) -> p);
}

function main() throws IOError {
    val grid = Grid(try inputLines());
    val start = assert grid.find('^').first();
    val path = assert walk(grid, start);

    Int32: loops = 0;
    for (val p : path) {
        if (p == start) continue;
        grid[p] = '#';                              // try an obstacle here...
        if (walk(grid, start).isEmpty()) loops++;
        grid[p] = '.';                              // ...and take it away again
    }
    System.output("part 1: {path.size()}");
    System.output("part 2: {loops}");
}
```
- `walk` returns an `Option` for "no answer": the guard loops. `assert` unwraps one that must have a value,
  and panics otherwise (see [errors.md](errors.md#assert)).
- `seen.add` returns `false` for a value already in the set, which is how a loop is found.
- `((p, _)) -> p` takes the position from each `(position, direction)` pair; `_` skips the direction.
  `Set.map` needs `Point` to be `Hashable`, which a data class is.
- Only cells on the original path can change it, so part 2 tries just those.

## Day 7: bridge repair
Each line is a target and some numbers: `190: 10 19`. **Part 1:** add up the targets that can be made by putting
`+` or `*` between the numbers, worked out left to right. **Part 2:** also allow `||`, which joins two numbers' digits (`12 || 345` is `12345`).
```
// day07.st7
import inputLines from "aoc/input";

data class Equation(Int64: target, Int64[]: numbers);

pure function solvable(Equation: e, Bool: concat = false): Bool {
    return reach(e, 1, e.numbers[0], concat);
}

pure function reach(Equation: e, Int32: next, Int64: value, Bool: concat): Bool {
    if (value > e.target) return false;             // values never shrink
    if (next == e.numbers.size()) return value == e.target;
    val n = e.numbers[next];
    return reach(e, next + 1, value + n, concat)
        || reach(e, next + 1, value * n, concat)
        || concat && reach(e, next + 1, join(value, n), concat);
}

pure function join(Int64: a, Int64: b): Int64 {
    Int64: shift = 10;
    while (shift <= b) shift *= 10;
    return a * shift + b;
}

async function main() throws IOError {
    val equations = try inputLines().asList().map(line -> {
        val n = line.ints();
        return Equation(n[0], n[1..].asArray());
    });

    val part1 = equations.filter(e -> solvable(e)).map(e -> e.target).sum();

    // part 2 is slower: check every equation on the thread pool at once
    val checks = equations.map(e -> Task.spawn(() -> solvable(e, concat: true) ? e.target : 0i64));
    val part2 = await Task.all(checks).sum();       // await, then sum the results

    System.output("part 1: {part1}");
    System.output("part 2: {part2}");
}
```
- `main` is `async`, so it can `await` (see [concurrency.md](concurrency.md)).
- `Task.spawn` runs each check on a thread pool. What its lambda captures must be `Sendable`: `Equation` is a data class of numbers
  and an array, which is copied for the task (see [concurrency.md](concurrency.md#sharing)).
- `Task.all` waits for all the checks, and gives their results in order.
- `n[1..]` slices the list from its second number to the end (see [type.md](type.md#slicing)).
- `solvable(e)` uses the default `concat = false`; `filter(e -> solvable(e))` needs a lambda, since a reference to `solvable`
  would take both parameters (see [functions.md](functions.md#function-references)).
- `0i64` is an `Int64` literal, so both branches of the ternary are `Int64`s.

## Day 8: antennas
The map has antennas, each marked with a letter or digit for its frequency. **Part 1:** for every pair of antennas with the same frequency,
the points in line with both, twice as far from one as from the other, are antinodes; count the distinct antinodes on the map.
**Part 2:** every point in line with a pair, at any whole multiple of their distance, is an antinode, including the antennas themselves.
```
// day08.st7
import Grid, Point from "aoc/grid";
import inputLines from "aoc/input";

function antinodes(Grid: grid, Map<Char, List<Point>>: antennas, Bool: harmonics): Int32 {
    val found = Set.empty<Point>();
    for (val (_, group) : antennas) {
        for (val a : group) {
            for (val b : group) {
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

function main() throws IOError {
    val grid = Grid(try inputLines());
    val antennas = grid.points().filter(p -> grid[p] != '.').groupBy(p -> grid[p]);
    System.output("part 1: {antinodes(grid, antennas, harmonics: false)}");
    System.output("part 2: {antinodes(grid, antennas, harmonics: true)}");
}
```
- `groupBy` collects the antennas into a `Map` from frequency to positions. `Char` is `Hashable`, so it can be a key.
- A `Map` is `Iterable` as `(key, value)` tuples; `_` skips the key (see [type.md](type.md#destructuring)).
- `p += step` uses `Point`'s `operator +` (see [operators.md](operators.md#operator-overloading)).

## Day 9: disk fragmenter
The input is one line of digits that alternate between a file's length and a gap's length; files are numbered from 0.
**Part 1:** move single blocks from the end of the disk into the leftmost gaps until there are no gaps between files,
then add up each block's position times its file number. **Part 2:** move whole files instead, highest number first,
each into the leftmost gap before it that is big enough, and compute the same checksum.
```
// day09.st7
import input from "aoc/input";

data class Span(Int32: start, Int32: length);

/// One entry per block: the file number, or empty for free space.
function expand(Text: map): List<Option<Int32>> {
    val blocks = List.empty<Option<Int32>>();
    for (val (i, c) : map.enumerate()) {
        val content = i % 2 == 0 ? Option.of(i / 2) : Option.empty();
        for (val n : 0..<(assert c.digitValue())) {
            blocks.add(content);
        }
    }
    return blocks;
}

function moveBlocks(List<Option<Int32>>: disk): List<Option<Int32>> {
    val blocks = disk[0..];                         // a copy
    Int32: left = 0;
    Int32: right = blocks.size() - 1;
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

function moveFiles(Text: map): List<Span> {
    val files = List.empty<Span>();                 // index = file number
    val gaps = List.empty<Span>();
    Int32: position = 0;
    for (val (i, c) : map.enumerate()) {
        val span = Span(position, assert c.digitValue());
        if (i % 2 == 0) files.add(span); else gaps.add(span);
        position += span.length;
    }

    for (Int32: id = files.size() - 1; id >= 0; id--) {
        val file = files[id];
        for (val g : gaps.indices()) {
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

function main() throws IOError {
    val map = try input();

    val part1 = moveBlocks(expand(map)).enumerate()
        .map(((position, block)) -> Int64(position) * (block catch 0))
        .sum();

    Int64: part2 = 0;
    for (val (id, file) : moveFiles(map).enumerate()) {
        for (val block : file.start..<(file.start + file.length)) {
            part2 += Int64(block) * id;
        }
    }
    System.output("part 1: {part1}");
    System.output("part 2: {part2}");
}
```
- Free space is an empty `Option`, not a made-up number like -1 (see [errors.md](errors.md#option)).
  `block catch 0` counts it as 0 in the checksum.
- `disk[0..]` slices the whole list: a copy, so `moveBlocks` does not change its argument (see [type.md](type.md#slicing)).
- `file.with(start: gap.start)` copies a data class with one field changed (see [classes.md](classes.md#data-classes)).
- `Int64(position)` widens before multiplying, so the product cannot overflow an `Int32`; an overflow would panic (see [operators.md](operators.md#arithmetic)).

## Day 10: hiking trails
The map is a grid of heights from 0 to 9. A trail starts at a 0 and climbs by exactly 1 at each step up, down, left or right, ending at a 9.
**Part 1:** for each 0, count the 9s it can reach, and add those up. **Part 2:** for each 0, count the distinct trails from it instead.
```
// day10.st7
import Grid, Point from "aoc/grid";
import inputLines from "aoc/input";

/// The 9s reachable from p: one entry per trail, so a 9 can appear more than once.
function trailEnds(Grid: grid, Point: p): List<Point> {
    val height = assert grid[p].digitValue();
    if (height == 9) return List.of(p);

    val ends = List.empty<Point>();
    for (val step : Point.NEIGHBOURS) {
        val next = p + step;
        if (grid.contains(next) && grid[next].digitValue().contains(height + 1)) {
            ends.addAll(trailEnds(grid, next));
        }
    }
    return ends;
}

function main() throws IOError {
    val grid = Grid(try inputLines());
    val trails = grid.find('0').map(start -> trailEnds(grid, start));
    System.output("part 1: {trails.map(ends -> ends.distinct().size()).sum()}");
    System.output("part 2: {trails.map(ends -> ends.size()).sum()}");
}
```
- One recursive function answers both parts: the distinct ends give the score, and all of them the rating.
- `digitValue()` gives an `Option<Int32>`, and `contains` checks it holds the next height (see [builtin.md](builtin.md#char)).
- `&&` stops early, so `grid[next]` is only read inside the grid.

## Where next
- [README.md](README.md) lists every reference file.
- [errors.md](errors.md) covers what `try` and `catch` did here, and much more.
- [concurrency.md](concurrency.md) covers `async`, threads and channels, which Day 7 used to check equations in parallel.
