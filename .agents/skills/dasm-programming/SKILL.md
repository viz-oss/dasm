---
name: dasm-programming
description: 'Complete reference for programming in Dasm (.dasm files): syntax, operand types, memory and execution semantics, core constructs, and current backend limitations. Always load before reading, writing, or debugging any Dasm code.'
metadata:
  version: "0.1.0"
---

# Dasm programming

Dasm is an experimental, assembler-like programming language. Assume no prior
knowledge of it. Do not borrow syntax from other assemblers named DASM, Python,
C, or Swift. This self-contained reference describes the language and backend
support, including features accepted by the parser but not yet executable on a
backend.

## Working rules

1. Establish the target architecture and output format from the task, build
   configuration, or existing working program before choosing instructions.
2. Use the syntax and operand distinctions below. Check the backend support
   section before presenting code as runnable.
3. Compile through the complete CLI pipeline; parsing alone does not demonstrate
   that a program assembles or behaves correctly. Validate execution separately
   in the appropriate runtime or emulator when runtime behavior matters.
4. If a requested operation is unavailable, explain the concrete limitation.
   Do not invent syntax or extend the compiler unless that work is requested.

Use this skill in any project containing Dasm code. Follow that project's build
configuration and use its available Dasm compiler; no compiler source checkout
or particular directory layout is required.

## Lexical rules

- One statement, label, call, or directive per line. Indentation has no semantic
  meaning; blank lines are ignored. Lowercase keywords and directives are a
  style convention, not a requirement.
- Dasm is case-insensitive: identifiers, registers, keywords, and directives
  are matched without regard to letter case. `Main` and `main` identify the same
  label; `R0` and `r0` identify the same register. Do not define names that differ
  only by case. String contents retain their case, and import paths follow the
  filesystem's case rules.
- Identifiers begin with a Unicode letter, underscore,
  or supported emoji; subsequent characters may also include digits. Prefer
  simple descriptive names when unusual Unicode is unnecessary.
- `r0`, `r1`, and other `rN` names are reserved virtual registers; `N` is a
  non-negative decimal integer. `return` is reserved.
- Line comments begin with `;`, `#`, or `//`. The parser and preprocessor also
  recognize `/* ... */` and triple-double-quoted block comments. Triple quotes
  denote comments, not multiline strings. Avoid placing `.import` directives
  inside block comments: import expansion precedes preprocessing.
- Integer literals support decimal, hexadecimal (`0x` or `0X`), underscores,
  and a leading minus. Avoid leading zeroes such as `09`. Binary and octal
  literals work in `.set` values, not directly in parser expressions.
- Strings use matched single or double quotes and Python-style escapes. They
  are used by directives, not general register assignments. No multiline strings.

## Operand types and memory

There are no user-declared types, variables, classes, floats, booleans, or typed
function signatures. These are operand categories, not source type annotations:

| Category | Source | Meaning |
|---|---|---|
| Register (`Reg`) | `r0` | Virtual register; mapping and width depend on target |
| Integer (`Int`) | `42`, `-5`, `0xD020` | Immediate integer; abstract range is unspecified |
| Symbol address (`Ptr`) | `message` on the right | Address of a label, not its stored contents |
| Memory (`Mem`) | `[4096]`, `[r0]`, `r0[2]`, `message[0]` | One native target word at a base plus a word index |

`[x]` has index zero. Indexed forms accept a register or label as the base and
an integer or register as the index. Indexes are conceptually counted in native
words, not automatically in bytes; actual lowering is backend-dependent.
`[message]` and `4096[2]` are not grammar forms. Use `message[0]` and `[4096]`.
Do not confuse a backend's emitted instruction word size with its data width.

The complete assignment grammar is:

```text
register = register | integer | symbol | memory
memory   = register | memory
```

For example, these are parser-valid forms, not a promise of backend support:

