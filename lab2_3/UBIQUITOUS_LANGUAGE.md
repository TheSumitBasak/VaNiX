# Ubiquitous Language

Domain: a two-player, terminal-rendered Snake game.

Sources: the repository at the working directory (`main.cpp`, `README.md`, `LLM-LOG.md`).
There was no prior discussion in this session, so every term below is a word the repository
itself uses, traced to a `file:line`. Concepts the code implements but never names are not
listed as terms — they are recorded under **Code drift** as unnamed.

## The play area

| Term | Definition | Aliases to avoid | In code |
|---|---|---|---|
| **Position** | An `(x, y)` pair identifying one square of the play area | coordinate, point, spot | `Pos` — `main.cpp:90`; "Position gen" `README.md:71` |
| **Wall** | The boundary of the play area; a **Snake** whose **Head** crosses it dies | barrier, border, edge | *(unmodelled)* — drawn `main.cpp:321-323`, enforced `main.cpp:283` ⚠ |
| **Food** | The single item on the play area that a **Snake** eats to **Grow** and score | apple, fruit, pellet | `Food` — `main.cpp:193`; `README.md:76` |

## The snakes

| Term | Definition | Aliases to avoid | In code |
|---|---|---|---|
| **Snake** | The creature a **Player** steers: a chain of **Positions** that advances head-first | worm, snail, player | `Snake` — `main.cpp:135`; `README.md:75` |
| **Head** | The leading **Position** of a **Snake**; the only part that collides or eats | front, tip | `Snake::head()` — `main.cpp:146`; `COLOR_HEAD` `main.cpp:74` |
| **Body** | The ordered chain of **Positions** a **Snake** occupies, **Head** first | tail, trail | `deque<Pos> body` — `main.cpp:136`; "Body logic" `README.md:75` |
| **Direction** | Which way a **Snake** will **Move** next; a reversal is refused | heading, facing | `enum Dir` — `main.cpp:96`; reversal guard `main.cpp:151` |
| **Move** | One advance of a **Snake** by a single **Position** in its **Direction** | step, advance, update | `Snake::move()` — `main.cpp:156`; "Movement" `README.md:75` |
| **Grow** | To keep the tail **Position** after eating **Food**, lengthening the **Body** by one | extend, expand | `Snake::grow()` — `main.cpp:169`; `README.md:139` |

## Players and scoring

| Term | Definition | Aliases to avoid | In code |
|---|---|---|---|
| **Player 1** | The human steering the first **Snake**, using the arrow keys | player one, P1 | `sn` / `sc` — `main.cpp:208`, `main.cpp:316` |
| **Player 2** | The human steering the second **Snake**, using W/A/S/D | player two, P2 | `sn2` / `sc2` — `main.cpp:209`, `main.cpp:317` |
| **Score** | A **Player**'s points in the current **Game**, ten per **Food** eaten | points, count | `sc`, `sc2` — `main.cpp:207`; awarded `main.cpp:292` |
| **High Score** | The single best **Score** either **Player** has reached, persisted to file between runs | best, record, top score | `hi` — `main.cpp:207`; `snake_highscore.txt` `main.cpp:104` |
| **Winner** | The **Player** with the higher **Score** at **Game Over** | champion, victor | `main.cpp:408` |
| **Draw** | The outcome when both **Players** reach **Game Over** on the same **Score** | tie, stalemate | `"Draw"` — `main.cpp:408` |

## Game lifecycle

