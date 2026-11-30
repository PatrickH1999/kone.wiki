# BASIC

`examples/basic.kasm` is a BASIC interpreter in the style of the classic home computer BASICs, written in kasm on top of [[klib]]. The keyboard is its terminal and the 20x4 display its screen (see [[Devices]]).

```bash
make install
kone -b bin/basic.bin
```

It prints `READY.` and a `>` prompt and takes one line at a time:

- A line starting with a line number is stored in the program, replacing any line with the same number.
- A bare line number deletes that line.
- `RUN`, `LIST` and `CLEAR` are carried out at once.

A line ends with Enter (ASCII 10) and is parsed only when complete, so backspace works anywhere in it, down to the prompt.

## Commands

Typed without a line number.

| Command | Description |
| --- | --- |
| `RUN` | run the stored program from the lowest line number upward |
| `LIST` | print the stored program in line number order, as it was typed |
| `CLEAR` | drop every stored line and loop, zero every variable, print `READY.` |

## Statements

Stored behind a line number. A `<term>` is a literal, a variable, `ABS(<var>)` (its magnitude) or `INT(<var>)` (its floor, so `INT(-2.5)` is `-3`).

| Statement | Description |
| --- | --- |
| `LET <var> = <term> [<op> <term>]...` | evaluate and assign; `<op>` is `+`, `-`, `*`, `/` or `MOD`; up to five terms; `LET` may be omitted (`20 A = A + 1`) |
| `PRINT "<text>"` | print a string literal, at most 29 chars |
| `PRINT <term>` | print a value with six significant digits |
| `PRINT "<text>"; <term>` | print both on one row |
| `IF <term> <op> <term> THEN <line>` | jump when the comparison holds; `<op>` is `=`, `<` or `>` |
| `GOTO <line>` | jump to a line |
| `GOSUB <line>` | call a line; `RETURN` resumes behind the `GOSUB` |
| `RETURN` | return from the innermost `GOSUB` |
| `FOR <var> = <term> TO <term>` | count `<var>` up from the first term, in steps of one |
| `NEXT <var>` | step the loop, and go back into it unless the variable has passed the limit |
| `INPUT <var>` | print `? ` and read a number from the keyboard into `<var>` |
| `CLS` | clear the display, cursor to the top left |
| `REM <text>` | comment, at most 36 chars |
| `END` | stop the run and print `DONE.` |

## Keywords

The 20 keywords in the interpreter's keyword table:

| Keyword | Kind | Keyword | Kind |
| --- | --- | --- | --- |
| `RUN` | command | `GOSUB` | statement |
| `LIST` | command | `RETURN` | statement |
| `CLEAR` | command | `FOR` | statement |
| `LET` | statement | `TO` | part of `FOR` |
| `PRINT` | statement | `NEXT` | statement |
| `IF` | statement | `INPUT` | statement |
| `THEN` | part of `IF` | `CLS` | statement |
| `GOTO` | statement | `REM` | statement |
| `END` | statement | `MOD` | operator |
| `ABS` | function | `INT` | function |

Keywords and variable names are case-insensitive; lower case is folded to upper case.

## Expressions

- `*`, `/` and `MOD` are evaluated first, left to right, then `+` and `-`, left to right: `2 + 3 * 4` is `14`, `10 - 2 * 3` is `4`.
- No brackets.
- `MOD` truncates towards zero and keeps the sign of the left operand: `-7 MOD 3` is `-1`.
- Only `LET` takes an operator. Other statements take one bare `<term>`, and anything behind it is ignored without an error: `PRINT A * B` prints `A`.
- `ABS()` and `INT()` take a variable, not an expression.

## Variables and values

- 26 variables, the single letters `A`-`Z`, each a 4 byte IEEE 754 single precision float. All start at 0.
- A name of more than one letter is an error (`AB` is not `A`), apart from `ABS` and `INT`.
- Every value is a float: `LET A = 1 / 3` then `PRINT A` prints `0.333333`; a whole value prints without a decimal point.
- Literals may carry a sign, a decimal point and an exponent: `1.5e-7`, `-.5`.

## Line numbers

- Whole numbers from **1 to 65535**. Line 0 marks a free slot internally and is a syntax error, as is anything above 65535.
- `GOTO`, `GOSUB` and `THEN` targets obey the same range. A target that does not exist is reported at run time as `?UNDEF'D LINE`.
- The program holds **32 lines**, each stored as a 40 byte record. A 33rd line gives `?PROGRAM FULL`.
- `RUN` and `LIST` walk the lines in ascending order, whatever order they were typed in.
- A typed line holds at most 80 chars; further keys are ignored.

## Errors

