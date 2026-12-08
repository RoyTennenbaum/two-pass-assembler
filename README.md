# Two-Pass Assembler in ANSI C

An assembler for a custom 10-bit assembly language. It expands macros, runs two passes over the source and writes the machine code as object files encoded in base 4. Written in strict ANSI C (C90) with no external libraries.

Built by **Roy Tennenbaum** and **Bar Zagorin** as the final project of the Open University of Israel's Systems Programming course.

---

## How it works

```
 prog.as ──► Pre-assembler ──► prog.am ──► First pass ──► Second pass ──► prog.ob
            (macro expansion)              (symbols,      (resolve labels,  prog.ent
                                            encoding)      write output)    prog.ext
```

1. **Pre-assembler.** Expands `mcro … mcroend` blocks and writes the expanded source to `.am`.
2. **First pass.** Builds the symbol table, tracks the instruction counter (IC) and data counter (DC), and encodes every instruction and data word it can resolve.
3. **Second pass.** Fills in label addresses, marks each word as absolute, relocatable or external, and writes the output files.

The assembler reports **every error in a file**, with line numbers, instead of stopping at the first one. It writes the `.ob`, `.ent` and `.ext` files only when a file assembles cleanly. Memory-allocation failures are treated as fatal and stop the program at once.

## The target machine

| | |
|---|---|
| Word size | 10 bits |
| Registers | `r0` – `r7` |
| Load address | 100 |
| Instructions | 16: `mov cmp add sub not clr lea inc dec jmp bne red prn jsr rts stop` |
| Directives | `.data` `.string` `.mat` `.entry` `.extern` |
| Output encoding | base 4, written with the letters `a b c d` (= 0 1 2 3) |

### Addressing modes

| Mode | Syntax | Example |
|---|---|---|
| 0 – Immediate | `#value` (signed 8-bit) | `mov #-5, r1` |
| 1 – Direct | `LABEL` | `inc COUNT` |
| 2 – Matrix | `LABEL[rX][rY]` | `mov MAT[r1][r2], r3` |
| 3 – Register | `rX` | `add r1, r2` |

When both operands are registers, they share a single word.

## Build and run

Requires `gcc` and `make` on Linux or macOS.

```bash
make                              # builds ./assembler
./assembler Tests/test1_ok        # pass file names without the .as extension
./assembler file1 file2 file3     # several files in one run
make clean
```

The code compiles with `-ansi -Wall -pedantic` and produces no warnings.

## Example

**Input: `prog.as`**
```asm
; matrix access through a macro
mcro LOAD_ELEMENT
        mov MATRIX[r1][r2], VALUE
mcroend

        mov #1, ROW
MATRIX: .mat [2][3] 1, 2, 3, 4, 5, 6
ROW:    .data 3
        LOAD_ELEMENT
VALUE:  .data 0
        prn VALUE
        stop
.entry MATRIX
```

**Output files**

| File | Contents |
|---|---|
| `prog.am` | Source with macros expanded |
| `prog.ob` | Header line with code and data sizes, then one `address  word` line per word, in base 4 |
| `prog.ent` | Address of each `.entry` symbol (only when there are any) |
| `prog.ext` | Every address that refers to an `.extern` symbol (only when there are any) |

An excerpt from `Tests/test1_ok.ob`:

```
bad	bc
bcba	bcbda
bcbb	bdbdc
bcbc	aaaaa
```

The first line holds the code and data sizes. In the next line, `bcba` = 100, the first load address.

**When a file has errors**

```
==================================================
 Assembly failed due to the following errors:
==================================================

[ 1] Line <n>    | Error: Invalid register name
[ 2] Line <n>    | Error: Number not in valid range
...
```

## Project structure

```
Headers/                  Source/
  main.h                    main.c                Entry point: runs the stages for each file
  pre-assembler.h           pre-assembler.c       Macro expansion
  first-iteration.h         first-iteration.c     First pass
  second-iteration.h        second-iteration.c    Second pass and output files
  op-handlers.h             op-handlers.c         Instruction parsing and encoding
  dir-handlers.h            dir-handlers.c        .data / .string / .mat handling
  dynamic-tables.h          dynamic-tables.c      Linked lists: symbols, macros, code image, errors
  static-tables.h           static-tables.c       Opcode, directive and register lookup tables
  word-types.h                                    Bit-field layouts of every machine word
  errors.h                  errors.c              Error codes and messages
Tests/                    Sample programs: *_ok assemble cleanly, *_err exercise error reporting
makefile
```

## Design notes

- **Machine words are C bit-fields.** Each word format (first instruction word, immediate/direct payload, register pair, data) is a `struct` with bit-fields, and all of them are joined in one `union`. This keeps the encoding close to the specification, without manual shifting and masking.
- **Dynamic data structures.** The symbol table, macro table, code image and error list are all linked lists that grow as needed. The assembler has no fixed limit on program size beyond the machine's memory.
- **Memory safety.** Every allocation is checked, everything is freed after each file, and the program was checked for leaks with Valgrind.
- **One context struct.** The tables and the error list are passed through a single `assemblerContext` instead of global variables.

## Tests

`Tests/` contains assembly programs together with the expected `.am`, `.ob` and `.ent` output.

- `*_ok` files cover macros, every addressing mode, matrices, strings and entry symbols.
- `*_err` files cover invalid registers, out-of-range numbers, malformed directives, bad operands and undefined labels.
