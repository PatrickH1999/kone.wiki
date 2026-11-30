# Assembler (kasm)

`kasm` translates a `.kasm` source file into the flat binary that `kone` boots. It is a two-pass assembler: pass 1 assigns an address to every label, pass 2 emits the machine code, so forward references work. Sources are in `src/kasm/`. For the instructions themselves see [[Instruction-Set]]; for building and flags see [[Building]].

```bash
bin/kasm -D DISP_NCOLS=40 -D DISP_NROWS=24 -i examples/hello.kasm -o bin/hello.bin
```

| Option | Description |
| --- | --- |
| `-i FILE`, `--input FILE` | input assembly source (required) |
| `-o FILE`, `--output FILE` | output binary (required) |
| `-D NAME=VALUE`, `--define NAME=VALUE` | a constant, see [Constants](#constants); repeatable |
| `-h`, `--help` | print help and exit |

## Output

- A flat binary, no header, starting at address `0x0000`. Execution starts at the first byte, so a program begins with `JMP main` when anything (includes, subroutines) comes before its entry point.
- Instruction sizes: 1 byte (no operand), 2 bytes (register, immediate), 3 bytes (memory; address little endian).
- The program may not exceed 65536 bytes.
- Any error aborts with exit status 1 and writes no output file. An error in a source line is reported as `kasm: <file>:<line>: error: <message>`; a file that cannot be opened, a circular include and too deep nesting as `kasm: error: <message>`.

## Line format

```
[label:]... [MNEMONIC [operand]] [// comment]
```

- A line is split on whitespace into tokens. At most **8 tokens** per line (comment tokens do not count).
- Mnemonics are upper case and case-sensitive: `LDI` is valid, `ldi` is `unknown opcode`.
- An instruction takes exactly as many operands as its class requires (0 or 1).
- Blank lines and comment-only lines are ignored.
- Indentation is free. The project style is labels at column 0, instructions indented 4, inline comments from column 21.

## Labels

- Any token ending in `:` is a label definition, e.g. `loop:`. The name is everything before the colon and is case-sensitive.
- A label takes the address of the next instruction. Several labels may precede an instruction, on its own line or the same line: `loop: LDI 1` is valid.
- A label is referenced by its bare name as the operand of a control-flow instruction: `JMP loop`.
- An operand is parsed as a number first, then as a constant, then as a label, so a label spelled like a number can never be referenced. A label with the name of a constant is an error.
- klib convention: entry label `routine`, internal labels `routine__sub` (double underscore).

## Numeric literals

| Format | Example | Value |
| --- | --- | --- |
| decimal | `255` | 255 |
| hexadecimal | `0xFF`, `0XfF` | 255 |
| binary | `0b11111111` | 255 |
| octal | `0o377` | 255 |

Operands are unsigned and range-checked per operand class:

| Class | Instructions | Range |
| --- | --- | --- |
| register | `LDR`, `STR`, `ORR`, `AND`, `XOR`, `ADD` | 0 - 31 (`0x1F`) |
| immediate | `LDI` | 0 - 255 (`0xFF`) |
| memory | `LDM`, `STM`, `JMP`, `JC0`, `JC1`, `JA0`, `JA1`, `CLL` | 0 - 65535 (`0xFFFF`) |

## Constants

`-D NAME=VALUE` defines a constant on the command line; there is no directive for it. A constant stands in for a numeric literal in any operand, `LDI`, `XOR` and `LDM` included, and is range-checked per operand class like the literal it replaces. `NAME` may not read as a number, may be given only once, and `VALUE` takes any literal format up to `0xFFFF`.

klib's display helpers take the grid this way: anything that includes `klib/io/disp.kasm` needs `-D DISP_NCOLS=<columns> -D DISP_NROWS=<rows>`, matching the display it runs on (20 and 4 for the hardware). `make` passes its own `DISP_NCOLS` and `DISP_NROWS`, see [[Building]].

## Comments

- `//` starts a comment that runs to the end of the line.
- `//` must begin its own whitespace-separated token: `LDI 1 // one` is valid, `LDI 1//one` is an error (`operand '1//one' is neither a valid integer, a -D constant nor a known label`).
- There are no block comments, and `;` is not a comment character.

## `.include`

```
.include "../klib/io/disp.kasm"
```

- Inserts the lines of another file at this position. It is the only directive.
- The path is resolved relative to the directory of the **including** file. Quotes are optional.
- Includes nest up to 64 levels. A circular include is an error (`circular include detected`).
- Included code is assembled where it is included, so it must sit where execution cannot fall into it: after a leading `JMP main` (the convention in `examples/` and `tests/klib/`) or behind the program's final halt loop.

## Known limitations

The assembler is deliberately minimal.

| Limitation | Consequence / workaround |
| --- | --- |
| no `.org` | code is always placed flat from address 0; scratch memory is addressed by hand with `LDM`/`STM` |
| no `.equ` | an operand is a literal, a `-D` constant or a label; a constant inside the source is spelled out, e.g. `LDI 246 // 256 - 10` |
| no expressions, no negative literals | write `256 - n` as its computed value |
| labels only in control-flow instructions | `JMP`, `JC0`, `JC1`, `JA0`, `JA1`, `CLL` accept labels; `LDM x` is an error (`LDM does not accept a label operand`) |
| no include guards | only circular includes are caught; a file included twice is assembled twice, takes up memory twice, and every label silently resolves to the second copy. Include either a klib class file or the files under it, never both |
| no `.db` / data emission | no strings or tables in the binary; constants are loaded with `LDI`, tables are written into memory at run time (see the keyword table in `examples/basic.kasm`) |
| duplicate labels | silently accepted; the last definition wins |
| no macros, no local labels | naming convention `routine__sub` keeps labels unique |

## Example program

Prints `0123456789` and stops. It is not in the repository; save it as `examples/digits.kasm` and `make` builds it into `bin/digits.bin`.

```
    JMP main                // address 0 is the entry point

.include "../klib/io/disp.kasm"

main:
    LDI 1
    STR 1                   // R1 = 1, since ADD takes a register
    LDI 48                  // '0'
    STR 0                   // R0 = the char to print

loop:
    LDR 0
    CLL disp_putc           // clobbers R13
    LDR 0
    ADD 1
    STR 0                   // R0 = R0 + 1
    LDI 198                 // 256 - 58 -> A = R0 - ':'
    ADD 0
    JA1 loop                // not past '9' yet

halt:
    JMP halt                // a kone program never halts on its own
```

```bash
bin/kasm -D DISP_NCOLS=40 -D DISP_NROWS=24 -i examples/digits.kasm -o bin/digits.bin
bin/kone -b bin/digits.bin
```

`disp_putc` is described on [[klib]]; the display protocol behind it on [[Devices]].