```dasm
r0 = 42
r1 = r0
r2 = message
r3 = message[0]
r4 = [4096]
r5 = [r2]
r6 = r2[3]
r7 = message[r1]
[4096] = r0
message[0] = r0
[4096] = [8192]
```

Any referenced label must be defined. A bare symbol is not a mutable variable:
`message = r0` and `4096 = r0` are invalid in the grammar. Memory cannot receive an immediate directly: load a supported
register first, then store it. There is no allocation, ownership, bounds-checking,
or automatic register-preservation contract supplied by the language.

## Labels, calls, and control flow

```dasm
paint(color: r0):
    [0xD020] = r0
    return
```

`paint:` defines a label without parameters; `paint():` is also valid. Labels are
flat and global, including imported files. Duplicate labels, parameter names,
or registers reused by multiple parameters in one signature are errors.

```dasm
paint(color = 14)
```

Calls use named arguments only. Supply every parameter exactly once; order of
argument names does not matter. Each parameter maps to its declared register.
Arguments can syntactically be registers, integers, symbol addresses, or memory.
Forward label references work: symbol resolution follows parsing.

Parameter names are call/signature metadata, not variables available in the
body. In `paint`, use `r0`, not `color`, to read the argument. There are no braces,
implicit function boundaries, local scopes, or implicit returns: labels mark
positions in a linear instruction stream. Arrange entry and exits to prevent
fall-through into helpers or raw data.

`return` leaves a call; `return 5` permits only a literal integer, not a register
or expression. `r1 = paint(color = 14)` parses as a result-bearing call, but
current backends do not implement a usable returned-value assignment. The AST
describes parallel argument passing; do not assume working register swaps or
an ABI where a backend has not implemented those operations.

`.start main` selects one existing entry label; multiple `.start` directives are
invalid. Its actual effect depends on the output format. `.exit` is a target
exit operation, not a portable process termination or exit-status API.

No source-level arithmetic, comparisons, `if`, loops, general jumps, macros,
sections, or conditional compilation are currently defined. Backend methods
named `jmp` and comments listing CPU mnemonics do not make those source syntax.

## Constants and imports

```dasm
.set BORDER = 0xD020
.set COLOR = 14
.set BITS = 0b1010
.set TEXT = "Hello\n"
r0 = COLOR
[BORDER] = r0
```

`.set NAME = value` accepts an integer or double-quoted string, not an expression
or another constant's name. It substitutes name tokens in a single top-to-bottom
pass; define constants before use. Duplicate definitions are errors. Substitution
does not affect comments, strings, label-definition tokens, or directive names.
Avoid sharing constant names with labels, call names, or parameter names, since
other name tokens can be substituted. A constant is not runtime storage.

TOML `[dasm.env]` values are constants available from the first line and override
same-named `.set` values. Only integers and strings are accepted, not booleans.
The overridden `.set` still must be valid.

```dasm
.import "helpers.dasm"
.import "sys/{OS}/vic"
```

Imports insert UTF-8 source before preprocessing, depth-first and once per file.
Cycles are errors; repeated imports contribute a blank line. Relative paths are
searched from the importing file's directory, configured `[dasm.imports].paths`,
then the working directory. Extensionless paths try both the original name and
`.dasm`. Configured search paths are relative to the execution working directory.
`{OS}` comes from TOML `[dasm.env]`, not shell environment or `.set`. Imports do
not create namespaces or selectively import symbols. `.import` must be the first
meaningful item on its line.

## Raw data

The parser accepts:

```dasm
.raw 1, 2, 255
.raw(8) 0x60
.raw(16) 1000, 2000
.raw(32) 1
.raw(64) 1
.raw("ascii") "Hello"
.raw("utf-8") "Hello"
.raw("utf-16") "Hello"
.raw(8) 0 * 16
```

The default type is 8 bits. Numeric types require numbers; encoding names require
a string. Supported encodings are `ascii`, `utf-8`, and `utf-16`. An optional `* count`
repeats the entire value sequence; count must be an integer at least 1. This is
raw-data repetition, not a general multiplication operator.

