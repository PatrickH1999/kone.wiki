# Kone

Kone ('kone' means 'device' or 'gadget' in Finnish) is a computer designed to be built from simple logic chips (e.g., the 74xx series), with no IC that resembles a full-blown CPU. The repository provides `kone`, a virtual machine written in C that implements the 8 bit __kone__ CPU architecture; `kasm`, a two-pass assembler for it; `klib`, a standard library written in kasm (display and keyboard I/O, 32 bit integer and IEEE 754 single precision arithmetic, memory and string routines); a set of example programs, among them a BASIC interpreter and a Python REPL; and generators for the same machine as Logisim circuits and KiCad boards.

Quick start, from the repository root, with `~/.local/bin` in `$PATH` (see [[Building]]):
```bash
make install
kone -b bin/hello.bin
```

## Pages

| Page | Contents |
| --- | --- |
| [[Architecture]] | data bus, RAM, the 32 registers, ALU, stack, program counter, memory map, the CPU block diagram |
| [[Instruction-Set]] | every instruction with its opcode, operand decoding, free opcode slots |
| [[Assembler]] | kasm syntax, literals, labels, `.include`, known limitations |
| [[Devices]] | keyboard and display protocol |
| [[klib]] | standard library: calling convention and routine reference |
| [[Examples]] | the programs in `examples/` |
| [[BASIC]] | the BASIC interpreter in `examples/basic.kasm` |
| [[Python]] | the Python REPL in `examples/python.kasm` |
| [[Building]] | make targets, prerequisites, running `kone` and `kasm` |

The source is at [PatrickH1999/kone](https://github.com/PatrickH1999/kone). The hardware side is documented there, beside its generators: [`logisim/README.md`](https://github.com/PatrickH1999/kone/blob/release/logisim/README.md) for the circuits, [`kicad/README.md`](https://github.com/PatrickH1999/kone/blob/release/kicad/README.md) for the boards.
