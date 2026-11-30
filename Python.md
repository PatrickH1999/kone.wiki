# Python

`examples/python.kasm` is a Python REPL written in kasm on top of [[klib]], for a subset of the language: numbers, short strings, lists, dicts, variables, `if`/`while`/`for`, and functions with recursion. The keyboard is its terminal and the display its screen (see [[Devices]]).

```bash
make install
kone -b bin/python.bin
```

It prints `Python on kone` and the `>>> ` prompt and takes one line at a time:

- A simple statement runs as soon as Enter ends it. An expression on its own has its value printed, unless the value is `None`.
- A line ending in `:` opens a block. The prompt turns to `... ` and takes the indented body; an empty line ends the block and runs it.
- A `def` is kept. Everything else is dropped once it has run.

A line is parsed only when Enter ends it, so backspace works anywhere in it, down to the prompt.

```
>>> def fib(n):
...     if n < 2:
...         return n
...     return fib(n-1) + fib(n-2)
...
>>> fib(10)
55
>>> d = {"a": [1, 2]}
>>> d["a"].append(fib(5))
>>> d
{'a': [1, 2, 5]}
```

## Statements

| Statement | Description |
| --- | --- |
| `<name> = <expr>` | assign |
| `<name> += <expr>` | also `-=`, `*=`, `/=` |
| `<expr>[<expr>] = <expr>` | set an item of a list or a dict; a new key is added to a dict. The target may be nested: `a[0][1] = x` |
| `<expr>` | evaluate; at the `>>>` prompt the value is printed unless it is `None` |
| `if <expr>:` / `elif <expr>:` / `else:` | branch |
| `while <expr>:` | loop while the condition holds |
| `for <name> in range(<stop>):` | also `range(<start>, <stop>)` and `range(<start>, <stop>, <step>)`; a negative step counts down, a zero step runs no round. No list is built |
| `for <name> in <expr>:` | the values of a list, or the keys of a dict in the order they were added. The length is read anew each round, so values the body appends are visited too |
| `break`, `continue` | leave the innermost loop, or go on with its next round |
| `def <name>(<params>):` | define a function, at the prompt's level only |
| `return [<expr>]` | return from a function; without a value it returns `None` |
| `global <name>, ...` | inside a `def`: assign these names as globals |
| `pass` | do nothing |

`#` starts a comment that runs to the end of the line, outside a string.

## Expressions

From the loosest binding to the tightest:

| Operators | Notes |
| --- | --- |
| `or` | short-circuit; the value is the first true operand, or the last one |
| `and` | short-circuit; the value is the first false operand, or the last one |
| `not` | `1` or `0` |
| `==` `!=` `<` `>` `<=` `>=` | `1` or `0`; one comparison per level, `a < b < c` is a syntax error, `(a < b) < c` is not |
| `+` `-` | |
| `*` `/` `//` `%` | `/` is true division; `//` floors and `%` takes the sign of the divisor, as in Python: `-7 // 2` is `-4`, `-7 % 3` is `2` |
| unary `-` `+` | |
| `**` | groups to the right and binds tighter than a unary minus on its left: `-2 ** 2` is `-4`, `2 ** -1` is `0.5` |
| `<expr>[<expr>]`, `<expr>.append(<expr>)` | subscript and the one method, any number of them behind a value: `a[0][1]`, `f()[2]` |

Brackets group. Literals are:

| Literal | Value |
| --- | --- |
| `42`, `3.5`, `.5`, `1e-3` | a number |
| `"ab"`, `'abc'` | a string of up to 3 chars |
| `[<expr>, ...]` | a list; `[]` is empty |
| `{<expr>: <expr>, ...}` | a dict; `{}` is empty |
| `True`, `False` | `1`, `0` |
| `None` | `None` |

## Builtins

| Builtin | Description |
| --- | --- |
| `print(<arg>, ...)` | prints its arguments with a space between them and ends the row; an argument is an expression or a string in `'` or `"` of any length; `print()` prints an empty row; returns `None` |
| `input([<string>])` | prints the string, then reads a **number** from the keyboard (see `float32_read` on [[klib]]) |
| `abs(<expr>)` | magnitude |
| `int(<expr>)` | cut towards zero: `int(-2.5)` is `-2` |
| `float(<expr>)` | the value itself, since a number is a float already |
| `len(<expr>)` | the values of a list, the pairs of a dict |
| `range(...)` | as in `for`, but as a list: `range(3, 0, -1)` is `[3, 2, 1]`; at most 63 values |

A builtin's name cannot be redefined by a `def`; the builtin is found first.

## Values and names

- A number is an IEEE 754 single precision float, printed with six significant digits; a whole value prints without a decimal point. A comparison gives `1` or `0` rather than `True` or `False`.
- `None` is a value of its own: `print(None)` prints `None`, `None == None` is `1`, and it is false in a condition.
- A string is a value only up to 3 chars, which fit in the value's four bytes. `print` shows it without quotes, the prompt and a list or dict with them: `'ab'`. Longer strings exist only as arguments of `print` and `input`.
- A list holds up to 63 values and a dict up to 31 pairs, of any type; a dict's keys are numbers or strings. A list or dict is a reference: after `b = a` both names are the same list. At most 16 lists and dicts exist at a time; when a 17th is made, the ones no name, no pending value and no running function still reaches are freed first.
- Index a list with a whole number, from the end when negative: `a[-1]` is the last value.
- `0`, `None`, `''`, `[]` and `{}` are false in a condition, everything else true.
- `==` compares the four bytes of two values, so it holds for equal numbers and equal strings, and for a list or dict only with itself: `[1] == [1]` is `0`.
- A list or dict that holds itself prints eight levels deep and then `...`.
- A name has 15 chars at most, letters, digits and `_`, case-sensitive. There are 64 globals and 16 functions; a function has 16 locals, its parameters and every hidden `for` counter included.
- Reading a name that was never assigned is a `NameError`.
- Functions and variables are separate: a name followed by `(` is a call.