**Current emission is incomplete:** the default backend only emits each numeric
value once as an unsigned byte in `0..255`. It ignores the declared width and
repeat count; string emission is unsupported. Do not
use wide values, encoded strings, or repetition as working storage declarations.
On WASM, raw bytes enter the instruction stream, not a static data section.

## Current backend support

| Target | Usable subset and restrictions |
|---|---|
| `mos6502` | `r0/r1/r2` map to A/X/Y. Immediate loads require `0..255`. Stores such as `[0xD020] = r0` require numeric absolute addresses `0..65535`. Named calls with immediate arguments emit register loads plus `JSR`. `return` and `.exit` emit `RTS`. Copies, memory loads, symbol pointers, and memory-to-memory moves are unavailable. |
| `wasm` | Immediate assignments and register copies use `i32` locals. The whole program is one exported `main` function with no parameters/results. Bare `return` and `.exit` work. Calls and symbol-address relocation are unavailable. |
| `arm64` | Immediate register loads only: register `0..31`, value `0..65535`, emitted as `MOVZ`. Calls, returns, exits, copies, and memory operations are unavailable. Register 31 has architectural special meaning; do not assume ordinary storage. |
| `x86` | Placeholder, not a working compiler target. |
| `alu48` | Specialized ALU control-word backend, not a general `.dasm` programming target. |

Additional implementation gaps to account for:

- MOS stores currently extract only the numeric memory base and ignore the
  index. Restrict runnable stores to `[integer] = r0/r1/r2`; indexed syntax may
  silently produce a wrong address. Register and symbolic bases are unsupported.
- Source-level WASM memory access is currently unavailable. Do not infer support
  for memory expressions from the capabilities of WebAssembly itself.
- MOS ignores `return <number>`'s value and call result destinations. WASM emits
  a constant for `return <number>`, but its wrapper declares no result: do not
  present it as returning a value to the host.
- No backend supplies a general portable runtime or standard library. Inspect
  actual imported files before claiming an API exists.

## Build, entry, and validation

Run the project's configured Dasm compiler from the working directory containing
its intended TOML configuration. In these examples, `dasm` denotes the available
compiler command; substitute the project's launcher or an explicit compiler path
when needed:

```sh
dasm program.dasm --arch mos6502 --format prg -o build/program.prg
dasm program.dasm --arch wasm --format wasm -o build/program.wasm
```

CLI options override TOML settings, which override platform defaults. All
`*.toml` files in the working directory are loaded in sorted order. Later
options/environment values win; import paths are combined. Use explicit targets:
Linux/Windows defaults select unimplemented x86 formats. `-o` receives the output
extension if missing; create any output parent directory first.

`mos6502` + `prg` produces a C64 load header and BASIC stub, with machine code
origin `0x080D`. `.start` inserts an entry jump. `bin` and `hex` do not insert that
jump or honor entry as an execution instruction. `arm64` + `macho` produces an
object `.o`, not a standalone executable. `wasm` + `wasm` accepts entry only at
offset zero; its exported `main` must be invoked by the host. `elf` and `exe`
are placeholders.

This complete C64 example uses the implemented subset:

```dasm
.set BORDER = 0xD020
.start main
paint(color: r0):
    [BORDER] = r0
    return
main:
    paint(color = 14)
    .exit
```

This complete WASM example uses only locals and a void return:

```dasm
r0 = 42
r1 = r0
return
```

For debugging, follow the pipeline: imports → preprocessing → parsing → symbol
resolution → architecture assembly → format encoding. Use `--log lang` or
`--log lang+format` for diagnostics; `--debug` currently only sets an option.
Syntax/import/preprocessor errors usually map to original files and positions;
symbol-resolution errors may lack line/column information. A `NotImplementedError`
or even a successful assembly can reflect the limitations above, not a valid
runtime program. Inspect output bytes or validate in the target runtime when
relying on a feature near those boundaries. Keep generated binaries temporary.
