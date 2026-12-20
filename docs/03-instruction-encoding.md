# Instruction Encoding

NeoCISC32 instructions are variable-length and byte-aligned. An instruction
may begin with one predicate prefix, followed by an opcode byte, a mandatory
register-extension byte for opcodes that use ModR/M, and optional address
and immediate fields. There are no segment overrides, operand-size
overrides, address-size overrides, lock prefixes, repeat prefixes, or
prefix chains.

## Instruction format

The general layout, in memory order, is:

| Field | Size | Presence |
|:---|:---:|:---|
| Predicate prefix | 8 bits | Optional; at most one |
| Opcode | 8 bits | Always |
| RX | 8 bits | Mandatory for every opcode that uses ModR/M |
| R3 | 8 bits | Present only for `CMPXCHG` (opcode `4AH`) |
| ModR/M | 8 bits | When defined by the opcode |
| SIB | 8 bits | When ModR/M has `mod ≠ 11` and `r/m = 100` |
| Displacement | 0, 8, or 32 bits | Selected by ModR/M `mod` and `r/m` |
| Immediate | 0, 8, or 32 bits | Fixed by the opcode and its form |

The displacement precedes the immediate. All fields wider than one byte
are little-endian. A sign-extended 8-bit field is widened before it is
used as a 32-bit value.

The maximum instruction length is 13 bytes:

```text
1 prefix + 1 opcode + 1 RX + 1 ModR/M + 1 SIB + 4 displacement + 4 immediate
```

A `CMPXCHG` form has an R3 byte instead of an immediate and a maximum
length of 10 bytes. An implementation MUST accept every instruction placed
at any byte address, including one crossing a page boundary, subject to
instruction-fetch paging.

An unassigned opcode, a reserved ModR/M `reg` extension, an illegal
ModR/M or SIB form, a nonzero reserved RX or R3 field, or a second
predicate prefix raises `#UD` before any architectural state is changed.
Software MUST NOT execute reserved encodings.

## Predicate prefix

A predicate prefix is one byte with the form:

```text
bits 7..4   bits 3..0
  1111        cccc
```