## Functions

- `def` works at the prompt's level only; a `def` inside another block is a syntax error.
- Inside a function, a name is local once it is a parameter or has been assigned **above** the line that reads it; otherwise it is read as a global. `global` makes assignments go to the global instead. A local read before its assignment raises `NameError`, Python's `UnboundLocalError`.
- A function may call itself, and a function not yet defined: the call is resolved when it runs, and raises `NameError` if the function is still undefined then.
- A second `def` of the same name replaces the first.
- Calls nest about 500 deep for a function with one local, fewer with more; deeper is a `RecursionError`.

## Errors

The error name is printed on its own row; the REPL goes back to the prompt. An error inside a block skips the rest of it, up to the empty line that ends it.

| Error | Cause |
| --- | --- |
| `SyntaxError` | the line is not understood, including `return`, `break` or `continue` outside their place, a `def` inside a block, more than 32 nested blocks, a name over 15 chars, too many locals, an assignment to anything but a name or a subscript |
| `IndentationError` | a body not indented deeper than its header, a line indented deeper than its block, a dedent to no open block, a block without a body |
| `NameError` | a name read before it is assigned, a call to a function never defined |
| `TypeError` | a call with the wrong number of arguments; a subscript, `len()` or `for` of something that is not a list or dict; a list index that is not a whole number; a list or dict as a dict key; `.append` on a dict; `range()` with more than 3 arguments |
| `IndexError` | a list index outside the list |
| `KeyError` | a dict key that is not in the dict |
| `ZeroDivisionError` | `/`, `//` or `%` by zero |
| `ValueError` | `**` of a negative base to a fractional power, or of zero to a negative one; a string value over 3 chars; `range()` with a step of zero |
| `RecursionError` | the call frames or the value stack are full |
| `MemoryError` | 64 globals, 16 functions or 16 KiB of code are used up; 16 lists and dicts are still reached; a list over 63 values or a dict over 31 pairs |
| `KeyboardInterrupt` | a key pressed while a program runs; checked on every loop round and every call |

## Known limitations

| Not supported | Reason |
| --- | --- |
| strings over 3 chars as values, `input()` returning text | a value is four bytes |
| tuples, sets, slices, `in`, `del`, list methods but `append`, dict methods | left out |
| `+` and `*` on lists and strings | not checked: arithmetic, comparisons and the other builtins treat a string, list or dict as a number and give no `TypeError`, but a meaningless result (`int("a")` is `'a'`) |
| a body on the header's line (`if x: y = 1`) | a line holds one statement |
| `while ... else`, `for ... else`, `try`, `with`, `class`, `lambda`, `import`, keyword arguments, `print(..., end=...)` | left out |
| nested functions | a `def` is compiled into the kept code, which a block's code is not part of |
| `True` and `False` printing as such | they are `1` and `0` |

Other limits:
- A typed line holds at most 80 chars; further keys are ignored.
- Any key pressed while a program runs stops it with `KeyboardInterrupt`. That key is dropped; keys typed behind it go to the next prompt.
- On the hardware's 20x4 display a row printed into the last row is cleared the moment it ends, since the display clears itself on its last cell; larger grids (`DISP_NCOLS` and `DISP_NROWS`, see [[Building]]) keep it on screen.

## Implementation notes

- A line is compiled while it is typed, by a recursive descent over its tokens, into bytecode for a stack machine; the opcodes are listed at the top of `examples/python.kasm`, beside the memory map (`0x8100`-`0xEFFF`). The machine runs that bytecode with a value stack and call frames of its own, so a recursive Python function does not recurse on the CPU stack.
- Every value is four bytes. A number is its float32; the other types sit in NaN patterns no arithmetic produces: a top byte of `0xFF` and a second byte with its top bit set, which then tells `None`, a list or dict (`0x81`, with its heap page in the low bytes) and a string (the first char's bits, with the second and third char in the low bytes).
- A list or dict is a 256 byte slot of the heap at `0xE000`-`0xEFFF`: used flag, type, length, capacity, then the values. When no slot is free, a mark-and-sweep pass starts from the globals, the value stack and the call frames and frees the slots nothing reaches.
- `a[i] = x` is compiled as the expression `a[i]` first; the `=` behind it turns its last `GETITEM` back into a `SETITEM` behind `x`.
- Blocks are compiled in one pass: the jumps out of an `if`, a loop or a `break` are emitted with a placeholder and patched once the block closes.
- kasm cannot emit data, so every keyword and every text the REPL prints is a run of `LDI <char>` instructions behind a `CLL`; the routine called reads them through its return address and returns behind them.
- An error, at compile time or at run time, puts back the CPU stack pointer saved at the prompt and starts over there.
