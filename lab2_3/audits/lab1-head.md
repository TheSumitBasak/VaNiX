# Smell audit — `feat/multiplayer` HEAD (after the Lab-1 PR)

Target: `main.cpp` at commit `974cf27`, 513 lines, single translation unit.
Baseline for comparison: `audits/main.md` (commit `3ee240c`).
The Lab-1 PR added a second player: +65 / -19 lines, all in `main.cpp`.
Line numbers below are those of `main.cpp` on this branch.

## Smells the PR introduced

| # | Smell | Severity | Site | Evidence |
|---|---|---|---|---|
| N1 | Duplicate Code — the per-snake rules block | HIGH | `main.cpp:283` | `main.cpp:283-295` and `main.cpp:296-304` are the same four rules — bounds test, self-hit, other-hit, food-hit — written twice with `sn`/`h`/`sc` swapped for `sn2`/`h2`/`sc2`. Any rule change is now two edits, and the two copies have already diverged (the first spans three statements at `main.cpp:285-289`, the second is folded onto one line at `main.cpp:298`) |
| N2 | Duplicate Code — `hitOther` reimplements `onPos` | HIGH | `main.cpp:178` | `hitOther()` at `main.cpp:178-183` is line-for-line `onPos()` at `main.cpp:185-189` with the receiver flipped. `hitOther(other)` is exactly `other.onPos(head())`. It also reaches into `other.body` at `main.cpp:180` when the public `onPos` was already there |
| N3 | Duplicate Code — body scan in `draw()` | MEDIUM | `main.cpp:340` | `main.cpp:340-345` and `main.cpp:346-353` are the same linear body search, once per snake, nested inside the per-cell loop |
| N4 | Long Method — `Game::update()` | HIGH | `main.cpp:274` | Was 13 lines at `main.cpp:265` on `main`; is now 36 lines, `main.cpp:274-309`. Crossed the threshold entirely through N1 |
| N5 | Data Clumps — parallel player scalars | HIGH | `main.cpp:207` | `sc`/`sc2` at `main.cpp:207` and `sn`/`sn2` at `main.cpp:208-209` are two halves of one missing Player. Every use pairs them: `main.cpp:222-223`, `main.cpp:292`, `main.cpp:301`, `main.cpp:316-317`, `main.cpp:438-439`. This is the root cause of N1, N3 and N4 |
| N6 | Shotgun Surgery — adding a player touched six methods | HIGH | `main.cpp:206` | One conceptual change required coordinated edits at the constructor `main.cpp:222`, `input()` `main.cpp:267`, `update()` `main.cpp:277`, `draw()` `main.cpp:317`, `end()` `main.cpp:402` and `reset()` `main.cpp:439`. Adding a third player would touch the same six, and `reset()` already proves the risk — see X2 |
| N7 | Dead Code — commented-out respawn calls | LOW | `main.cpp:294` | `// fd->spawn(*sn, *sn2, size);` left at `main.cpp:294` and `main.cpp:303`, superseded by the deferred call at `main.cpp:306-308` |
| N8 | Dead Code — commented-out high-score HUD | LOW | `main.cpp:318` | The in-play high-score readout was commented out rather than removed, so `hi` is now loaded at `main.cpp:226` and never shown during play |

8 introduced findings: 5 HIGH, 1 MEDIUM, 2 LOW.

## Smells the PR left untouched

