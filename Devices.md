# Devices

kone has two devices, a keyboard and a 20x4 character display, each reached through two registers. In the VM both run as their own process beside the CPU and share the register file with it (see [[Architecture]]); sources are `src/kone/keyboard_functions.c` and `src/kone/display_functions.c`.

| Register | Device | Direction | Meaning |
| --- | --- | --- | --- |
| `R16` | keyboard | device sets, program clears | set flag: 1 = a char is waiting |
| `R17` | keyboard | device writes | the received char |
| `R18` | display | program sets, device clears | set flag: 1 = push the char in `R19` |
| `R19` | display | program writes | the char to push |

## Keyboard

The keyboard process puts the terminal into non-canonical mode without echo and reads **one byte** from stdin every 50 ms (20 Hz), but only while `R16` is 0. When a byte arrives:

1. CR (13) is normalized to LF (10).
2. The byte is written to `R17` if it is in 32-255, or is backspace (8), or is Enter (10). Every other byte is written as a space (32).
3. `R16` is set to 1.

| Byte received | Value in `R17` |
| --- | --- |
| 32-126 (printable ASCII) | unchanged |
| 127 (DEL) | 127 |
| 128-255 | unchanged |
| 8 (BS) | 8 |
| 10 (LF) or 13 (CR) | 10 |
| anything else (0-7, 9, 11, 12, 14-31) | 32 |

Consequences:
- **Backspace** arrives as 8 or 127, depending on the terminal. Handle both.
- **Enter** always arrives as ASCII 10.
- Tab and Escape arrive as spaces; an escape sequence (arrow keys) arrives as a space followed by its remaining chars, one per poll.
- Multi-byte UTF-8 chars arrive as one byte per poll, each passed through unchanged (128-255).
- Input waits for the program. Until it acknowledges a char by clearing `R16`, the keys behind it stay in the terminal's buffer, as on the hardware, so a key pressed while the program is busy is not lost.
- Piped stdin is read the same way, at 20 chars/s.

### Protocol

1. Poll `R16` until it is nonzero.
2. Read the char from `R17`.
3. Write 0 to `R16` to acknowledge.

```
loop:
    LDR 16          // keyboard set flag
    JA0 loop        // no key yet -> keep polling
    LDR 17          // the char
    STR 2
    LDI 0
    STR 16          // acknowledge
```

## Display

A 20 column x 4 row character grid, the geometry of the LCD2004 (HD44780) module the hardware is built for. The VM takes its grid from `DISP_NCOLS` and `DISP_NROWS` in the `Makefile` (see [[Building]]); the rules below hold for any size. The display has a write-only cursor: a program cannot read the cursor position or the grid contents back.

The display process checks `R18` every 0.5 ms (2000 Hz). When `R18` is nonzero it takes the char from `R19`, pushes it to the grid and clears `R18`. It redraws the terminal every 50 ms (20 Hz).

### Protocol

1. Write the char to `R19`.
2. Write 1 to `R18`.
3. Poll `R18` until it is 0 before pushing the next char.

Step 3 is mandatory. The display runs on its own schedule, not per instruction; a program that pushes the next char before `R18` is back at 0 overwrites `R19` before the display has seen it.

```
    LDR 0
    STR 19          // the char
    LDI 1
    STR 18          // push it
wait:
    LDR 18
    JA1 wait        // the display clears R18 once it has taken the char
```

### Cursor and wrapping

| Char pushed | Effect |
| --- | --- |
| backspace (8) | column > 0: step back one cell and clear it. Column 0: nothing (the row above is not reachable) |
| anything else | written to the cursor cell, cursor advances one column |

When a char lands on the last column:
- **any row but the last**: the cursor moves to column 0 of the next row, and that row is cleared.
- **the last row** (the last cell of the grid): the whole display is cleared and the cursor returns to row 0, column 0. The char written to the last cell is cleared with it.

There is no newline and no clear command:
- A newline is done by padding the row with spaces (`disp_nl` in [[klib]]).
- A clear is done by padding up to the last cell (`disp_cls`), up to one handshake per cell.
- ASCII 10 pushed to the display is not a newline; it occupies a cell like any other char.

### Rendering

Only chars 32-126 are rendered. Any other value (including 0 for a cleared cell) occupies its cell but renders blank.

The terminal output switches to the alternate screen and hides the cursor, unless `-l` is given. Every frame then starts with `\033[3J\033[H\033[2J`, followed by the rows of the grid and, depending on `-v`, the CPU state (see [[Building]]).

### Using the display from klib

The display has no readable cursor, so klib's `disp_putc`, `disp_bs`, `disp_nl` and `disp_cls` track it themselves: column at `0x8000`, row at `0x8022`. A program that uses these routines must not write `R18`/`R19` directly, or the tracked position drifts from the real one. See [[klib]].

## Known issues

- The processes share the CPU struct without a lock. The handshakes on `R16`-`R19` are ordered (acquire/release), but at `-v1` and up the status line is read while the CPU writes it and can mix two cycles.
