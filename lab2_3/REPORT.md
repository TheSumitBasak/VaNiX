# Lab 2_3 — Group A__

---

## 1. Tool and install route — [3]

| | |
|---|---|
| Agent used for run 2 | Claude Code (Opus 5) |
| `ubiquitous-language` install route | `~/.claude/skills` — `C:\Users\Lenovo\.claude\skills\ubiquitous-language` |
| `refactoring/` pack install route | `~/.claude/skills` — `detect-code-smells` plus the seven `refactor-*` skills |

If anything would not install, say what failed here. The paste fallback is a documented
route and costs no marks.

Both installed from `~/.claude/skills` with no paste fallback needed. One environment
problem, unrelated to the skills: msys2's `g++` fails with exit 1 and *no diagnostics* unless
`C:\msys64\ucrt64\bin` is on `PATH`, because `cc1plus` cannot resolve its DLLs. Freshly linked
`.exe` files also segfault if run in the same shell command that built them. Both cost time
before any compile-based verification worked.

---

## 2. What I changed in the glossary — [4]

The generated file is at `lab2_3/UBIQUITOUS_LANGUAGE.md`. Three or four lines here on what
you corrected and why: terms it invented, definitions it got wrong, ambiguities it missed.

Deleted five invented terms — **Grid**, **Cell**, **Tick**, **Round**, **Opponent Collision**.
None of those words occurs anywhere in `main.cpp`, `README.md` or `LLM-LOG.md`, so the glossary
was teaching vocabulary nobody on the project has ever spoken. Where the concept was real I
kept it and recorded it as *unnamed* under Code drift rather than naming it myself. Three had
honest replacements already in the repo: Cell → **Position** (`main.cpp:90`), Tick → **Move**
(`main.cpp:156`), Round → **Game** (`main.cpp:206`).

Fixed two wrong definitions: **Speed** is a fixed per-platform constant, 305ms on Windows
against 150ms on Linux (`main.cpp:218-221`), not the tunable difficulty `README.md:191`
implies; and the citation for `isSnake` was `:333` when the declaration is at `:330`.

Added three missed ambiguities: **Game** is overloaded three ways (program, class, one
play-through); **Restart** clears `sc` but never `sc2` (`main.cpp:442`), so it means different
things to the two players; and `isHead` is one flag for both heads (`main.cpp:335`), so the
display separates the bodies as 🟢/🟡 but not the heads.

---

## 3. Smell delta — [6]

Reports: `lab2_3/audits/main.md` (the code as you received it) and `lab2_3/audits/lab1-head.md`
(after your Lab-1 PR).

| | count | representative site (`file:line`) |
|---|---|---|
| Smells my Lab-1 PR **introduced** | 8 | `main.cpp:283` — the per-snake rules block, written twice |
| Smells my Lab-1 PR **left untouched** | 15 | `main.cpp:206` — `Game`, unchanged in shape and 39 lines larger |
| Smells my Lab-1 PR **removed** | 0 | — |

After the four rejections in section 4 (all of which fall in the untouched row) the corrected
counts are 8 introduced, 11 untouched, 0 removed. None of the eight introduced findings was
rejected, so the indictment of the PR stands undiluted.

**The zero is the real result here.** The PR added 65 lines to a file with fifteen known
structural problems and resolved none of them — not partially, not by accident. That is not
because the smells were hard: `hitOther()` at `main.cpp:178` is line-for-line the already
public `onPos()` at `main.cpp:185`, so the duplicate was avoidable by *calling the method that
was already there*. The change never looked at the structure at all.

`LLM-LOG.md:14` explains why, and it is the most useful sentence in this repo: the feature was
written entirely by VS Code Tab-completion, zero chat prompts, and Tab-completion "only see[s]
the local editor buffer". A tool whose whole context is the lines currently on screen can only
extend the shape already there. Every one of the five HIGH findings the PR introduced is a copy
of a pattern that was visible in the buffer at the moment it was typed — the bounds test, the
self-hit test, the body scan, the constructor block. At each keystroke the cheapest correct-
looking action was to duplicate the line above, and nothing in that loop can ever ask whether
the line above should have existed.

So the three rows are not three independent measurements. Zero removed is what *causes* eight
introduced: because no structure was reconsidered, the only way to express a second player was
to copy every rule that mentioned the first. Structural debt here moves in one direction only,
and the next feature pays `main.cpp:283` twice.

---

## 4. Rejected candidates — [6]

At least three things the agent reported that are *not* real findings on this codebase.

| smell reported | `file:line` | why it does not hold |
|---|---|---|
| Large Class — `Game` (U1) | `main.cpp:206` | The metric fired on volume, but no extractable subset exists: all ten fields are live game state, and a `Renderer` would need `size`, `sn`, `sn2`, `fd`, `sc`, `sc2` and `hi` — nearly the whole object — so the prescribed Extract Class trades one smell for Inappropriate Intimacy, and the genuine defect at this site is already reported as Divergent Change (U4). |
| Switch Statements — key-code dispatch (U8) | `main.cpp:241` | The audit called these "three ladders, one mapping" and that is simply wrong: `main.cpp:243` decodes Windows scan codes (72/80/75/77), `main.cpp:255` decodes ANSI escape letters (A/B/C/D) and `main.cpp:267` maps WASD to a *different snake*. Three input alphabets, not one duplicated mapping — and a lookup table at an input boundary is where that logic belongs. |
| Primitive Obsession — ANSI colour macros (U10) | `main.cpp:71` | Primitive Obsession is about a *domain* value flattened into a primitive; a terminal escape sequence has no domain identity to lose — it is a string, and `"\033[38;5;46m"` is the whole of what it means. Wrapping the seventeen macros in a type would add ceremony and remove nothing. |
| Data Clumps — `(snake, size)` (U11) | `main.cpp:196` | Two parameters of a single function signature are not a clump: `size` is a bound and `snake` is an obstacle, they share no concept, and they appear together nowhere except `spawn()` itself. The real clump in this file is the parallel `sc`/`sc2` and `sn`/`sn2` scalars at `main.cpp:207`, which is reported separately as N5 and does hold. |

