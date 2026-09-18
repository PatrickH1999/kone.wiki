# Architecture

The __kone__ CPU is an 8 bit accumulator machine with a 16 bit address space. Everything below is taken from the VM in `src/kone/`, which is the reference implementation. See [[Instruction-Set]] for the instructions and [[Devices]] for the I/O registers.

## General features

| Feature | Value |
| --- | --- |
| Data bus | 8 bit |
| Address bus | 16 bit |
| RAM | 64 KiB (`0x0000`-`0xFFFF`) |
| Registers | 32 x 8 bit (`R0`-`R31`) |
| Flags | 1 (carry, `F0`) |
| Instruction length | 1, 2 or 3 bytes |
| Byte order of addresses | little endian (low byte first) |

## Schematic

```
  +----------------------------+            +--------------------------------+
  | keyboard                   |            | display                        |
  +----------------------------+            +--------------------------------+
  | stdin, 1 byte per poll     |            | 20 x 4 chars                   |
  | 20 Hz                      |            | poll 2000 Hz, draw 20 Hz       |
  +----------------------------+            +--------------------------------+
       | R17 char                                ^ R19 char
       | R16 set = 1                             | R18 set = 1, cleared to 0
       v                                         |
+------+-----------------------------------------+-----------------------------+
| CPU                                                                          |
|                                                                              |
|  +--------------------------------------+  +------------------------------+  |
|  | register file             32 x 8 bit |  | control                      |  |
|  +--------------------------------------+  +------------------------------+  |
|  | R0 -R15  general purpose             |  | fetch                        |  |
|  | R16-R19  device registers            |  |   IR[0] = M[PC], PC + 1      |  |
|  | R20-R21  unused                      |  |   IR[1], IR[2] if the        |  |
|  | R22-R23  SP    stack pointer         |  |   opcode flags ask for them  |  |
|  | R24      I     ALU left input        |  | decode                       |  |
|  | R25      A     accumulator           |  |   IR[0] -> operation         |  |
|  | R26      F     F0 = carry            |  | execute                      |  |
|  | R27-R29  IR    instruction register  |  |   one ALU operation          |  |
|  | R30-R31  PC    program counter       |  +------------------------------+  |
|  +--------------------------------------+                                    |
|      | I (a copy of A)  | R[n]        ^                                      |
|      v                  v             | A, and F0 on ADD                     |
|  +---+------------------+-------------+-+                                    |
|  | ALU    NOT BSL BSR BRL BRR           |                                    |
|  |        ORR AND XOR ADD               |                                    |
|  +--------------------------------------+                                    |
|                                                                              |
+------+--------------------------+-----------------------+--------------------+
       |                          ^                       |
       | address 16 bit           | read 8 bit            | write 8 bit
       | PC, SP, IR[1] IR[2]      | IR, A, PC             | A, PC
       v                          |                       v
+------------------------------------------------------------------------------+
|  memory        64 KiB x 8 bit        M[0x0000] - M[0xFFFF]                   |
+------------------------------------------------------------------------------+
```

The blocks above are the whole machine: one register file, one ALU, memory, and the two devices that reach the CPU through four of its registers.

- Every register the ISA names is an ordinary register file entry, so `PC`, `SP`, `IR`, `I`, `A` and `F` are addressed by the same 5 bit index as `R0`-`R15`.
- The left input of an ALU operation is always `I`, a copy of `A` taken before the operation. The two-operand ones (`ORR`, `AND`, `XOR`, `ADD`) take their right input from the register named by `IR[1]`. The result goes to `A`, and only `ADD` writes the carry `F0`.
- Memory carries the fetch (`M[PC]` into `IR`), the stack (`M[SP]` for `PSH`, `POP`, `CLL`, `RET`) and the address operand instructions (`LDM`, `STM`, the jumps and `CLL`). Addresses are little endian, low byte first.
- `R16`-`R19` are the device registers. The keyboard writes `R17` and sets `R16`; the program writes `R19` and sets `R18`, and the display clears `R18` once it has taken the char. See [[Devices]].

## Register file

All 32 registers live in one register file and are addressed by a 5 bit index. The architectural registers are ordinary registers: `LDR` and `STR` reach every one of them, so `LDR 26` reads the flags and `LDR 25` reads the accumulator.

| Register | Name | Purpose |
| --- | --- | --- |
| `R0`-`R15` | - | general purpose |
| `R16` | keyboard set | 1 once a key has been received; the program writes 0 to acknowledge (see [[Devices]]) |
| `R17` | keyboard char | the received char |
| `R18` | display set | the program writes 1 to push a char; the display clears it once taken |
| `R19` | display char | the char to push |
| `R20`-`R21` | - | unused |
| `R22` | `SP[0]` | stack pointer, low byte |
| `R23` | `SP[1]` | stack pointer, high byte |
| `R24` | `I` | ALU input buffer (left operand) |
| `R25` | `A` | accumulator |
| `R26` | `F` | flags (`F7`-`F0`); only `F0`, the carry, is used; `F7`-`F1` are unused |
| `R27` | `IR[0]` | instruction register: opcode |
| `R28` | `IR[1]` | instruction register: first operand byte |
| `R29` | `IR[2]` | instruction register: second operand byte |
| `R30` | `PC[0]` | program counter, low byte |
| `R31` | `PC[1]` | program counter, high byte |

