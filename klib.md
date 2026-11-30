# klib

`klib/` is the kasm standard library. It is split into four classes, one routine or one closely related group per file, with a class file next to each folder that includes the whole class:

| Class file | Contents |
| --- | --- |
| `klib/io.kasm` | `io/disp`, `io/int32_write`, `io/int32_read`, `io/float32_write`, `io/float32_read` |
| `klib/math.kasm` | `math/int32.kasm` (add, sub, mul, div, cmp, pow) and `math/float32.kasm` (add, sub, mul, div, mod, from_int32, to_int32, cmp, pow10, sqrt, ln, exp, pow) |
| `klib/mem.kasm` | `mem/mem_peek`, `mem/mem_poke`, `mem/mem_copy` |
| `klib/str.kasm` | `str/str_eq` |

Every routine documents its calling convention in an `in: / out: / clobbers:` block at the top of its file; that block is authoritative.

## Including klib

```
    JMP main

.include "../klib/io/disp.kasm"
.include "../klib/math/int32.kasm"
.include "../klib/io/int32_write.kasm"

main:
    ...
halt:
    JMP halt
```

- Paths are relative to the including file.
- klib files are code, so include them where execution never runs into them: after a leading `JMP main`, as above and in every example, or at the bottom of the program behind its halt loop.
- **Include each file once.** kasm has no include guards: a file reached along two paths is assembled twice, and every call resolves to the second copy. Include either a class or group file or the single files below it, never both.
- Class files do not pull in their dependencies. `klib/io.kasm` needs `klib/math.kasm` alongside it, `klib/str.kasm` needs `klib/mem.kasm`.

| File | Also needs |
| --- | --- |
| `io/disp.kasm` | - |
| `io/int32_read.kasm` | `io/disp.kasm`, `math/int32.kasm` |
| `io/int32_write.kasm` | `io/disp.kasm`, `math/int32.kasm` |
| `io/float32_read.kasm` | `io/disp.kasm`, `math/int32.kasm`, `math/float32.kasm` |
| `io/float32_write.kasm` | `io/disp.kasm`, `math/float32.kasm` |
| `math/int32_cmp.kasm` | `math/int32_sub.kasm` |
| `math/float32_*.kasm` | `math/float32_add.kasm` (holds `float32_unpack`/`float32_pack`); `float32_mod` needs the whole group; `float32_sqrt` calls `float32_div.kasm`, `float32_add.kasm` and `float32_cmp.kasm` |
| `str/str_eq.kasm` | `mem/mem_peek.kasm` |

## Calling convention

| Registers | Role (`math` routines) |
| --- | --- |
| `R0`-`R3` | operand A, LSB first |
| `R4`-`R7` | operand B, LSB first |
| `R8`-`R11` | result C, LSB first |
| `R12`-`R15` | scratch |

- Call with `CLL routine`; every routine returns with `RET`.
- 32 bit values are four bytes, least significant byte first. Integers are two's complement; floats are IEEE 754 single precision bit patterns.
- `io`, `mem` and `str` deviate from the table; see each routine.
- Routines use the shared stack for `CLL` and sometimes `PSH`/`POP`. A caller's pushes must be balanced around a call.
- klib uses scratch memory `0x8000`-`0x803F` (map below). Program scratch belongs at `0x8040` and above.

## `int32_add`

32 bit addition, `C = A + B`. File: `klib/math/int32_add.kasm`.

| | |
| --- | --- |
| in | A -> `R0`-`R3`, B -> `R4`-`R7` |
| out | C -> `R8`-`R11` |
| clobbers | `R12` |

Carry and overflow out of the MSB are discarded, so it wraps and serves signed and unsigned operands alike.