I also tested Divergent Change — `Game` (U4, `main.cpp:206`) as a rejection candidate and it
survived. `git log --follow main.cpp` shows four commits driven by rendering and platform work
(`9e02e99`, `897298a`, `9dbb2c1`, `f282710`) and one by rules (`87e39a0`), so the class
demonstrably changes for unrelated reasons. That is the finding the Large Class row above was
a weaker restatement of.

---

## 5. Commit map — [7]

Run `lab2_3/check-lab2_3.sh` and paste the table it prints.

| # | sha | subject | what it is |
|---|---|---|---|
| 1 | fb3f906 | ubiquitous-language | glossary |
| 2 | e546968 | code smells | smell report |
| 3 | 7f7b0fb | refactoring | **the refactor, alone** |
| 4 | 2c6bf3a | multiplayer feature | **the feature, alone** |

---

## 6. Two-run measurement — [4]

Run 1 is your Lab-1 branch — the numbers you already reported. Run 2 is commit 4 alone.

| | Run 1 (Lab 1) | Run 2 (commit 4) |
|---|---|---|
| Smells introduced | 8 | 1 |
| Lines changed, `git diff --shortstat -w` | 64+ / 18− | 59+ / 23− |
| Lines changed, **raw** (no `-w`) | 65+ / 19− | 61+ / 25− |
| Functions reached | 9 (`hitOther` new, `spawn`, ctor, `input`, `update`, `draw`, `end`, `welcome`, `reset`) | 5 (`update`, `draw`, `end`, `reset`, `drawControlBox`) |
| Prompts to working code | 0 chat prompts — VS Code Copilot Tab-completion only (`LLM-LOG.md:14`) | 1 |
| Wall-clock time | not recorded | not recorded |

Commit 3 (the refactor) on its own: 82+ / 42− lines `-w`, 88+ / 48− raw.

The single smell in run 2 is a Long Method: `update()` at `main.cpp:310` is 36 lines, up from
16, because it now runs three phases — move all, judge all, then feed the first arrival.

`check-lab2_3.sh` prints the four line-count numbers for run 2. Use them — they are measured
the same way for every group, which is what makes the class comparison mean anything.

---

## 7. Analysis Q1–Q2 — [5]

**Q1. Which smell did commit 3 actually fix?** Name it from your section 3 report. What was
expensive before, what does it cost now.

D1, Duplicate Code — construction duplicated in the constructor and `reset()`
(`main.cpp:214`, `:393`). Both allocated snake, food and speed, so every change to a
game's starting state was two edits that had to agree; `spawnPlayers()` collapsed them.

The deeper cost: the count was implied ten times — the `sn` field, both construction sites,
`Food::spawn`, four bounds tests, the render loop. It now costs one integer (`main.cpp:223`).

**Q2. Compare commit 4 to your Lab-1 diff.** Same feature, same codebase. What changed in
the cost and what did not? If it got worse, say so and explain — that marks the same.

**By line count barely better; in total, worse.** Lab 1 was 64+/18−, commit 4 is 59+/23− — but
commit 3 cost 82+/42− to enable that, so design-first spent 141 insertions against Lab 1's 64.
On diff size alone, the refactor was not worth it.

The difference is what the lines *do*. Lab 1 introduced 8 smells, 5 HIGH, all from having no
type for a player: every rule was copied for the second snake, and the copies had already
drifted (`main.cpp:285-289` vs `:298`). Commit 4 introduced 1 and duplicated no rule. It made
the *next* feature cheaper, not this one.

---

## 8. Analysis Q3–Q4 — [5]

**Q3. Go back through your Lab-1 `LLM-LOG.md`. Did the assistant ever suggest restructuring
before adding the feature?** Quote it if it did. If it did not, what would have had to be
different in your prompt?

No, and it could not have. `LLM-LOG.md:14` records "**Prompt count:** 0"; `LLM-LOG.md:17` says
Tab completions "only see the local editor buffer ... not the whole repo". A tool whose entire
input is the lines on screen has nothing to restructure *from*; the smell delta shows it
continuing the pattern in front of it.

It would have taken a prompt at all: one stating the goal rather than the next line. Run 2
was one.

**Q4. How do you know commit 3 did not change behaviour?** Answer honestly. Most of you will
find that you do not know. Say that plainly if it is true, and describe what you would have
needed in order to actually know.

Partly by measurement. Both versions ran an identical driver over 1000 scenarios (5 sizes ×
200 seeds), hashing every frame, the game-over screen and a reset. All 1000 matched
byte-for-byte; 42 ate fruit, so growth and scoring ran.

It misses two things: the harness cannot press keys, so `snakeFor()` never ran (I argue from
`s % 1 == 0`, but never observed it), and without input the snake never turns, so `hitSelf()`
never fired.

To know, I needed a seam between the rules and the terminal, so a scripted key sequence could
drive both — a bigger change than commit 3 itself.

---

Sections 7 and 8 together: **500 words maximum.**

## If you did not finish

Say so here and lose no marks. What you got to, where it broke, what you tried.

Finished. Two gaps worth naming rather than hiding. Wall-clock time in section 6 is "not
recorded" because neither run was timed — inventing a number would be worse than the blank.
And `Snake::getBody()` has had no caller since commit 3 replaced the render scan with
`onPos()`; it is one line of dead code left behind deliberately, so that commit 3 contained the
refactor and nothing else.
