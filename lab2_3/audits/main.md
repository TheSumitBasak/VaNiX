# Smell audit — `main` (the code as received)

Target: `main.cpp` at commit `3ee240c`, 466 lines, single translation unit.
Method: manual read against the 22-smell catalogue in `detect-code-smells`.
Every finding cites the line it is anchored to. Line numbers are those of `main.cpp` on `main`,
not on the feature branch.

## Findings

| # | Smell | Severity | Site | Evidence |
|---|---|---|---|---|
| B1 | Large Class — `Game` | HIGH | `main.cpp:199` | 211 lines, 8 fields, 9 methods spanning `main.cpp:199-409`. Holds rules state (`sc`, `hi`, `ov`), a rendering cursor, input decoding, persistence orchestration and three menu screens |
| B2 | Long Method — `Game::draw()` | HIGH | `main.cpp:279` | 58 lines, `main.cpp:279-336`. Prints the HUD, the top wall, a nested cell-classification loop, the bottom wall and the footer — five jobs, no seams |
| B3 | Long Method — `Game::input()` | MEDIUM | `main.cpp:222` | 42 lines, `main.cpp:222-263`, split by `#ifdef` into two whole key-decoding implementations that share only the trailing WASD block |
| B4 | Primitive Obsession — the play area is an `int` | MEDIUM | `main.cpp:200` | `int size, sc, hi, sp;` — the field every other concept is positioned on is a bare side length, re-derived at four bounds tests (`main.cpp:270`) and threaded into `Food::spawn` (`main.cpp:189`) |
| B5 | Primitive Obsession — ANSI codes as bare macros | LOW | `main.cpp:71` | 17 `#define`s of raw escape strings, `main.cpp:71-87`, concatenated into `cout` chains with no type keeping a colour distinct from any other string |
| B6 | Data Clumps — `(snake, size)` | LOW | `main.cpp:189` | The pair travels together at `main.cpp:189`, `main.cpp:216`, `main.cpp:275` and `main.cpp:395`; wherever one goes the other follows |
| O1 | Switch Statements — key-code dispatch | MEDIUM | `main.cpp:232` | `if/else if` ladders mapping raw codes to `Dir` at `main.cpp:234-237`, again at `main.cpp:246-249`, again at `main.cpp:258-261`. Three ladders, one mapping |
| O2 | Temporary Field — `newHighScore` | MEDIUM | `main.cpp:205` | Member field written at `main.cpp:357` and read ten lines later at `main.cpp:365`. Meaningless outside `end()`; a local would do |
| C1 | Divergent Change — `Game` | HIGH | `main.cpp:199` | Changes for four unrelated reasons: rendering (`main.cpp:279`), input decoding (`main.cpp:222`), rules (`main.cpp:265`), persistence (`main.cpp:357`) |
| D1 | Duplicate Code — construction in ctor and `reset()` | HIGH | `main.cpp:214` | `main.cpp:214-216` and `main.cpp:393-395` allocate and seed the same three objects; the `#ifdef` speed block is duplicated verbatim at `main.cpp:209-213` and `main.cpp:397-401`. Four lines that must change in lockstep |
| D2 | Duplicate Code — wall row rendering | LOW | `main.cpp:288` | `main.cpp:288-290` and `main.cpp:328-330` are byte-identical three-line blocks |
| D3 | Duplicate Code — separator bars | LOW | `main.cpp:282` | The `=====` rule is re-emitted at `main.cpp:282`, `main.cpp:286`, `main.cpp:331`, `main.cpp:333`, `main.cpp:360`, `main.cpp:362`, `main.cpp:371`, `main.cpp:378` and `main.cpp:380` |
| D4 | Dead Code — three unused colour macros | LOW | `main.cpp:73` | `COLOR_SNAKE` (`main.cpp:73`), `COLOR_FOOD` (`main.cpp:75`) and `COLOR_HEAD` (`main.cpp:74`) each occur exactly once in the file — their own definition. The renderer draws emoji instead |
| D5 | Dead Code — unused accessor | LOW | `main.cpp:148` | `Snake::getDirection()` at `main.cpp:148` has no call site anywhere in the file |
| K1 | Feature Envy — `Game::draw()` on `Snake` | MEDIUM | `main.cpp:295` | The cell-classification block at `main.cpp:295-312` asks `sn->head()`, `sn->getBody()` and `fd->pos()`, then reimplements occupancy itself — while `Snake::onPos()` at `main.cpp:178` already answers exactly that question |

15 findings: 4 HIGH, 5 MEDIUM, 6 LOW.

## Root cause

B1, B2, C1 and K1 are one structural fact seen from four angles: `Game` at `main.cpp:199` is
the only object with behaviour, so rules, rendering and input have nowhere else to live. D1 at
`main.cpp:214` and K1 at `main.cpp:295` are the two that will bite first when the shape of the
game changes, because both require an edit in more than one place to stay correct.

## Considered and not reported

| Candidate | Site | Why it does not hold |
|---|---|---|
| Message Chains | `main.cpp:301` | `sn->head()` and `fd->pos()` are single hops through a pointer the class owns. A chain needs `a.getB().getC()`; there is no second hop anywhere in the file |
| Data Class — `Pos` | `main.cpp:90` | `Pos` carries `operator==` at `main.cpp:93` and is a value type by intent. A 2-field coordinate with equality is the right size for the job |
| Lazy Class — `Food` | `main.cpp:186` | Small, but `spawn()` at `main.cpp:189` owns the rejection-sampling rule that keeps food off the snake. That is real behaviour, not a wrapper |
| Long Parameter List | `main.cpp:189` | The widest signature in the file is `spawn(const Snake&, int)` — two parameters. Nothing reaches the four-parameter threshold |
| Refused Bequest / Parallel Inheritance | `main.cpp:135` | There is no inheritance in the file at all; `Snake`, `Food`, `Game` and `HighScoreManager` are unrelated types |
| Speculative Generality | `main.cpp:99` | `HighScoreManager` at `main.cpp:99` looks like ceremony for one integer, but it is fully used — `loadHighScore` at `main.cpp:217` and `updateHighScore` at `main.cpp:357`. Nothing is built for a caller that does not exist |
