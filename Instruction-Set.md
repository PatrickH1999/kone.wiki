# Instruction set

24 instructions, one opcode byte each, followed by zero, one or two operand bytes. The operand type is encoded in the opcode itself. Opcodes as in `src/kone/cpu_functions.h` and `src/kasm/isa.c`. Registers and flags are described on [[Architecture]]; kasm syntax on [[Assembler]].

## Opcode flag decoding

The decoder looks for the **first set bit** of the opcode, scanning from bit 7 down. Its position determines what kind of operand follows and how many bytes the fetch reads:

| First set bit | Opcode pattern | Operand | Instruction length |
| --- | --- | --- | --- |
| 7 | `1CCC 0000` | register | 2 bytes: `1CCC 0000` \| `000R RRRR` |
| 6 | `01CC CCCC` | 8 bit immediate | 2 bytes: `01CC CCCC` \| `IIII IIII` |
| 5 | `001C CCCC` | 16 bit memory address | 3 bytes: `001C CCCC` \| `MMMM MMMM` (low) \| `MMMM MMMM` (high) |
| 4 | `0001 CCCC` | virtual opcode (register) | 2 bytes: `0001 CCCC` \| `0000 RRRR` |
| 3-0, or none | `0000 CCCC` | none | 1 byte |

Notes:
- For register opcodes the VM masks the opcode with `0xF0` and the operand with `0x1F`, so only the top nibble selects the instruction and only 5 operand bits select the register.
- Memory operands are little endian: kasm emits the low byte first.
- The virtual opcode class is decoded by the fetch (one operand byte is read), but no instruction is defined in it.

In the tables, `R` is the register given as operand, `A` the accumulator, `M[x]` the memory cell at `x`, `C` the carry flag.

## Operations with no operand

| Mnemonic | Opcode | Hex | Description |
| --- | --- | --- | --- |
| `NOP` | `0000 0000` | `0x00` | do nothing |
| `NOT` | `0000 0001` | `0x01` | `A = ~A` |
| `BSL` | `0000 0100` | `0x04` | `A = A << 1` (logical, bit 7 lost) |
| `BSR` | `0000 0101` | `0x05` | `A = A >> 1` (logical, bit 0 lost) |
| `BRL` | `0000 0110` | `0x06` | rotate `A` left by one (bit 7 into bit 0) |
| `BRR` | `0000 0111` | `0x07` | rotate `A` right by one (bit 0 into bit 7) |
| `PSH` | `0000 1000` | `0x08` | push `A`: `SP = SP - 1`, `M[SP] = A` |
| `POP` | `0000 1001` | `0x09` | pop into `A`: `A = M[SP]`, `M[SP] = 0`, `SP = SP + 1` |
| `RET` | `0000 1010` | `0x0A` | pop the 16 bit return address into `PC` |

## Operations with register operand

| Mnemonic | Opcode (byte 0) | Hex | Byte 1 | Description |
| --- | --- | --- | --- | --- |
| `LDR` | `1000 0000` | `0x80` | `000R RRRR` | `A = R` |
| `STR` | `1001 0000` | `0x90` | `000R RRRR` | `R = A` |
| `ORR` | `1100 0000` | `0xC0` | `000R RRRR` | `A = A \| R` |
| `AND` | `1101 0000` | `0xD0` | `000R RRRR` | `A = A & R` |
| `XOR` | `1110 0000` | `0xE0` | `000R RRRR` | `A = A ^ R` |
| `ADD` | `1111 0000` | `0xF0` | `000R RRRR` | `A = A + R`, `C` = unsigned overflow |

`ADD` is the only instruction that writes the carry.

## Operations with immediate operand

| Mnemonic | Opcode (byte 0) | Hex | Byte 1 | Description |
| --- | --- | --- | --- | --- |
| `LDI` | `0100 0000` | `0x40` | `IIII IIII` | `A = imm` |

## Operations with memory operand

| Mnemonic | Opcode (byte 0) | Hex | Bytes 1-2 | Description |
| --- | --- | --- | --- | --- |
| `LDM` | `0010 0000` | `0x20` | address | `A = M[addr]` |
| `STM` | `0010 0001` | `0x21` | address | `M[addr] = A` |
| `JMP` | `0010 1000` | `0x28` | address | `PC = addr` |
| `JC0` | `0010 1001` | `0x29` | address | jump if `C = 0` |
| `JC1` | `0010 1010` | `0x2A` | address | jump if `C = 1` |
| `JA0` | `0010 1100` | `0x2C` | address | jump if `A = 0` |
| `JA1` | `0010 1101` | `0x2D` | address | jump if `A ≠ 0` |
| `CLL` | `0011 0000` | `0x30` | address | push `PC` (address of the next instruction), `PC = addr` |

There is no register indirect addressing: `LDM` and `STM` take an absolute address only. A computed address needs klib's `mem_peek`/`mem_poke`, which write an `LDM`/`STM` with the patched address into scratch memory and `CLL` it (see [[klib]]).

## Common idioms

| Goal | Code |
| --- | --- |
| `A = R - k` | `LDI <256-k>` / `ADD R` |
| test `R == k` | `LDI <256-k>` / `ADD R` / `JA0 equal` |
| test `R >= k` (unsigned) | `LDI <256-k>` / `ADD R` / `JC1 greater_or_equal` |
| `A = Ra - Rb` | `LDR b` / `NOT` / `STR t` / `LDI 1` / `ADD t` / `ADD a` |
| carry into a register | `LDR 26` / `STR t` (bit 0) |
| decrement `R` | `LDI 255` / `ADD R` / `STR R` |

kasm has no expressions, so `256-k` has to be written out as its value: `LDI 246 // 256 - 10`.

## Free opcode slots

An opcode not listed above terminates the VM (`Error: invalid opcode N`) and is free for a new instruction. The register class is the exception: its low nibble is masked off, so `0x81`-`0x8F` run as `LDR`, `0x91`-`0x9F` as `STR`, and so on, and only `0xA0`-`0xBF` terminate.

| Class | Pattern | Used | Free |
| --- | --- | --- | --- |
| no operand | `0000 CCCC` | `0x00`, `0x01`, `0x04`-`0x0A` | `0x02`, `0x03`, `0x0B`-`0x0F` (7) |
| virtual (register) | `0001 CCCC` | - | `0x10`-`0x1F` (16) |
| memory | `001C CCCC` | `0x20`, `0x21`, `0x28`-`0x2A`, `0x2C`, `0x2D`, `0x30` | `0x22`-`0x27`, `0x2B`, `0x2E`, `0x2F`, `0x31`-`0x3F` (24) |
| immediate | `01CC CCCC` | `0x40` | `0x41`-`0x7F` (63) |
| register | `1CCC 0000` | `0x80`, `0x90`, `0xC0`, `0xD0`, `0xE0`, `0xF0` | `0xA0`, `0xB0` (2) |
