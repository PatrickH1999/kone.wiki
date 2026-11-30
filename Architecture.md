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

## Overview

The VM runs the machine as three processes over one shared CPU struct, with the two devices reaching the CPU through four of its registers. The block diagram of the CPU is at the end of this page.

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

The stack pointer (`R22`/`R23`) is initialized to `65536 - DISP_NCOLS * DISP_NROWS - 1`, `0xFC3F` for the default 40x24 grid and `0xFFAF` for the hardware's 20x4: the top of memory is reserved for a block the size of the display grid. The stack grows **down**:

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
| `0x8040`-`0x80FF` | program scratch (klib tests, `pi`, both calculators) |
| `0x8100`-`0x899B` | claimed by `examples/basic.kasm` |
| `0x8100`-`0xEFFF` | claimed by `examples/python.kasm` (see [[Python]]) |
| `0xFC3F` (20x4: `0xFFAF`) | stack top, grows down |
| `0xFC40`-`0xFFFF` (20x4: `0xFFB0`-`0xFFFF`) | reserved, display-sized block |

In the Logisim circuit (`logisim/`) memory is ROM below `0x8000` and RAM above it, so a write below `0x8000` is dropped there while the VM honours it. Nothing in `klib` or `examples/` writes below `0x8000`.

## VM process model

`kone` runs three `fork`ed processes over one shared `mmap`ed CPU struct, with no locking:

| Process | Rate |
| --- | --- |
| CPU | as fast as possible (or `-t USEC` per fetched byte) |
| display | polls `R18` at 2000 Hz, redraws at 20 Hz |
| keyboard | reads one byte from stdin at 20 Hz |

The `R18` handshake is the only synchronization between them. See [[Devices]].

## Block diagram

`logisim/` and `kicad/` build the same architecture in hardware: the diagram below is that machine, the six blocks of `logisim/kone.circ`, which are also the six boards of the stack. It is microcoded, so the instruction set is a microprogram rather than wired logic, and every register in the table above is an entry of the one register file.

![The kone CPU: MAR, memory and io with the keyboard and display registers above the 8 bit internal data bus; below it the T and T2/CY latches, the RSRC mux and the ALU, the sequencer, timing and control with CLK and NRES, and the register file of R0-R31 with SP, I, A, F, IR and PC, addressed through the AL latch](kone-architecture.svg)

Thick gray arrows are data, 8 bit unless marked; thin black arrows are control. The labels are the net and chip names of `build_kone.py`.

### Bus

The band across the middle, the 8 Bit Internal Data Bus, is the output of a four way mux rather than a tri-state bus. `BSRC`, two bits of the control word, picks what drives it:

| `BSRC` | Bus source |
| --- | --- |
| `REG` | the register file's output, or `io`'s for `R16`-`R19` |
| `MEM` | memory, at the address in `MAR` |
| `ALU` | the ALU result |
| `LIT` | `LIT`, the microstep's literal byte (`LIT 8`) |

Every latch, register and memory cell is loaded from the bus, at the clock edge of a microstep whose control word sets its write strobe.

### ALU and its latches

`T`, `T2`, `CY` and `AL` are latches the ISA does not name.

- The `T latch` is the ALU's left input (`ALU left`), loaded from the bus by `TW`. The microcode still copies `A` into `I` before an operation, as the VM does, but the ALU reads `T`.
- `T2` is loaded from the bus by `T2W` and holds the register operand of `ORR`, `AND`, `XOR` and `ADD`.
- The `RSRC mux` picks the ALU's right input: `REG` (the register file's output), `LIT`, `CY` (the carry as the byte 0 or 1) or `T2`.
- `AOP` is the operation, taken from the control word. Its values are the ISA's opcodes (`ADD AND ORR XOR NOT BSL BSR BRL BRR`), and `0x00` passes `T` through, which is how a register to register move goes through the ALU.
- The `CY` latch takes the ALU's carry out `C` on `CYW`. The `ADD` microcode then clears bit 0 of `F` and ORs `CY` into it (`C → CY (→ F0)`), so only `ADD` reaches the architectural carry `F0` (see [[Instruction-Set]]). The microcode also uses `CY` on its own, to carry into the high byte when it increments `PC` or `SP`.

### Register file and io