| Term | Definition | Aliases to avoid | In code |
|---|---|---|---|
| **Game** | One play-through, from both **Snakes** spawning to **Game Over** | match, session, level | `Game` — `main.cpp:206`; "Quit Game" `README.md:151` ⚠ overloaded |
| **Speed** | The fixed millisecond delay between **Moves**; lower is faster | delay, pace, difficulty | `sp` / `speed()` — `main.cpp:207`, `main.cpp:383`; set `main.cpp:218-221` |
| **Game Over** | The state entered when either **Snake** dies or ESC is pressed, ending the **Game** for both | death, loss, end | `ov` / `over()` — `main.cpp:211`, `main.cpp:382`; `README.md:49` |
| **Restart** | Beginning a fresh **Game** in the same process, keeping the **High Score** | replay, reset, new game | `R` key — `main.cpp:497`; `Game::reset()` `main.cpp:435`; `README.md:150` |
| **Quit** | Leaving the program entirely | exit, close | `Q` key — `main.cpp:500`, `main.cpp:414` |
| **Welcome Screen** | The pre-**Game** screen showing the **High Score** and the controls | main menu, title screen, splash | `Game::welcome()` — `main.cpp:420` ⚠ |

## Deaths

| Term | Definition | Aliases to avoid | In code |
|---|---|---|---|
| **Wall Collision** | A **Snake**'s **Head** crossing the **Wall**, ending the **Game** | out of bounds, crash | `README.md:47`; `main.cpp:283`, `main.cpp:296` |
| **Self Collision** | A **Snake**'s **Head** entering its own **Body**, ending the **Game** | self-bite, self-hit | `Snake::hitSelf()` — `main.cpp:171`; `README.md:48` |

The third death — a **Snake**'s **Head** entering the *other* **Snake**'s **Body** — is
implemented at `main.cpp:178` and carries a **Score** penalty, but it has no name anywhere in
the repository. See **Code drift**.

## Relationships

- A **Game** has exactly two **Snakes**, one per **Player**, and exactly one **Food**
- A **Snake** has one **Head** and one **Body**; the **Head** is the **Body**'s first **Position**
- Each **Move** advances a **Snake** one **Position**; **Speed** is the delay between **Moves**
- A **Snake** eating the **Food** gains ten **Score** and **Grows** by one **Position**; the **Food** then respawns on a **Position** neither **Snake** occupies (`main.cpp:196-201`)
- A **Wall Collision** or **Self Collision** by *either* **Snake** ends the **Game** for both
- The unnamed third death additionally zeroes the offending **Player**'s own **Score** (`main.cpp:286`, `main.cpp:298`) — the other two deaths do not
- A **Game** produces one **Winner** or one **Draw**, and may raise the **High Score**
- The **High Score** outlives the **Game** and the process; **Score** does not

## Example dialogue

> **Dev:** "When **Player 1** runs into **Player 2**, whose **Game** ends?"

> **Domain expert:** "Both. There is one play area and one **Game Over** flag, so any death stops everything. What is different about that case is the penalty — the **Snake** that did the ramming has its **Score** zeroed, so you cannot win by crashing into someone."

> **Dev:** "Does that death have a name? I only see **Wall Collision** and **Self Collision** written down."

> **Domain expert:** "It does not, and that is the problem — it is the one rule the multiplayer change added and the only one nobody wrote a word for."

> **Dev:** "And the **Food** — one per **Player**?"

> **Domain expert:** "One, shared. Whichever **Head** reaches the **Position** first eats it, **Grows**, and takes the ten points. Then it respawns somewhere neither **Body** covers, and if that **Score** beats the **High Score** it goes in the file — one number for the whole game, not one per **Player**."

## Flagged ambiguities