**Implementation:** the carry between bytes is read straight out of the flags register: after each `ADD`, `LDR 26` loads `F` into the accumulator, whose bit 0 is the carry. Each middle byte is two `ADD`s (carry-in, then B's byte) whose two carries are summed into `R12`; they cannot both be set.

## `int32_sub`

32 bit subtraction, `C = A - B`. File: `klib/math/int32_sub.kasm`.

| | |
| --- | --- |
| in | A -> `R0`-`R3`, B -> `R4`-`R7` |
| out | C -> `R8`-`R11` |
| clobbers | `R12`, `R13` |

Borrow out of the MSB is discarded; wraps like `int32_add`.

**Implementation:** computes `A + ~B + 1`. Each byte of B is inverted with `NOT`, and the `+ 1` enters as the initial carry-in (`R13 = 1`) of the lowest byte, so no separate increment pass is needed.

## `int32_mul`

32 bit multiplication, `C = A * B`, low 32 bit of the product. File: `klib/math/int32_mul.kasm`.

| | |
| --- | --- |
| in | A -> `R0`-`R3`, B -> `R4`-`R7` |
| out | C -> `R8`-`R11` |
| clobbers | `R0`-`R7`, `R12` |

The low 32 bit are the same for signed and unsigned operands. The high 32 bit are discarded.

**Implementation:** shift-and-add. Each round adds A to C if bit 0 of B is set, then shifts A left and B right by one. The loop ends as soon as B is zero, so the round count is the bit length of B, and both operands are consumed. Multi-byte shifts are built from `BSL`/`BSR` on each byte plus `BRL`/`BRR` + `AND` to carry the edge bit across bytes, since the shifts do not go through the carry flag.

## `int32_div`

32 bit unsigned division, `C = A / B`. File: `klib/math/int32_div.kasm`.

| | |
| --- | --- |
| in | A -> `R0`-`R3`, B -> `R4`-`R7` |
| out | C -> `R8`-`R11`; `0xFFFFFFFF` if B is zero |
| clobbers | `R0`-`R3`, `R12`, `R13` |

Unsigned only. A signed division makes both operands positive first and negates the quotient (see `examples/calculator_int32.kasm`).

**Implementation:** repeated subtraction. B is subtracted from A until the subtraction borrows, counting the rounds in C. Run time is proportional to the **quotient** (on the order of 300 000 rounds/s on the VM, depending on the host): a nine digit quotient costs a few hundred million rounds. Use the float32 group for large quotients.

## `int32_read`

Reads a decimal number from the keyboard and echoes it. File: `klib/io/int32_read.kasm`.

| | |
| --- | --- |
| in | - |
| out | A -> `R0`-`R3` (two's complement), `R14` -> the char that ended the number |
| clobbers | `R12`-`R15` (`R4`-`R11` are saved and restored) |
| needs | `io/disp.kasm`, `math/int32.kasm` |

- A `-` before the first digit makes the number negative; anywhere else it ends the number.
- `.` and `,` are dropped, so thousands separators may be typed.
- Backspace (8 or 127) erases the last digit, down to the start of the number; a prompt printed before the call is never touched.
- Reading stops at the first other char. It is echoed and returned in `R14`. A backspace with nothing left to erase also ends the number but is not echoed, which lets the caller take back its own prompt.

**Implementation:** the value is built as `A = A * 10 + digit` with `int32_mul` and `int32_add`; a backspace undoes a digit with `A = A / 10` through `int32_div`. The digit count and the sign live at `0x800A` and `0x800B`, and the negation `0 - A` is applied only once the number is complete.

## `int32_write`

Prints a 32 bit signed integer as `=<digits>` and ends the row. File: `klib/io/int32_write.kasm`.

| | |
| --- | --- |
| in | A -> `R0`-`R3` (two's complement) |
| out | - |
| clobbers | `R4`-`R15` (`R0`-`R3` are restored) |
| needs | `io/disp.kasm`, `math/int32.kasm` |

Range -2147483648 to 2147483647. `int32_puts`, in the same file, prints the bare digits (with `-` for a negative value) without the `=` prefix and the newline.

**Implementation:** digits come out least significant first: `q = v / 10` (`int32_div`), `digit = v - q * 10` (`int32_mul`, `int32_sub`). Each digit is `PSH`ed and the count is kept in `R15`; popping them afterwards prints most significant first without a buffer.

## `float32_add`

IEEE 754 single precision addition, `C = A + B`. File: `klib/math/float32_add.kasm`.

| | |
| --- | --- |
| in | A -> `R0`-`R3`, B -> `R4`-`R7` |
| out | C -> `R8`-`R11` |
| clobbers | `R0`-`R7`, `R12`-`R15` |

A zero operand returns the other operand unchanged; an exact cancellation yields +0; overflow yields infinity (exponent 255, zero mantissa).

**Implementation:** `float32_unpack` splits both operands into sign, exponent and a 24 bit mantissa with the implicit leading one restored. The mantissa with the smaller exponent is shifted right to align, then the mantissas are added (equal signs) or subtracted (opposite signs), renormalized and reassembled by `float32_pack`. Both mantissas carry an **8 bit guard byte** below their 24 bits (`R8` for A, `R9` for B) which the alignment shift fills and renormalization shifts back in, so subtracting two close values stays within one unit in the last place. `float32_unpack` and `float32_pack` live in this file and are used by every other float32 routine.

## `float32_sub`

IEEE 754 single precision subtraction, `C = A - B`. File: `klib/math/float32_sub.kasm`.

| | |
| --- | --- |
| in | A -> `R0`-`R3`, B -> `R4`-`R7` |
| out | C -> `R8`-`R11` |
| clobbers | `R0`-`R7`, `R12`-`R15` |
| needs | `math/float32_add.kasm` |

`x - 0` keeps the sign of `x`; `0 - x` negates.

**Implementation:** six instructions. It flips the sign bit of B (`XOR` with `0x80`) and `JMP`s, not `CLL`s, into `float32_add`. `float32_add`'s `RET` then returns straight to the caller of `float32_sub`: a tail call.

## `float32_mul`

IEEE 754 single precision multiplication, `C = A * B`. File: `klib/math/float32_mul.kasm`.

| | |
| --- | --- |
| in | A -> `R0`-`R3`, B -> `R4`-`R7` |
| out | C -> `R8`-`R11` |
| clobbers | `R0`-`R7`, `R12`-`R15` |
| needs | `math/float32_add.kasm` |

A zero operand yields a signed zero. Signs are XORed, exponents added and the bias of 127 taken out once.

**Implementation:** `int32_mul` cannot be reused. The mantissa product is 48 bit wide and only its top half is wanted, but `int32_mul` keeps the low 32 bit. Instead the product is accumulated in a 40 bit accumulator (`R13` as low guard byte, then `R8`-`R11`) that is shifted **right** before every partial product, instead of shifting the partial products left. What remains is the top 25 bit of the product plus 8 guard bits.

## `float32_div`

IEEE 754 single precision division, `C = A / B`. File: `klib/math/float32_div.kasm`.

| | |
| --- | --- |
| in | A -> `R0`-`R3`, B -> `R4`-`R7` |
| out | C -> `R8`-`R11` |
| clobbers | `R0`-`R7`, `R12`-`R15` |
| needs | `math/float32_add.kasm` |

Dividing by zero yields a signed infinity, `0 / 0` included. Signs are XORed, exponents subtracted and the bias of 127 put back in once.

**Implementation:** `int32_div` cannot be reused, since its repeated subtraction would need about 16 million rounds for a 24 bit quotient. The quotient is built one bit per round by **restoring division**: 25 rounds of subtracting the divisor from the remainder (`R0`-`R3`), adding it back if that borrowed, and shifting, with the quotient in `R8`-`R11`.

## `float32_sqrt`

Square root, `C = sqrt(|A|)`. File: `klib/math/float32_sqrt.kasm`.

| | |
| --- | --- |
| in | A -> `R0`-`R3` |
| out | C -> `R8`-`R11` |
| clobbers | `R0`-`R15`, `0x8038`-`0x803F` |
| needs | the whole float32 group |

A zero yields `+0` and the sign of A is ignored.

```
    LDI 0x00
    STR 0
    STR 1
    STR 2
    LDI 0x40
    STR 3           // 2.0
    CLL float32_sqrt // R8 - R11 = 0x3FB504F3, 1.4142135
```

**Implementation:** Newton's iteration `x = (x + A/x) / 2` from `x = A/2`. After the first step the estimate falls towards the root, so the loop stops once a step no longer lowers it; unlike a fixed epsilon, this works at any magnitude.

## Rules shared by all float32 routines

- Results are truncated towards zero; there is no rounding.
- `float32_ln`, `float32_exp` and `float32_pow` are chains of truncating steps, so they land within a few units in the last place rather than truncated once; a large exponent in `float32_pow` magnifies that (`1.1 ** 100` is about 1e-6 off).
- An exponent below 1 is flushed to a signed zero; subnormals are not produced.
- An operand with exponent 255 is treated as an ordinary number, so infinities and NaNs are not carried through the arithmetic.

## Other routines

| Routine | File | In / out | Purpose |
| --- | --- | --- | --- |
| `disp_putc` | `io/disp.kasm` | char in `A`; clobbers `R13` | push one char, track column (`0x8000`) and row (`0x8022`) |
| `disp_bs` | `io/disp.kasm` | clobbers `R13` | erase the char before the cursor; nothing at column 0 |
| `disp_nl` | `io/disp.kasm` | clobbers `R13` | end the row by padding it with spaces |
| `disp_cls` | `io/disp.kasm` | clobbers `R13` | clear the display by padding up to its last cell |
| `float32_read` | `io/float32_read.kasm` | out `R0`-`R3`, terminator `R14`; clobbers `R0`-`R15` | read `[-] digits [. digits] [(e\|E) [+\|-] digits]`, `,` dropped as a thousands separator, backspace undoes any char |
| `float32_write` / `float32_puts` | `io/float32_write.kasm` | in `R0`-`R3`; clobbers `R0`-`R15` | print six significant digits in `%g` layout, with / without `=` and newline |
| `int32_cmp` | `math/int32_cmp.kasm` | out `A` = 0 (A = B), 1 (A < B), 2 (A > B); clobbers `R8`-`R13` | signed compare |
| `int32_pow` | `math/int32_pow.kasm` | A in `R0`-`R3`, B (unsigned) in `R4`-`R7`, out `R8`-`R11`; clobbers `R0`-`R7`, `R12` | `A ** B` as B rounds of `int32_mul`, wraps; `A ** 0 = 1` |
| `float32_cmp` | `math/float32_cmp.kasm` | out `A` = 0, 1, 2; clobbers `R8`-`R12` | compare bit patterns; +0 = -0 |
| `float32_mod` | `math/float32_mod.kasm` | clobbers `R0`-`R15` | `A - B * trunc(A / B)`, keeps the sign of A |
| `float32_from_int32` | `math/float32_from_int32.kasm` | in `R0`-`R3`, out `R8`-`R11` | int to float, truncates beyond 24 bit |
| `float32_to_int32` | `math/float32_to_int32.kasm` | in `R0`-`R3`, out `R8`-`R11` | float to int, truncates, saturates |
| `float32_pow10` | `math/float32_pow10.kasm` | n (0-38) in `R0`, out `R8`-`R11` | `10 ** n` from six constants |
| `float32_ln` | `math/float32_ln.kasm` | in `R0`-`R3`, out `R8`-`R11`; clobbers `R0`-`R15` | `ln \|A\|`; series in `u = (m - 1) / (m + 1)` after splitting off the binary exponent, so `ln 2^k` is exact |
| `float32_exp` | `math/float32_exp.kasm` | in `R0`-`R3`, out `R8`-`R11`; clobbers `R0`-`R15` | `e^A`; `A = k ln 2 + r`, series in `r`, `2^k` straight into the exponent field; +inf above the range, +0 below |
| `float32_pow` | `math/float32_pow.kasm` | A in `R0`-`R3`, B in `R4`-`R7`, out `R8`-`R11`, `A` = 1 if undefined; clobbers `R0`-`R15` | `A ** B = e^(B ln \|A\|)` for any float B, so `4 ** 0.5 = 2`; a negative A needs an integer B, `0 ** B` a non-negative one; `A ** 0 = 1.0` |
| `mem_peek` | `mem/mem_peek.kasm` | address `R12` (low), `R13` (high); out `A` | read a byte at a computed address |
| `mem_poke` | `mem/mem_poke.kasm` | address `R12`/`R13`, byte `R14` | write a byte at a computed address |
| `mem_copy` | `mem/mem_copy.kasm` | source `R0`/`R1`, target `R2`/`R3`, count `R4` | copy up to 255 non-overlapping bytes |
| `str_eq` | `str/str_eq.kasm` | a `R0`/`R1`, b `R2`/`R3`; out `R0` = 1 or 0 | compare null terminated strings |

`mem_peek` and `mem_poke` work around the missing register indirect addressing ([[Instruction-Set]]): they write `LDM addr` / `STM addr` followed by `RET` into scratch memory (`0x8030`, `0x8034`) and `CLL` it.

## Scratch memory map

From `klib/io/disp.kasm`:

| Address | Owner | Contents |
| --- | --- | --- |
| `0x8000` | `disp_putc` | display column (0 to `DISP_NCOLS` - 1) |
| `0x8001`-`0x8004` | `int32_puts` | remaining magnitude |
| `0x8005`-`0x8008` | `int32_puts` | remaining magnitude / 10 |
| `0x8009` | `int32_puts` | 1 if negative |
| `0x800A` | `int32_read` | digits typed so far |
| `0x800B` | `int32_read` | 1 if a leading `-` was typed |
| `0x800C`-`0x800F` | `float32_pow10` | running product |
| `0x8010` | `float32_pow10` | bits of n left |
| `0x8011`-`0x8016` | `float32_digits` | value, decimal exponent, powers left |
| `0x8017`-`0x8021` | `float32_write` | six digits, layout state |
| `0x8022` | `disp_putc` | display row (0 to `DISP_NROWS` - 1) |
| `0x8023`-`0x802C` | `float32_read` | mantissa, exponent, state, terminator |
| `0x8030`-`0x8033` | `mem_peek` | patched `LDM` + `RET` |
| `0x8034`-`0x8037` | `mem_poke` | patched `STM` + `RET` |
| `0x8038`-`0x803F` | `float32_mod`, `float32_sqrt` | A and B; A and the estimate |

The klib tests keep their own state at `0x8040` and above.

## Tests

The routines are tested by kasm programs in `tests/klib/test_<name>.kasm`, run on the VM by `make test-klib` (see [[Building]]).