The high nibble `1111` is the indicator. The low nibble is one of the
sixteen condition codes in [Condition Codes](#condition-codes). The prefix
byte is therefore `F0H + cc`:

| `cc` | Prefix | Condition | `cc` | Prefix | Condition |
|:---:|:---:|:---|:---:|:---:|:---|
| 0 | `F0` | `O` | 8 | `F8` | `S` |
| 1 | `F1` | `NO` | 9 | `F9` | `NS` |
| 2 | `F2` | `B` | A | `FA` | `P` |
| 3 | `F3` | `AE` | B | `FB` | `NP` |
| 4 | `F4` | `E` | C | `FC` | `L` |
| 5 | `F5` | `NE` | D | `FD` | `GE` |
| 6 | `F6` | `BE` | E | `FE` | `LE` |
| 7 | `F7` | `A` | F | `FF` | `G` |

Every byte from `F0H` through `FFH` is a predicate prefix and is not a
primary opcode. A prefix applies to exactly the next instruction, including
that instruction's opcode, RX, R3, address fields, and immediates. It is
part of the instruction length and is included when computing the address
of the following instruction.

The predicate is evaluated from the EFLAGS value present before the
instruction. If the condition is true, the instruction executes normally.
If the condition is false, the complete instruction is architecturally a
NOP:

- no general register or `EFLAGS` bit changes;
- no memory location, stack pointer `r2/rSP`, or `EIP` target is changed by
  the skipped operation beyond normal sequential advancement of `EIP`;
- no memory operand is accessed and no data-dependent exception (`#DE`,
  `#GP`, or `#PF`) is raised by the skipped operation;
- `#UD` for a reserved opcode or illegal encoding is still raised because
  the instruction must be decoded to determine its length;
- an instruction-fetch `#PF` can still occur on any byte that must be
  fetched.

The assembler-level notation used in this manual is:

```text
PRED cc instruction
```

For example, `PRED NE JMP target` means "jump if not equal". The `PRED`
word is documentation syntax, not an opcode. The prefix does not create a
new instruction family. There are no `Jcc`, `SETcc`, or `CMOVcc` opcode
families.

A prefix followed by another byte `F0H`–`FFH` is a second prefix, not an
instruction, and raises `#UD`. A prefix with no following complete
instruction raises `#UD`, unless instruction fetching itself raises `#PF`.

## RX register-extension byte

The RX byte follows the opcode and precedes R3 (when present), ModR/M, SIB,
and displacement:

| Bits | Field | Meaning |
|:---:|:---|:---|
| 7:6 | `R` | High two bits of the `reg` selector |
| 5:4 | `X` | High two bits of the `index` selector |
| 3:2 | `B` | High two bits of the base or register-direct `r/m` selector |
| 1:0 | Reserved | MUST be `00` |

A five-bit register code is formed as:

```text
reg    = (RX.R << 3) | ModR/M.reg
index  = (RX.X << 3) | SIB.index
base   = (RX.B << 3) | base-low-three-bits
r/mreg = (RX.B << 3) | ModR/M.r/m       (* when mod = 11 *)
```

The low three bits remain in ModR/M or SIB. RX is never optional for an
opcode that uses ModR/M, and it is never present for an opcode that does
not. A nonzero reserved field, a nonzero unused extension field, or a
nonzero `R` when `ModR/M.reg` is an opcode extension raises `#UD`.

With RX, any five-bit code from 0 through 31 can name a general register
in every live selector position. RX does not name `EIP` or `EFLAGS`.

## R3 third-register byte

`CMPXCHG` needs three general-register operands: a memory or register
destination, an expected-value register, and a replacement register. Its
format is:

```text
[prefix] 4A RX R3 ModR/M [SIB] [disp]
```

R3 contains the expected-value register:

| Bits | Field | Meaning |
|:---:|:---|:---|
| 7:5 | Reserved | MUST be `000` |
| 4:0 | `expected` | Full five-bit register code of `rExpected` |

In the following ModR/M byte, `reg` names the replacement register
`rNew` and the `r/m` field names the destination. `RX.R` extends `rNew`,
and `RX.B` extends a register-direct destination or the effective-address
base. No other opcode in this revision has an R3 byte.

## ModR/M byte

Most instructions with one or two register or memory operands are followed
by a ModR/M byte. Its fields are:

| Bits | Field | Width | Meaning |
|:---:|:---|:---:|:---|
| 7:6 | `mod` | 2 | Register-direct or memory addressing and displacement size |
| 5:3 | `reg` | 3 | Low three bits of a register operand, an opcode extension, or a reserved field |
| 2:0 | `r/m` | 3 | Low three bits of a register operand, a memory form, or the SIB escape |

The opcode determines whether `reg` is a register or an opcode extension.
The notation `/digit` means that `reg` is an opcode extension with the
given low three-bit value. The notation `/r` means that `reg` is a
register operand. A reserved `reg` value written `/0` MUST be zero; every
other value raises `#UD`. `RX.R` MUST be zero whenever `reg` is an opcode
extension or reserved field.

When `mod = 11`, `r/m` selects a register directly. The full code is
`(RX.B << 3) | r/m`. For a byte operation it selects a low-byte alias
`rXL`; for a dword operation it selects the full register `rX`.

For `mod ≠ 11`, the table shows the low-three-bit address forms for
`RX.B = 00`. With `RX.B = b`, replace `rN` in a base position by
`r(8b + N)`:

| `mod` | `000` | `001` | `010` | `011` | `100` | `101` | `110` | `111` |
|:---:|:---|:---|:---|:---|:---|:---|:---|:---|
| `00` | `[r0]` | `[r1]` | `[r2]` | `[r3]` | SIB | `disp32` | `[r6]` | `[r7]` |
| `01` | `[r0+disp8]` | `[r1+disp8]` | `[r2+disp8]` | `[r3+disp8]` | SIB | `[r5+disp8]` | `[r6+disp8]` | `[r7+disp8]` |
| `10` | `[r0+disp32]` | `[r1+disp32]` | `[r2+disp32]` | `[r3+disp32]` | SIB | `[r5+disp32]` | `[r6+disp32]` | `[r7+disp32]` |

Notes:

- With `B = 00`, `mod = 00, r/m = 101` is the absolute `disp32` form with
  no base register. With `B ≠ 00`, that encoding names base `r13`, `r21`,
  or `r29` with no displacement.
- `disp8` is sign-extended from eight bits before addition.
- `r2` may be a base or a register-direct operand even though it also has
  the alias `rSP`.
- `SIB` means that an additional SIB byte follows. Every address with a
  scaled index, including a base of `r4`, uses SIB.
- `r5` with `mod = 00` has no valid no-displacement form when `B = 00`.
  Use `[r5+disp8]` or `[r5+disp32]`. An SIB form with `mod = 00`,
  `base = 101`, and `RX.B = 00` is also the no-base `disp32` form, not a
  base-`r5` form.
- There is no EIP-relative addressing form.

## SIB byte

When ModR/M selects SIB, the next byte is the Scale-Index-Base byte:

| Bits | Field | Width | Meaning |
|:---:|:---|:---:|:---|
| 7:6 | `ss` | 2 | Index scale: 0 → 1, 1 → 2, 2 → 4, 3 → 8 |
| 5:3 | `index` | 3 | Low three bits of the index register, or no-index escape |
| 2:0 | `base` | 3 | Low three bits of the base register, subject to the no-base form |

The index register code is `(RX.X << 3) | index`. Its special cases are:

- `index = 100` and `RX.X = 00`: no index. `ss` is ignored.
- `index = 100` and `RX.X ≠ 00`: a real index register `r12`, `r20`, or
  `r28`. Thus `r4` is the only register that cannot be used as an index.
- Every other index value is the register `(RX.X << 3) | index`.

The base interpretation depends on `mod`, the low three-bit `base`, and
`RX.B`:

| `mod` | `base = 101` and `RX.B = 00` | Other cases |
|:---:|:---|:---|
| `00` | No base; `disp32` follows and is added to the scaled index | Base `r(8·RX.B + base)`; no displacement |
| `01` | Base is `r5`; `disp8` follows | Base `r(8·RX.B + base)`; `disp8` follows |
| `10` | Base is `r5`; `disp32` follows | Base `r(8·RX.B + base)`; `disp32` follows |

With `RX.B ≠ 00`, `base = 101` is a real base register `r13`, `r21`, or
`r29`, not a no-base escape.

For every memory form, the 32-bit effective address is:

```text
EA = (base if present else 0)
   + (index * scale if index is present else 0)
   + displacement
```

The addition is modulo 2^32 and displacement is zero when the form does
not carry one. `EA` is the virtual address of the first byte. The
effective-address expression does not access memory; `LEA` uses `EA`
itself.

The SIB encoding permits these address classes:

```text
[disp32]
[base]
[base + disp8]
[base + disp32]
[index*scale + disp32]
[base + index*scale]
[base + index*scale + disp8]
[base + index*scale + disp32]
```

## Immediates, displacements, and relative addresses

The scalar field notation is:

| Notation | Width | Use |
|:---|:---:|:---|
| `imm8` | 8 bits | Byte-operation immediate, or a signed dword immediate after extension |
| `imm32` | 32 bits | Dword immediate or a mask operand |
| `disp8` | 8 bits | Sign-extended effective-address displacement |
| `disp32` | 32 bits | Effective-address displacement or absolute address |
| `rel32` | 32 bits | Sign-extended EIP-relative branch displacement |

An 8-bit immediate used by a dword operation is sign-extended from bit 7
to 32 bits; it is not zero-extended. An 8-bit immediate used by a byte
operation remains eight bits. An immediate is never an operand-size or
address-size selector.

For a relative control-transfer instruction with first byte at address
`P`, let `N` be the address immediately after its final byte, including a
predicate prefix if present. The target is:

```text
target = N + SignExtend32(rel32)     (* modulo 2^32 *)
```

For example, an unprefixed `JMP rel32` is five bytes long. The same
instruction with a predicate prefix is six bytes long, and its displacement
is relative to the byte after that sixth byte. The prefix is therefore
part of every branch-target calculation.

The notation `SignExtend8(x)` means the 32-bit value obtained by repeating
bit 7 of `x` in bits 31:8. `ZeroExtend8(x)` places `x` in bits 7:0 and
zeroes in bits 31:8. `SignExtend32(x)` sign-extends a signed 32-bit value
through any wider intermediate result.

## Operand notation

The instruction tables use the following operand symbols:

| Symbol | Meaning |
|:---|:---|
| `r8` | One of the 32 low-byte aliases `r0L` through `r31L` |
| `r32` | One of `r0` through `r31` |
| `rXL` | A low-byte alias chosen by a five-bit register field |
| `r/m8` | An `r8` selected by `r/m` with `mod = 11`, or a memory byte |
| `r/m32` | An `r32` selected by `r/m` with `mod = 11`, or a memory dword |
| `m` | A memory operand; a ModR/M form with `mod = 11` is invalid |
| `m8`, `m32` | A memory byte or dword reached through an effective address |
| `imm8`, `imm32` | An 8-bit or 32-bit immediate field |
| `rel32` | A 32-bit EIP-relative signed displacement |
| `rExpected`, `rNew` | Named registers of the three-operand `CMPXCHG` form |
| `cc` | A four-bit condition code from the table below |

The first operand in assembly syntax is normally the destination. Source
operands are not modified unless the entry says otherwise. `MUL`, `IMUL`,
`MULH`, `IMULH`, `DIV`, `REM`, `IDIV`, and `IREM` use ordinary two-address
form: the first operand is both a source and the destination. `CMPXCHG`
uses the operand order `destination, expected, new`. `CMP`, `TEST`, `BT`,
and the bit-test variants produce flags without writing an arithmetic
result.

In opcode tables:

- `/digit` means ModR/M `reg` is an opcode extension with low three-bit
  value `digit`.
- `/r` means ModR/M `reg` selects a register operand.
- `/0` means ModR/M `reg` is reserved and MUST be zero.
- `RX` is the mandatory register-extension byte described above. It is
  implied for every instruction form whose table shows ModR/M operands.
- `R3` is present only for `CMPXCHG`; it is not shown in ordinary opcode
  tables except in the `CMPXCHG` entry.

## Condition codes

The low four bits of a predicate prefix are a condition code. The suffix
shown is used in the documentation notation `PRED cc instruction`.

| Code | Suffix | Aliases | Condition |
|:---:|:---|:---|:---|
| 0 | `O` | — | `OF = 1` |
| 1 | `NO` | — | `OF = 0` |
| 2 | `B` | `C`, `NAE` | `CF = 1` |
| 3 | `AE` | `NB`, `NC` | `CF = 0` |
| 4 | `E` | `Z` | `ZF = 1` |
| 5 | `NE` | `NZ` | `ZF = 0` |
| 6 | `BE` | `NA` | `CF = 1` OR `ZF = 1` |
| 7 | `A` | `NBE` | `CF = 0` AND `ZF = 0` |
| 8 | `S` | — | `SF = 1` |
| 9 | `NS` | — | `SF = 0` |
| A | `P` | `PE` | `PF = 1` |
| B | `NP` | `PO` | `PF = 0` |
| C | `L` | `NGE` | `SF ≠ OF` |
| D | `GE` | `NL` | `SF = OF` |
| E | `LE` | `NG` | `ZF = 1` OR `SF ≠ OF` |
| F | `G` | `NLE` | `ZF = 0` AND `SF = OF` |

The `B`, `BE`, `A`, and `AE` conditions interpret `CF` and `ZF` as an
unsigned comparison result. The `L`, `LE`, `G`, and `GE` conditions
interpret `SF`, `OF`, and `ZF` as a signed comparison result. The parity
condition uses `PF`. No condition uses `AF` or `DF`, which do not exist.

A predicate prefix is written as one byte. For example, `PRED NE JMP target`
has prefix `F5H` because `NE` has code `5`. `PRED E MOV r5, r6` has prefix
`F4H` because `E` has code `4`.

## Addressing and encoding examples

The following examples show complete encodings. Spaces separate fields and
are not part of the encoding; RX is present after every opcode that uses
ModR/M:

| Assembly syntax | Encoding | Meaning |
|:---|:---|:---|
| `MOV r10, r8` | `43 44 D0` | `43` is `MOV r32,r/m32`; RX `44` gives `R=1`, `B=1`; ModR/M `D0` selects `reg=2`, `r/m=0`, so `r10 ← r8` |
| `PRED E MOV r5, r31` | `F4 43 0C EF` | `F4` is predicate `E`; RX `0C` has `B=3`; ModR/M `EF` selects `reg=5`, `r/m=7`, giving source `r31` |
| `PRED NE JMP target` | `F5 90 rel32` | `F5` is predicate `NE`; `90` is `JMP rel32`; the prefix is included in the branch-length base |
| `ADD r12L, BYTE PTR [r8+r9*4+10H]` | `02 54 64 88 10` | RX `54` has `R=1`, `X=1`, `B=1`; ModR/M `64` selects byte destination `reg=4`; SIB `88` selects scale 4, index `r9`, base `r8`; `disp8=10H` |
| `MOV DWORD PTR [r8+r9*8+12345678H], r31` | `41 D4 BC C8 78 56 34 12` | RX `D4`; ModR/M `BC`; SIB `C8` = scale 8, index `r9`, base `r8`; then `disp32` |
| `CMPXCHG DWORD PTR [r10+8], r13, r12` | `4A 44 0D 62 08` | RX `44`; R3 `0D` selects `rExpected=r13`; ModR/M `62` selects `rNew=r12` and `[r10+disp8]`; displacement `08H` |
| `SHL r10, r9L` | `65 44 CA` | `65` selects dword `SHL` with a register count; RX `44`; ModR/M `CA` has `reg=r9` as count and `r/m=r10` as destination |
| `MULH r12, r9` | `C4 44 E1` | `C4` is `MULH r32,r/m32`; RX `44`; ModR/M `E1` selects `r12` and `r9` |
| `STF r10` | `6E 04 C2` | `6E` is `STF r32`; RX `04` gives `B=1`; ModR/M `C2` selects `r10` |
| `BSWAP r17` | `CA 08 C1` | `CA /0` with RX `08` gives `B=2`; ModR/M `C1` selects `r17` |

The examples are normative consequences of the rules in this chapter and
the instruction entries. For instance, `MOV DWORD PTR ...` has no predicate
prefix in its first example even though every instruction is allowed to
have one.

## How to read the instruction reference

Each instruction entry in [Instruction Set Reference](05-instruction-reference.md#instruction-set-reference)
uses the following sequence:

1. **Opcode, Instruction, and Description.** One row per accepted form.
   Opcode bytes appear in encoding order. A row may show a ModR/M extension
   such as `28 /0`. `RX` is mandatory after the opcode for every listed
   form with a ModR/M operand; it is not repeated in each row.
2. **Operation.** A precise algorithmic statement. `←` assigns; `[addr]`
   reads or writes the byte or dword at `addr`; `EA` is an effective
   address. The operation is normative.
3. **Description.** The programmer-visible purpose and cases that need
   special attention.
4. **Flags Affected.** Every status flag changed by the instruction. Any
   flag not named is unchanged. Appendix A supplies the shared equations.
5. **Exceptions.** The faults that can be produced. A memory form can raise
   `#PF`; a reserved or illegal encoding produces `#UD`. The locked
   `CMPXCHG` memory form can also raise `#GP`.
6. **Notes.** The optional Notes section gives clarification where present.

The operand order is the Intel-style destination-first order. The suffix
`L` selects a low-byte alias; for example, `r9L` is bits 7:0 of `r9`. The
suffix `SAL` is an assembler alias for `SHL`. Register names in this manual
are written in lowercase with an optional numeric suffix; assemblers SHOULD
treat mnemonic and register case as insensitive.

There are no cycle columns. This volume specifies architectural results, not
performance. It also has one execution model, one flag model, and one
exception section per entry; the real-mode and virtual-8086 exception lists
of the 80386 manual do not apply.