| Message | Cause |
| --- | --- |
| `?SYNTAX ERROR` | line not understood, including a line number out of range or a statement without a line number |
| `?UNDEF'D LINE` | `GOTO`, `GOSUB` or `THEN` to a line that does not exist |
| `?DIVISION BY ZERO` | `/` or `MOD` by zero; stops the run |
| `?PROGRAM FULL` | all 32 slots are in use |
| `?NEXT WITHOUT FOR` | `NEXT` whose variable is not that of the innermost open `FOR` |
| `?RETURN WITHOUT GOSUB` | `RETURN` with an empty `GOSUB` stack |
| `?FOR NESTING` | more than four nested `FOR` loops |
| `?GOSUB NESTING` | more than eight nested `GOSUB` calls |

## Known limitations

| Not supported | Reason |
| --- | --- |
| string variables `A$`, `LEFT$`, `MID$`, `CHR$` | need a heap and garbage collection; there are 26 fixed four byte cells |
| `DIM` and arrays | the same |
| `INPUT` of several variables, `INPUT "prompt"; var` | the record holds one variable |
| multi-statement lines with `:` | a slot holds one statement and the run loop steps line by line |
| `ON ... GOTO`, `DEF FN`, `READ`/`DATA`/`RESTORE`, `STEP`, `AND`/`OR`/`NOT` | only `LET` takes an expression, and it has no brackets |
| `TAB()`, `SPC()` | `PRINT` would need an ordered item list; the record holds one string and one term |
| statements without a line number (`PRINT 2 + 2` at the prompt) | only `RUN`, `LIST` and `CLEAR` run immediately |
| more than five terms, strings over 29 chars | bounded by the 40 byte line record |
| `<=`, `>=`, `<>` | `IF` compares with `=`, `<` and `>` only |

Other limits:
- `FOR` nests four deep and `GOSUB` eight deep. Both have fixed stacks of their own, separate from the CPU stack.
- `FOR` counts up in steps of one only.
- The display is 20x4 and the interpreter does not work around it:
  - A typed line longer than 20 chars wraps, and backspace stops at the start of a row, so a long line can only be corrected back to its last wrap.
  - `LIST` and a `PRINT` in a loop scroll past faster than they can be read, since the display clears itself every fourth row.
- `CLS` pads the whole grid (the display clears only on its last cell), so it takes a visible moment.
- Keys typed while the interpreter is printing can be lost (see [[Devices]]), which shows up as a syntax error on a line that looks right on screen.

## Implementation notes

- Every table (keywords, program slots, variables, `FOR` and `GOSUB` stacks) is written into memory at startup, since kasm cannot emit data, and every indexed access goes through klib's `mem_peek`/`mem_poke`, since the ISA has no indirect addressing. The memory map is at the top of `examples/basic.kasm`, `0x8100`-`0x899B`.
- Numbers in a stored line are parsed by the interpreter itself, because klib's readers poll the keyboard. `INPUT` is the one statement that reads the keyboard, through `float32_read`. Output goes through `float32_puts`.

## Worked example: Fibonacci

This program prints the first twelve Fibonacci numbers. It uses `REM`, `LET` with an expression, a `FOR`/`NEXT` loop and `PRINT` with a string and a term.

```
10 REM FIBONACCI
20 LET A = 0
30 LET B = 1
40 FOR I = 1 TO 12
50 PRINT "FIB: "; A
60 LET C = A + B
70 LET A = B
80 LET B = C
90 NEXT I
100 END
RUN
```

Line by line:

| Line | Effect |
| --- | --- |
| `10` | comment, skipped at run time |
| `20`, `30` | `A` holds the current number, `B` the next |
| `40` | loop twelve times; the `FOR` frame stores `I`, the limit 12 and line 40 |
| `50` | prints e.g. `FIB: 0` on its own row |
| `60`-`80` | advance the pair: `C = A + B`, `A = B`, `B = C` |
| `90` | `I = I + 1`; back to the line behind `40` while `I` has not passed 12 |
| `100` | stops the run and prints `DONE.` |

The program prints `FIB: 0`, `FIB: 1`, `FIB: 1`, `FIB: 2`, `FIB: 3`, `FIB: 5`, `FIB: 8`, `FIB: 13`, `FIB: 21`, `FIB: 34`, `FIB: 55`, `FIB: 89` in turn. The display holds four rows and clears itself after every fourth, so the final screen reads:

```
FIB: 89
DONE.
>
```

`FIB: 89` is at the top because the display cleared itself after the row holding `FIB: 55`.

To feed the program in from a file instead of typing it, pipe it into stdin. The keyboard reads 20 chars/s, so give the program time to arrive before `RUN`:

```bash
( cat fib.bas; sleep 12; printf 'RUN\n'; sleep 10 ) | bin/kone -b bin/basic.bin
```