`regfile 32 × 8` holds `R0`-`R31`, with `SP`, `I`, `A`, `F`, `IR` and `PC` at the indices of the [Register file](#register-file) table. It has one address port, the 5 bit register select (`ADDR 5`). `ASEL` picks what drives it: `RA`, the register index in the control word (`µcode RA`), or the `AL latch`, which `ALW` loads from the bus while `IR[1]` is on it, so `LDR`, `STR`, `ORR`, `AND`, `XOR` and `ADD` reach the register their operand names. `RW` writes the bus into the selected register. With one port a microstep reads at most one register and writes at most one, so a register to register move takes two: `T` from the source, then the ALU's pass-through into the destination.

`R16`-`R19`, the device registers (keyboard: `R16` `R17`, display: `R18` `R19`, see [[Devices]]), live in `io`, which shadows the register file: for those four indices `io` answers the read and takes the `RW` write instead. Their nine lines out and nine lines in cross the backplane to the keyboard and display.

### Memory

`MAR (16 bit)` is the memory address register, two latches that `MLW` and `MHW` load from the bus, low byte first. Its 16 bit output (`ADDR 16`) addresses memory, which drives `MEM` onto the bus and writes the bus into the addressed cell on `MEMW`. The 64 KiB are a 32K ROM (`0x0000`-`0x7FFF`) holding the program and a 32K RAM (`0x8000`-`0xFFFF`) for data and the stack. `MEMW` is gated with address bit 15, so writes to the ROM half are dropped (see [Memory map](#memory-map)).

### Sequencer

`µPC` is the microprogram counter, a latch holding the address of the current microstep. Its output, `µADDR`, addresses the control ROMs, whose 256 bytes each give the microprogram 256 steps. At every clock `µPC` loads the next address, which is one of:

- `NEXT`, the control word's next address: the step after this one unless the microcode names another;
- `ALT`, the control word's alternative address, taken instead when the step's condition holds;
- an entry point, the first microstep of an instruction, from a dispatch ROM.

The condition is three bits of the control word. All but `CY`/`NCY` test the bus (`opcode · conditions`), which the step fills by reading a register:

| Condition | Holds when | Used by |
| --- | --- | --- |
| none | never, the step goes to `NEXT` | most steps |
| `Z` | the bus is 0 | `JA0`, reading `A` |
| `NZ` | the bus is not 0 | `JA1` |
| `C1` | bit 0 of the bus is 1 | `JC1`, reading `F` for `F0` |
| `C0` | bit 0 of the bus is 0 | `JC0` |
| `CY` | the `CY` latch is 1 | decrementing `SP`: no borrow, so the high byte stays |
| `NCY` | the `CY` latch is 0 | unused by the microprogram |
| `ISM` | bits 7-5 of the bus are `001`, the memory operand opcodes `0x20`-`0x3F` | the fetch, to read `IR[2]` |

Dispatch A and dispatch B (`opcode → entry`) are two more 256 byte ROMs, addressed by the bus while a step reads `IR[0]`. The fetch reads the opcode into `IR[0]` and dispatches through A: an instruction without operands goes straight to its entry point, one with operands to the step that fetches `IR[1]`. That step branches on `ISM` to fetch `IR[2]`, and either way ends in dispatch B, which gives the entry point. An opcode the ISA does not define dispatches to `BAD`, a step that jumps to itself, where the VM exits with `Error: invalid opcode N`.

### Control word

Timing and control is the control word: seven 256 byte ROMs, all addressed by `µADDR`, one byte each per microstep.

| ROM | Holds |
| --- | --- |
| `uLIT` | `LIT` |
| `uAOP` | `AOP` |
| `uNEXT` | `NEXT` |
| `uALT` | `ALT` |
| `uWE` | the write strobes, one bit each: `RW`, `TW`, `T2W`, `ALW`, `MLW`, `MHW`, `MEMW`, `CYW` |
| `uSEL` | `RA` (5 bits), `ASEL`, `BSRC` (2 bits) |
| `uMISC` | `RSRC` (2 bits), the condition (3 bits), dispatch on/off, dispatch A or B |

### Clock and reset

`CLK` goes to every clocked block, through one Schmitt buffer per board: each latch loads on it, so one clock is one microstep. It comes from a 1 MHz can oscillator, or from a header for single stepping. `NRES` comes from a power-on RC. While `NRES` is low the next address is forced to 0, the first step of `BOOT`, which then does what `cpu_reset()` does: every register and the RAM to 0, `SP` to `0xFFAF`, the value for its 20x4 display (see [Stack](#stack)), then the fetch. A latch or an SRAM powers up at random, so `BOOT` writes all of it, some 99,000 clocks. The ROM half of memory is where the circuits differ from the VM.

The generators are [`logisim/python/build_kone.py`](https://github.com/PatrickH1999/kone/blob/release/logisim/python/build_kone.py) and [`kone_microcode.py`](https://github.com/PatrickH1999/kone/blob/release/logisim/python/kone_microcode.py); [`logisim/README.md`](https://github.com/PatrickH1999/kone/blob/release/logisim/README.md) describes the circuits and [`kicad/README.md`](https://github.com/PatrickH1999/kone/blob/release/kicad/README.md) the boards, the bridge and its pin map.
