# Building

## Prerequisites

| Tool | Needed for |
| --- | --- |
| `gcc` with `-std=c2x` support | `kone`, `kasm`, C tests (the Makefiles set `CC := gcc`) |
| GNU `make` | everything |
| POSIX system (Linux, macOS) | `kone` uses `fork`, `mmap`, `termios` and `nanosleep` |
| `awk`, `sed`, `grep`, `pkill` | `make test-klib` |
| `clang-format`; `ruff` or `black` | `make format` only; a missing formatter is reported, not fatal |
| Python, Logisim Evolution, Java | `make logisim_<target>` only (see `logisim/README.md`) |
| KiCad 10, Freerouting | `make kicad_<target>` only (see `kicad/README.md`) |

## Make targets

| Target | Description |
| --- | --- |
| `make` | build `bin/kone`, `bin/kasm` and every example into `bin/<name>.bin` |
| `make kone` | build only the VM |
| `make kasm` | build only the assembler |
| `make examples` | assemble every `examples/*.kasm` |
| `make install` | build, then install `kone` and `kasm` to `$(PREFIX)/bin` (default `$(HOME)/.local/bin`) |
| `make test` | run `test-kone`, `test-kasm` and `test-klib` one after the other; a failing group does not stop the others |
| `make test-kone` | C unit tests of the VM (`tests/test_<module>.c`) |
| `make test-kasm` | C unit test of the assembler (`tests/kasm/test_kasm.c`) |
| `make test-klib` | the klib tests: kasm programs in `tests/klib/`, run on the VM |
| `make debug` | delete `bin/` and `obj/`, then build with `-g -O0 -DDEBUG` |
| `make clean` | delete everything the build generates -- `bin/`, `obj/`, the Logisim circuits, the KiCad boards (routing included) and ROM images, the Python and ruff caches -- **and the installed `$(PREFIX)/bin/kone` and `kasm`** |
| `make format` | `clang-format` over the C sources, `ruff format` (or `black`) over the Python |
| `make check` | `format`, then `all` |
| `make hooks` | install the pre-commit hook that runs `make format` |
| `make logisim_<target>` | forwarded to `logisim/Makefile` |
| `make kicad_<target>` | forwarded to `kicad/Makefile` |

Notes:
- `DISP_NCOLS` and `DISP_NROWS` in the `Makefile` set the display grid, for the VM (`-D` to the compiler) and for klib (`-D` to kasm, see [[Assembler]]). They default to 40x24; the hardware is 20x4. Override them per run (`make DISP_NCOLS=20 DISP_NROWS=4`), but `make clean-build` first: nothing tracks the values, so a stale `obj/` or `bin/` keeps the old grid.
- kasm emits no dependency files, so any change in `klib/` rebuilds every example.
- New C tests (`tests/test_<module>.c`), examples (`examples/*.kasm`) and klib tests (`tests/klib/test_<name>.kasm`) are picked up by wildcard; no Makefile edit is needed.

## Build outputs

| Path | Contents |
| --- | --- |
| `bin/kone` | the virtual machine |
| `bin/kasm` | the assembler |
| `bin/<name>.bin` | assembled examples |
| `bin/test_<module>` | C test binaries |
| `bin/test_kasm` | assembler test binary |
| `bin/test_klib_<name>.bin` | assembled klib tests |
| `obj/` | object files |

## Installing

```bash
make install                    # to ~/.local/bin
make install PREFIX=/usr/local  # to /usr/local/bin
```

`$(PREFIX)/bin` must be in `$PATH` for the `kone` and `kasm` commands to work. For the default prefix:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

## Running a program

```bash
bin/kone -b bin/hello.bin
```

`kone` loads the boot file flat at address 0 and runs until it is interrupted with `Ctrl-C`. A kone program never halts on its own.

| Option | Default | Description |
| --- | --- | --- |
| `-b FILE`, `--bootfile FILE` | required | binary loaded into memory before execution starts |
| `-t USEC`, `--clockspeed USEC` | `0` | microseconds to sleep per clock cycle (one fetched byte); `0` runs flat out. `-t 100000` is useful for watching a program step through |
| `-v [0-3]`, `--verbose [0-3]` | `0` | verbosity, cumulative (below) |
| `-l`, `--log` | off | write the state after every instruction instead of redrawing the interactive display |
| `-h`, `--help` | - | print help and exit |

| Level | Output |
| --- | --- |
| `0` | the display only |
| `1` | + cycle counter and program counter, `[ cycle : PC ]` |
| `2` | + the instruction just decoded and executed |
| `3` | + full CPU state: `R0`-`R21`, stack pointer, `I`, `A`, flags, instruction register, program counter |

The level can be stacked (`-vvv`), used bare to raise it by one (`-v`, `--verbose`), or set explicitly (`-v2`, `-v 2`, `--verbose=2`, `--verbose 2`). Levels above 3 are clamped to 3.

`-l` at `-v3` writes a few hundred MB per second; redirect it to a file with room to spare.

The keyboard reads stdin, so input can be piped in. It is read at 20 chars/s at most, and only as fast as the program acknowledges them; the rest wait in the terminal (see [[Devices]]):

```bash
( cat program.bas; sleep 15 ) | bin/kone -b bin/basic.bin
```

## Assembling a program

```bash
bin/kasm -D DISP_NCOLS=40 -D DISP_NROWS=24 -i examples/hello.kasm -o bin/hello.bin
bin/kone -b bin/hello.bin
```

The two `-D` have to match the grid `bin/kone` was built with.

| Option | Description |
| --- | --- |
| `-i FILE`, `--input FILE` | input source (`.kasm`, required) |
| `-o FILE`, `--output FILE` | output binary (`.bin`, required) |
| `-h`, `--help` | print help and exit |

A program placed in `examples/` is also picked up by `make`. Syntax reference: [[Assembler]].

## Tests

`make test` runs the three groups and prints a `[ PASS ]` / `[ FAIL ]` summary per group.

A C test is `tests/test_<module>.c` and is picked up by the wildcard; the assembler's own group is `tests/kasm/test_kasm.c`.

A klib test is a kasm program in `tests/klib/` that prints one `PASS:<case>` or `FAIL:<case>` row per case, then a summary row, `ALL PASS` or `<n> FAILED`, and halts in a loop. The harness runs it on the VM and waits up to 20 s for the summary.
- An optional `test_<name>.in` is piped in as keystrokes.
- An optional `test_<name>.expect` lists display rows that must appear exactly in the last complete frame, which is how output that cannot be read back from inside the VM is checked. A test that uses one clears the display and prints those rows as its last three, right above the summary.
- The summary must be the last thing printed and must not end its row: padding the last row out writes the last cell, which clears the display.
- Case names should stay under 15 characters, or `PASS:` plus the name wraps and the report shows it cut in half.
- The case list is scraped from the frames the display emitted, so a test that prints its rows faster than the 20 Hz refresh reports only its summary row. The verdict comes from that row either way.
