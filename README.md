# △ ○ □ — The Alien Machine

A program a stranger from another world could learn, with no shared language.
Only maths and physics are assumed. Everything else is taught, one plate at a time.

The program below is real: 169 bytes of hand-built machine code that prints
`Hello, world` and stops with the number 42. No compiler, no assembler, no linker.

▶ Try it live: [The Alien Machine — interactive version](https://muse.ai/s/the-alien-machine-xyxo6xtxbxg5nraxo/zMuVAIdJ5gO8Ih6IUbzeK57dJlDo9CwCnO3bmxJgWxQ) — run the machine yourself, step by step.

---

## Plate 1 — Counting

Numbers are piles of dots. Nothing else is needed to start.

- 1 — •
- 2 — ••
- 3 — •••
- 10 — ••••••••••
- 13 — •••••••••• •••
- 42 — •••••••••• •••••••••• •••••••••• •••••••••• ••
- 169 — a square, 13 dots by 13 dots

## Plate 2 — The thing itself

The program as the computer sees it: 1,352 switches, each on or off.
One square per bit, in order — 26 rows of 52. A dark square is on, a light square is off.

```
⬜⬛⬛⬛⬛⬛⬛⬛⬜⬛⬜⬜⬜⬛⬜⬛⬜⬛⬜⬜⬛⬛⬜⬜⬜⬛⬜⬜⬜⬛⬛⬜⬜⬜⬜⬜⬜⬜⬛⬜⬜⬜⬜⬜⬜⬜⬜⬛⬜⬜⬜⬜
⬜⬜⬜⬛⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜
⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬛⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬛⬛⬛⬛⬛⬜⬜⬜⬜⬜
⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬛⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬛⬛⬛⬛⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜
⬜⬛⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬛⬜⬜
⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜
⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜
⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜
⬜⬛⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬛⬛⬛⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬛⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜
⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬛
⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬛⬜⬛⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜
⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜
⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬛⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜
⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬛⬜⬜⬜⬜⬜⬜
⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬛⬜⬛⬜⬛⬜⬜⬛⬜⬜⬜⬜
⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜
⬛⬜⬛⬜⬛⬜⬜⬛⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜
⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬛⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜
⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬛⬜⬛⬛⬛⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬛⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜
⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬛⬜⬛⬛⬛⬛⬛⬛⬜⬜⬜⬜⬜⬜⬜⬛⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜
⬜⬛⬜⬜⬛⬜⬜⬜⬛⬜⬜⬜⬛⬛⬜⬛⬜⬜⬛⬛⬜⬛⬜⬛⬜⬜⬜⬛⬜⬜⬛⬛⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜
⬜⬜⬜⬜⬛⬜⬛⬛⬛⬜⬛⬜⬜⬜⬜⬜⬛⬛⬜⬛⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬛⬛⬛⬛
⬜⬜⬜⬜⬜⬛⬜⬛⬛⬜⬛⬛⬛⬜⬜⬜⬜⬜⬛⬛⬛⬛⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬛⬜⬛⬛
⬛⬛⬛⬛⬜⬜⬛⬜⬛⬜⬛⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬛⬛⬛⬛⬜⬜⬜⬜⬜⬛⬜⬛
⬜⬛⬜⬜⬛⬜⬜⬜⬜⬛⬛⬜⬜⬛⬜⬛⬜⬛⬛⬜⬛⬛⬜⬜⬜⬛⬛⬜⬛⬛⬜⬜⬜⬛⬛⬜⬛⬛⬛⬛⬜⬜⬛⬜⬛⬛⬜⬜⬜⬜⬛⬜
⬜⬜⬜⬜⬜⬛⬛⬛⬜⬛⬛⬛⬜⬛⬛⬜⬛⬛⬛⬛⬜⬛⬛⬛⬜⬜⬛⬜⬜⬛⬛⬜⬛⬛⬜⬜⬜⬛⬛⬜⬜⬛⬜⬜⬜⬜⬜⬜⬛⬜⬛⬜
```

The last two rows are the message itself. Byte by byte, the final 13 bytes spell it out:

```
⬜⬛⬜⬜⬛⬜⬜⬜  H
⬜⬛⬛⬜⬜⬛⬜⬛  e
⬜⬛⬛⬜⬛⬛⬜⬜  l
⬜⬛⬛⬜⬛⬛⬜⬜  l
⬜⬛⬛⬜⬛⬛⬛⬛  o
⬜⬜⬛⬜⬛⬛⬜⬜  ,
⬜⬜⬛⬜⬜⬜⬜⬜  ␣ (space)
⬜⬛⬛⬛⬜⬛⬛⬛  w
⬜⬛⬛⬜⬛⬛⬛⬛  o
⬜⬛⬛⬛⬜⬜⬛⬜  r
⬜⬛⬛⬜⬛⬛⬜⬜  l
⬜⬛⬛⬜⬜⬛⬜⬜  d
⬜⬜⬜⬜⬛⬜⬛⬜  ⏎ (new line)
```

## Plate 3 — The machine

A computer with no words in it. Four parts:

| Part | What it is |
| --- | --- |
| Cards | the program, read left to right |
| Pointer | which card is being read |
| Output tray | symbols the program has said |
| Number box | holds one number |

## Plate 4 — The decoder

Three cards exist. Each one is taught by what it does:

| Card | Does | Before → after |
| --- | --- | --- |
| △ + symbol | SAY — copy the symbol to the output tray | tray `Hel` → `Hell` |
| ○ + dots | NUMBER — put that many dots in the number box | box `0` → `42` |
| □ | STOP — stop; the number in the box is the answer | running → stopped, answer `42` |

Two symbols: `␣` is a blank space, `⏎` is a new line.

## Plate 5 — The program

Fifteen cards. This is the whole program — nothing is hidden:

```
△ H
△ e
△ l
△ l
△ o
△ ,
△ ␣
△ w
△ o
△ r
△ l
△ d
△ ⏎
○ •••••••••• •••••••••• •••••••••• •••••••••• ••
□
```

## Plate 6 — The run

What happens, card by card:

```
card  1: △ H   -> tray "H"
card  2: △ e   -> tray "He"
card  3: △ l   -> tray "Hel"
card  4: △ l   -> tray "Hell"
card  5: △ o   -> tray "Hello"
card  6: △ ,   -> tray "Hello,"
card  7: △ ␣   -> tray "Hello, "
card  8: △ w   -> tray "Hello, w"
card  9: △ o   -> tray "Hello, wo"
card 10: △ r   -> tray "Hello, wor"
card 11: △ l   -> tray "Hello, worl"
card 12: △ d   -> tray "Hello, world"
card 13: △ ⏎   -> tray "Hello, world" + new line
card 14: ○ 42 dots -> box 42
card 15: □   -> stop. Answer: 42
```

Output:

```
Hello, world
```

Answer: **42**.

## Plate 7 — The honest limit

The behaviour is provable anywhere in the universe: thirteen symbols out,
then stop with 42. But that "hello" is a friendly greeting is human culture,
and no diagram can send it.

---

*Built by hand, byte by byte. The machine that runs it is fifteen picture-cards;
the original is 169 bytes of x86-64 machine code.*