On reset every register and every memory cell is zero, except the stack pointer and the program counter (below).

## Arithmetic Logic Unit (ALU)

| Buffer | Register | Role |
| --- | --- | --- |
| `I` | `R24` | input (left); holds a copy of `A` during an operation |
| `A` | `R25` | accumulator; output of every operation |
| `C` | `F0` (bit 0 of `R26`) | carry out |

The input buffer `I` prevents a simultaneous read and write of the accumulator. Before an operation that uses `A` as an operand (`NOT`, `BSL`, `BSR`, `BRL`, `BRR`, `ORR`, `AND`, `XOR`, `ADD`), `A` is copied to `I`, which is wired to the left ALU input; the operand register selected by the instruction is wired straight to the right input, and the result is written to `A`. `LDR`, `LDI` and `LDM` load `A` directly and leave `I` alone.

Carry rules:
- **Only `ADD` writes the carry.** It is set on unsigned overflow (`A + R > 255`) and cleared otherwise.
- `NOT`, the shifts and rotations, `ORR`, `AND`, `XOR` and all loads leave it untouched.
- `BSL`/`BSR` are logical shifts: the bit shifted out is lost, not moved into the carry.

There is no subtract and no compare instruction. Both are done by adding the two's complement, e.g. `LDI 246` (256 - 10) / `ADD 3` / `JA0 equal` tests `R3 == 10`, and a `JC1` after the same `ADD` tests `R3 >= 10`.

## Stack

The stack pointer (`R22`/`R23`) is initialized to `0xFFAF`, i.e. `65536 - 20 * 4 - 1`: the top 80 bytes of memory (`0xFFB0`-`0xFFFF`) are reserved for a block the size of the 20x4 display. The stack grows **down**:

| Instruction | Effect |
| --- | --- |
| `PSH` | `SP = SP - 1`, then `M[SP] = A` |
| `POP` | `A = M[SP]`, `M[SP] = 0`, then `SP = SP + 1` |
| `CLL addr` | `M[SP - 1] = PC low`, `M[SP - 2] = PC high`, `SP = SP - 2`, `PC = addr` |
| `RET` | `PC high = M[SP]`, `PC low = M[SP + 1]` (both cells zeroed), `SP = SP + 2` |

The address pushed by `CLL` is the one behind the 3 byte `CLL` instruction. `CLL`/`RET` and `PSH`/`POP` share one stack, so pushes and pops must balance across a call. There is no overflow check.

## Program counter

- The binary is loaded flat at address `0x0000` and `PC` starts at `0x0000`.
- `PC` is incremented once per byte fetched: the opcode, then one or two operand bytes, depending on the opcode flags (see [[Instruction-Set]]). It wraps from `0xFFFF` to `0x0000`.
- Jumps and calls overwrite both `PC` bytes with the operand after the fetch.
- The VM's cycle counter (`-v1`) counts fetched bytes, and `-t USEC` sleeps once per fetched byte.
- An undefined opcode terminates the VM with `Error: invalid opcode N`.
- A program never halts on its own; programs end in a jump to themselves (`halt: JMP halt`).

## Memory map

The VM treats all 64 KiB as RAM. The layout below is the convention `klib` and the examples follow:

| Range | Use |
| --- | --- |
| `0x0000`- | program, assembled flat from 0 |
| `0x8000`-`0x803F` | klib scratch memory (full map in `klib/io/disp.kasm`, see [[klib]]) |
| `0x8040`-`0x80FF` | program scratch (klib tests, `pi`, `calculator_float32`) |
| `0x8100`-`0x899B` | claimed by `examples/basic.kasm` |
| `0xFFAF` | stack top, grows down |
| `0xFFB0`-`0xFFFF` | reserved, display-sized block |

In the Logisim circuit (`logisim/`) memory is ROM below `0x8000` and RAM above it, so a write below `0x8000` is dropped there while the VM honours it. Nothing in `klib` or `examples/` writes below `0x8000`.

## VM process model

`kone` runs three `fork`ed processes over one shared `mmap`ed CPU struct, with no locking:

| Process | Rate |
| --- | --- |
| CPU | as fast as possible (or `-t USEC` per fetched byte) |
| display | polls `R18` at 2000 Hz, redraws at 20 Hz |
| keyboard | reads one byte from stdin at 20 Hz |

The `R18` handshake is the only synchronization between them. See [[Devices]].