- **"Game" means three different things.** The application (`README.md:28`), the `Game` class that owns the play area and both **Snakes** (`main.cpp:206`), and one play-through ending at **Game Over**. **Restart** starts a new **Game** in the third sense while staying inside the first two. When the distinction matters, say *this play-through* or *the program*.
- **"Exit" and "Quit" are two different things wearing near-identical names.** `README.md:149` labels ESC "Exit Game" and `README.md:151` labels Q "Quit Game", but ESC only ends the current **Game** (`main.cpp:237` sets `ov`, dropping to the **Game Over** screen) while Q leaves the process (`main.cpp:500`). Reserve **Quit** for leaving the program; ESC should be called *end the game*.
- **"Restart" does not restart both Players.** `Game::reset()` clears `sc` but never `sc2` (`main.cpp:442`), so **Player 2** carries their **Score** into the next **Game** while **Player 1** starts at zero. Either the term means "reset everything" and the code is wrong, or it means something narrower that nobody has written down.
- **"Snake" is used both for the creature and for Player 1's creature specifically.** In `Game::draw()`, `isSnake` means "part of **Player 1**'s **Body**" (`main.cpp:330`) while `isSnail` means **Player 2**'s (`main.cpp:331`). Both are **Snakes**; say **Player 1's Snake** and **Player 2's Snake**.
- **"High Score" does not say whose.** Both **Scores** are compared against one stored number and one file (`main.cpp:401-402`). Decide explicitly: it is a single global record, not a per-**Player** best. If it is meant to be per-**Player**, the term needs splitting and so does the storage.
- **"Speed" means difficulty in the docs and a platform constant in the code.** `README.md:191` lists "difficulty levels (speed adjustments)" as a future feature, but `sp` is already fixed at 305 on Windows and 150 on Linux (`main.cpp:218-221`) and never changes during a **Game**. The same **Snake** is measurably slower on one platform than the other.
- **"Player" is a person in the UI but a snake in the log.** `LLM-LOG.md:18` describes the change as "a second player (snake)". Keep **Player** for the human and **Snake** for the thing on the play area — they are one-to-one here, but conflating them makes **Score** (the **Player**'s) and **Grow** (the **Snake**'s) read as the same kind of noun.
- **"Food" and "apple" are the same thing.** Code says `Food` (`main.cpp:193`); player-facing text says apple (`README.md:138`, `main.cpp:395`). **Food** is canonical; "apple" is acceptable only as flavour in rendered text.

## Code drift

Places where the code's name for a concept is not the canonical term, or where a concept has
no name at all. Reported, not renamed.

| Canonical term | Called in code | Location | Note |
|---|---|---|---|
| **Player 2's Snake** | `isSnail` | `main.cpp:331`, `:349`, `:360` | The second **Snake** is called a snail in the render path only; the class is still `Snake`. One concept, two animals |
| *(the third death)* | `hitOther` | `main.cpp:178`, penalty `main.cpp:286`, `main.cpp:298` | The rule the multiplayer change introduced. `hitOther` says how it is detected, not what it is; **Wall Collision** and **Self Collision** are both named in `README.md:47-48` and this one is named nowhere |
| *(the play area)* | `size` | `main.cpp:207`, `main.cpp:465` | Never an object — an `int` side length threaded through `Food::spawn` and four bounds checks. The thing every other term is positioned on has no name at all |
| **Wall** | *(unmodelled)* | drawn `main.cpp:321-323`, enforced `main.cpp:283` | `README.md:47` promises "Dynamic Walls". There is no wall — there is a border drawn in `COLOR_WALL` and a separate coordinate-range test. Nothing connects them |
| **Game** *(one play-through)* | *(unnamed)* | `main.cpp:435`, `main.cpp:482` | Start and end are spread across `reset()`, `over()` and the loop in `main()`; the `Game` object outlives every play-through it hosts, so nothing represents a single one |
| **Head** | `isHead` | `main.cpp:332`, `main.cpp:335` | One flag for *both* **Heads** — the display cannot tell **Player 1**'s from **Player 2**'s, though it distinguishes their **Bodies** as 🟢 and 🟡 |
| **Food** | `apple` | `README.md:138`, `main.cpp:395` | Player-facing prose uses apple throughout; the model says **Food** |
| **Player 2** | *(absent from docs)* | `README.md:54-78`, `:137-151` | `README.md` still describes a one-snake game: **Food** spawns "at positions not occupied by the snake" (`:76`), and WASD and the arrows are listed as one control scheme (`:50`) rather than two **Players** |
| **Welcome Screen** | `welcome` / "Main Menu" | `main.cpp:420`, `main.cpp:415` | One screen, two names — the method calls it welcome, the **Game Over** screen calls it the main menu |
| **Winner** | *(no representation)* | `main.cpp:408` | Computed inline inside an output statement; the outcome of a **Game** is never a value anything can read |