| # | Smell | Severity | Site | Change since `main` |
|---|---|---|---|---|
| U1 | Large Class — `Game` | HIGH | `main.cpp:206` | Worse: 211 lines on `main`, now 250 (`main.cpp:206-455`), 10 fields |
| U2 | Long Method — `Game::draw()` | HIGH | `main.cpp:311` | Worse: 58 lines, now 70 (`main.cpp:311-380`) |
| U3 | Long Method — `Game::input()` | MEDIUM | `main.cpp:231` | Unchanged in shape, 42 lines (`main.cpp:231-272`) |
| U4 | Divergent Change — `Game` | HIGH | `main.cpp:206` | Unchanged; the same four reasons to edit |
| U5 | Duplicate Code — construction in ctor and `reset()` | HIGH | `main.cpp:222` | Worse: the duplicated block at `main.cpp:222-225` / `main.cpp:438-441` grew from three objects to four |
| U6 | Feature Envy — `Game::draw()` on `Snake` | MEDIUM | `main.cpp:335` | Worse: the classification block at `main.cpp:335-354` now envies two snakes instead of one |
| U7 | Temporary Field — `newHighScore` | MEDIUM | `main.cpp:213` | Worse: written twice at `main.cpp:401-402`, so the first result is discarded before it is ever read at `main.cpp:410` |
| U8 | Switch Statements — key-code dispatch | MEDIUM | `main.cpp:241` | Unchanged: three ladders at `main.cpp:243-246`, `main.cpp:255-258`, `main.cpp:267-270` |
| U9 | Primitive Obsession — the play area is an `int` | MEDIUM | `main.cpp:207` | Worse: bounds tests went from one site to two (`main.cpp:283`, `main.cpp:296`) |
| U10 | Primitive Obsession — ANSI codes as bare macros | LOW | `main.cpp:71` | Unchanged, 17 macros at `main.cpp:71-87` |
| U11 | Data Clumps — `(snake, size)` | LOW | `main.cpp:196` | Changed shape: `spawn()` now takes `(Snake&, Snake&, int)` at `main.cpp:196`, so the clump widened rather than resolved |
| U12 | Duplicate Code — wall row rendering | LOW | `main.cpp:321` | Unchanged: `main.cpp:321-323` and `main.cpp:372-374` |
| U13 | Duplicate Code — separator bars | LOW | `main.cpp:314` | Unchanged; nine sites, `main.cpp:314` through `main.cpp:425` |
| U14 | Dead Code — three unused colour macros | LOW | `main.cpp:73` | Unchanged: `COLOR_SNAKE` `main.cpp:73`, `COLOR_HEAD` `main.cpp:74`, `COLOR_FOOD` `main.cpp:75` |
| U15 | Dead Code — unused accessor | LOW | `main.cpp:148` | Unchanged: `Snake::getDirection()` still has no caller |

## Smells the PR removed

None. No finding from `audits/main.md` was resolved by this PR.

## Correctness defects found alongside the smells

Not smells, and not counted in the deltas above, but they are the concrete cost of N5 and N6
and they belong in the record.

| # | Defect | Site | Detail |
|---|---|---|---|
| X1 | `sn2` leaked | `main.cpp:229` | `~Game()` deletes `sn` and `fd` but never `sn2`; `reset()` at `main.cpp:436-439` overwrites the pointer without deleting, so every restart leaks another snake |
| X2 | `Restart` does not reset Player 2 | `main.cpp:442` | `reset()` clears `sc` and never `sc2`. Player 2 carries their score into the next game. The missed edit is exactly the failure mode N6 predicts |
| X3 | New-high-score banner keyed to the wrong player | `main.cpp:401` | `newHighScore` is assigned twice; the Player 1 result is overwritten by the Player 2 call, so the banner fires only when Player 2 set the record |
| X4 | Head-to-head collision penalises only Player 1 | `main.cpp:285` | `sn->hitOther()` is tested first and returns at `main.cpp:288`, so in a mutual collision `sc` is zeroed and `sc2` is not |

## Delta summary

| | count | representative site |
|---|---|---|
| Introduced | 8 | `main.cpp:283` (N1) |
| Left untouched | 15 | `main.cpp:206` (U1) |
| Removed | 0 | — |

The PR added 65 lines and introduced 5 HIGH findings, all of them traceable to N5 at
`main.cpp:207`: with no type representing a player, a second player could only be expressed by
copying every rule that mentioned the first.

## Considered and not reported

| Candidate | Site | Why it does not hold |
|---|---|---|
| Inappropriate Intimacy | `main.cpp:180` | `hitOther()` reads `other.body`, but `other` is the same class, which C++ permits by design and which is idiomatic for symmetric operations. The defect here is Duplicate Code (N2 at `main.cpp:178`), not a boundary violation |
| Temporary Field — `foodSpawn` | `main.cpp:281` | `foodSpawn` at `main.cpp:281` is a method-scoped local, not a field. Deferring the respawn to `main.cpp:306` is a deliberate fix for double-spawn when both snakes eat on the same move |
| Message Chains | `main.cpp:335` | `sn->head()` and `fd->pos()` remain single hops. No second hop was added by the PR |
| Long Parameter List | `main.cpp:196` | `spawn(const Snake&, const Snake&, int)` is three parameters, below the four-parameter threshold. It is reported as a widened clump (U11) instead |
| Duplicate Code — `#ifdef` platform blocks | `main.cpp:218` | The `sp` blocks at `main.cpp:218-221` and `main.cpp:443-446` are duplicated, but that duplication predates this PR and is already counted under U5 rather than as an introduced finding |
