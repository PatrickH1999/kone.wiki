# Examples

Every `examples/*.kasm` is built by `make` into `bin/<name>.bin` (see [[Building]]) and run with:

```bash
bin/kone -b bin/<name>.bin
```

`Ctrl-C` ends a run. A program never halts on its own. Add `-t USEC` to slow the CPU down, `-v1` to `-v3` to watch the program counter, the decoded instruction and the registers.

| Example | Demonstrates | klib |
| --- | --- | --- |
| [`hello`](#hello) | calling a klib routine | `io/disp` |
| [`display`](#display) | raw display handshake | - |
| [`keyboard`](#keyboard) | raw keyboard polling, backspace | - |
| [`count`](#count) | 8 bit overflow, compare by adding | `io/disp` |
| [`calculator_int32`](#calculator_int32) | line buffer, parsing, 32 bit integer arithmetic | `io/disp`, `math/int32`, `io/int32_write`, `mem/mem_peek`, `mem/mem_poke` |
| [`calculator_float32`](#calculator_float32) | parsing a float, single precision arithmetic, `^`, `ln`, `exp`, `sqrt` | `io/disp`, `math/int32`, `math/float32`, `io/float32_write`, `mem/mem_peek`, `mem/mem_poke` |
| [`pi`](#pi) | floating point algorithm, scratch memory | `math/float32`, `io/disp`, `io/float32_write` |
| [`basic`](#basic) | a full interpreter | `io/disp`, `math`, `io/int32_write`, `io/float32_write`, `io/float32_read`, `mem`, `str` |
| [`python`](#python) | a compiler to bytecode and the machine that runs it | `io/disp`, `math`, `io/float32_write`, `io/float32_read`, `mem`, `str` |

## `hello`

Prints `Hello, World!` and loops forever. The smallest program here and the one to read first. kasm cannot emit data, so there is no string constant: every char is loaded with `LDI` and pushed with `disp_putc`.

```bash
bin/kone -b bin/hello.bin
```

```
    JMP main                    // address 0: skip over the included code

.include "../klib/io/disp.kasm"

main:
    LDI 72          // 'H'       char goes in the accumulator
    CLL disp_putc   //           push it and wait for the display
    LDI 101         // 'e'
    CLL disp_putc
    ...
hello__done:
    JMP hello__done             // halt
```

## `display`

Cycles endlessly through the printable ASCII chars (32-126) and pushes each to the display, filling the grid row by row. It talks to the display registers directly, without klib, and waits for `R18` to clear before pushing the next char.

```bash
bin/kone -b bin/display.bin -t 20000
```

`-t 20000` slows it enough to follow the wrapping.

```
    LDI 129     // 256 - 127, used below to test "R0 == 127" via overflow
    STR 1
loop:
    LDR 0
    STR 19      // the char
    LDI 1
    STR 18      // push it
display__wait:
    LDR 18
    JA1 display__wait   // the display clears R18 once it has taken the char

    LDI 1
    ADD 0       // A = R0 + 1
    STR 0
    LDR 0
    ADD 1       // A = R0 + 129; wraps to 0 only when R0 == 127
    JA0 wrap
```

## `keyboard`

Echoes what you type. Polls the keyboard set flag `R16`, copies each char to the display and acknowledges it by clearing `R16`. `R1` counts the chars on the display, so backspace erases the last one and is ignored when there is nothing to erase. DEL (127) is folded into BS (8), since terminals send either. Press some keys.

```bash
bin/kone -b bin/keyboard.bin
```

```
loop:
    LDR 16          // keyboard set flag
    JA0 loop        // no key yet -> keep polling
    LDR 17          // the char
    STR 2

    LDI 129         // 256 - 127 -> the char is DEL
    ADD 2
    JA1 keyboard__test_bs
    LDI 8
    STR 2           // DEL -> treat as BS
    ...
keyboard__ack:
    LDI 0
    STR 16          // acknowledge the key
    JMP loop
```

Note that this example writes `R18` and does not wait for it to clear. Typing is slow enough for that to work.

## `count`

Counts a byte up in `R0` forever and prints it in decimal, one number per row, from 0 to 255 and round again. The counting uses no klib: one `ADD` against a register holding 1, wrapping on the ISA's own 8 bit overflow. Digits are recovered without a division: `put_place` subtracts a place value (100, then 10) as long as it fits, which on this ISA means adding `256 - place` and reading the carry. Leading zeros are suppressed.

```bash
bin/kone -b bin/count.bin -vvv
```

`-vvv` shows `R0` in the register dump.

```
put_place:
    LDI 0
    STR 6           // the digit
put_place__loop:
    LDR 4           // R4 = 256 - place
    ADD 3           // R3 - place; carry set only while the place still fits
    JC0 put_place__done
    STR 3           // keep the difference
    LDI 1
    ADD 6
    STR 6           // one more in this place
    JMP put_place__loop
```

## `calculator_int32`

An interactive 32 bit signed integer calculator, range -2147483648 to 2147483647.

A line is echoed and buffered as it is typed, 18 chars at most, and parsed only once Enter ends it. Backspace takes back the last char. These are the lines it takes; anything else, `++5` or `abc` or a number with something behind it, prints `?ERR`, the way Commodore BASIC reports an error, and keeps the accumulator.

- A number, `[-] digits`, replaces the accumulator.
- `+`, `-`, `*`, `/` or `^` followed by a number applies that operator.
- An empty line prints the accumulator again.
- A line starting with `-` is always the operator, never a sign; a negative accumulator is entered as `0`, then `-5`, and `--5` adds 5.
- `^` is a power by repeated multiplication (`int32_pow`): `A ^ 0 = 1`, the result wraps like `*`, and a negative exponent prints `?ERR`. It costs one multiplication per unit of the exponent.
- Division by zero prints `?ERR`.
- A result stays on screen until the next key, which opens the line under it, or clears the display once the four rows no longer hold a line and its result.

```bash
bin/kone -b bin/calculator_int32.bin
```

Type, e.g., `1000`, then `/8`, or `2`, then `^10`.

klib's `int32_div` is unsigned, so the example makes both operands positive, divides and negates the quotient if exactly one was negative.

`int32_read` reads the keyboard itself, which a line parsed after Enter rules out, so the buffer at `0x8060` is written with `mem_poke` and read back through a parse index with `mem_peek`. Every pattern is a matter of peeking at the char under the index and stepping over it; a line is complete when the peek hits the null behind it:

```
calculator_int32__peek:
    LDM 0x8046      // the parse index
    STR 12
    LDI 0x60
    ADD 12
    STR 12
    LDI 0x80
    STR 13
    JMP mem_peek    // its RET returns to this routine's caller
```

It also uses a tail jump into klib. `JC1 disp_cls` / `JMP disp_nl` jump rather than call, so the `RET` of the klib routine returns to the caller of `calculator_int32__newline`:

```
calculator_int32__newline:
    LDM 0x8022      // klib's display row
    STR 13
    LDI 254         // 256 - 2; carry set only on the last two rows
    ADD 13
    JC1 disp_cls    // both end in RET, so both return to this routine's caller
    JMP disp_nl
```

## `calculator_float32`

The same calculator on IEEE 754 single precision values, magnitude about 1.2e-38 to 3.4e38, printed with six significant digits. It reads a line the same way and answers anything it does not take with `?ERR`.

- Numbers take the shape `[-] digits [ . digits ] [ (e|E) [+|-] digits ]`, with a digit on at least one side of the point: `1.5e-7`, `.5`, `2.`.
- `^` (`float32_pow`) takes any exponent, so `2 ^ 0.5` is `1.41421` and `4 ^ 2.5` is `32`. A negative base needs an integer exponent and zero a non-negative one; anything else prints `?ERR`.
- `ln(number)`, `exp(number)` and `sqrt(number)` replace the accumulator with `float32_ln`, `float32_exp` or `float32_sqrt` of the number; `ln()`, `exp()` and `sqrt()` apply the function to the accumulator. The `)` is required. `ln` of zero or a negative, `sqrt` of a negative and an `exp` beyond the range print `?ERR`.
- Division by zero would give an infinity, which klib does not carry through its arithmetic, so it prints `?ERR`.

```bash
bin/kone -b bin/calculator_float32.bin
```

Type, e.g., `1.5`, then `*2.0`, then `+0.25`, or `ln(100)`, or `2`, then `^0.5`, then `ln()` for `=0.346574`, or `sqrt(2)`.

`float32_read` reads the keyboard, so the number is parsed out of the buffer here, the way that routine does it: the digits are folded into an integer of nine digits at most, every digit beyond that and every kept digit behind the point moves a decimal exponent, and `float32_from_int32` and `float32_pow10` turn the two into the value, scaling in chunks of `10^22`.

A zero divisor is detected with the sign bit masked off, so both +0 and -0 count:

```
    LDI 0x7F
    STR 12
    LDR 7
    AND 12          // top byte of B without its sign
    STR 12
    LDR 4
    ORR 5
    ORR 6
    ORR 12
    JA0 calculator_float32__err
```

## `pi`

Approximates π the way Archimedes did, by doubling the corner count of a polygon inscribed in the unit circle. Starting from the hexagon (side 1), each doubling turns a side `s` into the side `s'` of the polygon with twice as many corners:

```math
s' = \frac{s}{\sqrt{2 + 2\sqrt{1 - (s/2)^2}}}
```

Half the perimeter is printed after every doubling: ten lines from the 12-gon (`=3.10583`) to the 6144-gon (`=3.14159`). The square roots come from klib's `float32_sqrt`.

```bash
bin/kone -b bin/pi.bin
```

The recurring idiom is shuttling 4 byte values between klib's operand and result registers and scratch memory, since every float32 call clobbers `R0`-`R7`:

```
    LDM 0x8040      // s, stored LSB first at 0x8040 - 0x8043
    STR 0
    LDM 0x8041
    STR 1
    LDM 0x8042
    STR 2
    LDM 0x8043
    STR 3
    CLL pi__a_to_b  // B = A
    CLL float32_mul // C = s^2
    CLL pi__c_to_a  // A = C, ready for the next call
```

## `basic`

A BASIC interpreter with the keyboard as terminal and the display as screen: 26 float variables, 32 program lines, `LET`/`PRINT`/`IF`/`GOTO`/`GOSUB`/`FOR`/`INPUT` and more. It has its own page: [[BASIC]].

```bash
bin/kone -b bin/basic.bin
```

The ISA has no indirect addressing, so every access into the program slots goes through klib's `mem_peek`/`mem_poke` with a computed address in `R12`/`R13`:

```
basic__slot_ptr:
    STR 12          // offset within the slot
    LDM 0x8296      // slot address, low byte
    STR 0
    LDR 12
    ADD 0
    STR 12          // R12 = low byte of slot + offset
    LDM 0x8297
    STR 13          // R13 = high byte
    JC0 basic__slot_ptr__done  // only ADD touches the carry
    LDI 1
    ADD 13
    STR 13          // carry into the high byte
basic__slot_ptr__done:
    RET

basic__slot_get:
    CLL basic__slot_ptr
    CLL mem_peek    // A = M[R13:R12]
    RET
```

## `python`

A Python REPL with the keyboard as terminal and the display as screen: float variables, `if`/`while`/`for`, and functions with recursion. It has its own page: [[Python]].

```bash
bin/kone -b bin/python.bin
```

kasm cannot emit data, so a keyword is stored as a run of `LDI` instructions behind a call, and `py__is` reads it through its own return address. `CLL` pushes that address low byte first, so the first `POP` gives the high byte:

```
py__is:
    POP
    STM 0x8232      // the return address, high byte first
    POP
    STM 0x8233
    ...             // compare the word with the operand of every LDI
                    // up to the first other opcode, then return there

    CLL py__is
    LDI 119         // 'w'
    LDI 104         // 'h'
    LDI 105         // 'i'
    LDI 108         // 'l'
    LDI 101         // 'e'
    JA1 py__lex__word__done
```

