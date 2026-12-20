# Instruction Encoding

NeoCISC32 instructions are variable-length and byte-aligned. An instruction
consists of one opcode byte followed by zero or more fields selected by
that opcode. There are no prefixes. The fields after the opcode provide a
register or memory operand, an effective-address extension, and at most one
immediate or relative displacement.

The clean-sheet encoding is designed for regular, bounded decoding. Width
and operation are properties of the opcode, every register selector is
three bits, and the effective-address mechanism has one form for all
32-bit addressing. The format preserves the programmer's experience of
80386 syntax without preserving 80386 machine-code values.

## Instruction format

The general layout, in memory order, is:

| Field | Size | Presence |
|:---|:---:|:---|
| Opcode | 8 bits | Always |
| ModR/M | 8 bits | When defined by the opcode |
| SIB | 8 bits | When ModR/M `mod ≠ 11` and `r/m = 100` |
| Displacement | 0, 8, or 32 bits | Selected by ModR/M `mod` and `r/m` |
| Immediate | 0, 8, or 32 bits | Fixed by the opcode and its form |

The displacement precedes the immediate. All fields wider than one byte
are little-endian. A sign-extended 8-bit field is widened before it is
used as a 32-bit value. An 8-bit immediate used by an 8-bit operation is
used directly as eight bits.

The field sizes are architectural, not implementation alignment. An
implementation MUST accept every instruction placed at any byte address,
including one crossing a page boundary, subject to instruction-fetch
paging. The maximum instruction length is 11 bytes:
1 opcode + 1 ModR/M + 1 SIB + 4 displacement + 4 immediate.

Two forms use a different tail and are fully specified by their
instruction entries:

- A **relative control-transfer** instruction carries a 32-bit
  two's-complement displacement immediately after its opcode.
- The **string-group** opcode `AAH` is followed by one string-control byte
  (`SCB`), which selects the operation, width, and repeat mode.
- `BSWAP` places its three-bit register code in the low three bits of its
  opcode byte and has no ModR/M field.

An unassigned opcode, an unassigned ModR/M `reg` extension, an illegal
ModR/M or SIB form, or an illegal string-control byte raises `#UD` before
any architectural state is changed. Software MUST NOT execute reserved
encodings.

## Integer byte order

Instructions are fetched from increasing addresses. Within a field, the
lowest-addressed byte is the least significant. For example, a 32-bit
immediate whose value is `11223344H` appears in memory as the four bytes
`44 33 22 11`.

Memory data follows the same convention: a dword at address `A` has its
least significant byte at `A`, then the next byte at `A + 1`, and so on.
The `rel32`, `disp32`, and `imm32` field names always denote this
little-endian representation.

## ModR/M byte

Most instructions with one or two register/memory operands are followed by
a ModR/M byte. Its fields are:

| Bits | Field | Width | Meaning |
|:---:|:---|:---:|:---|
| 7:6 | `mod` | 2 | Selects register-direct or memory addressing and displacement size |
| 5:3 | `reg` | 3 | A register operand (the `reg` operand), an opcode extension, or a reserved selector |
| 2:0 | `r/m` | 3 | A register operand, a memory form, or the SIB escape |

The opcode definition determines whether `reg` selects a register or
extends the operation. The notation `/digit` means that `reg` is an opcode
extension with the given value. The notation `/r` means that `reg` is a
register operand. A reserved `reg` value named `/0` MUST be zero; every
other value raises `#UD`.

When `mod = 11`, the `r/m` field selects a register directly. For a byte
operation it selects a low-byte alias from the table in
[General-Purpose Registers](02-programming-model.md#general-purpose-registers); for a dword
operation it selects the full register.

For `mod ≠ 11`, `r/m` selects one of the memory forms:

| `mod` | `r/m = 000` | `001` | `010` | `011` | `100` | `101` | `110` | `111` |
|:---:|:---|:---|:---|:---|:---|:---|:---|:---|
| `00` | `[EAX]` | `[ECX]` | `[EDX]` | `[EBX]` | SIB | `disp32` | `[ESI]` | `[EDI]` |
| `01` | `[EAX+disp8]` | `[ECX+disp8]` | `[EDX+disp8]` | `[EBX+disp8]` | SIB | `[EBP+disp8]` | `[ESI+disp8]` | `[EDI+disp8]` |
| `10` | `[EAX+disp32]` | `[ECX+disp32]` | `[EDX+disp32]` | `[EBX+disp32]` | SIB | `[EBP+disp32]` | `[ESI+disp32]` | `[EDI+disp32]` |
| `11` | `r/m` register | `r/m` register | `r/m` register | `r/m` register | `r/m` register | `r/m` register | `r/m` register | `r/m` register |

Notes:

- `disp8` is sign-extended from eight bits before the addition.
- `disp32` is a 32-bit displacement. A memory form with `r/m = 101` and
  `mod = 00` has no base register; it denotes the absolute virtual address
  given by `disp32`.
- `SIB` means that an additional SIB byte follows the ModR/M byte. This is
  the only way to encode a base-plus-index address, including an address
  with `ESP` as the base.
- `[EBP]` without a displacement is not a valid form. The assembler uses
  `[EBP+0]` with a `disp8` or `disp32` field, because `mod = 00,
  r/m = 101` is the no-base absolute form.
- There is no EIP-relative addressing form in this edition.

## SIB byte

When the ModR/M byte selects SIB, the next byte is the Scale-Index-Base
byte:

| Bits | Field | Width | Meaning |
|:---:|:---|:---:|:---|
| 7:6 | `ss` | 2 | Index scale: 0 → 1, 1 → 2, 2 → 4, 3 → 8 |
| 5:3 | `index` | 3 | GPR code of the index register, or `100` for no index |
| 2:0 | `base` | 3 | GPR code of the base register, subject to the no-base form below |

The index register is scaled before it is added. An `index` value of
`100` means *no index* and makes `ss` ignored. Therefore `ESP` cannot be
used as an index register. `ESP` can be a base register, and `EBP`, `ESI`,
or `EDI` can be an index register.

The base interpretation depends on `mod`:

| `mod` | `base = 101` | Other `base` values |
|:---:|:---|:---|
| `00` | No base; `disp32` follows and is added to the scaled index | Base register `base`; no displacement |
| `01` | Base is `EBP`; `disp8` follows | Base register `base`; `disp8` follows |
| `10` | Base is `EBP`; `disp32` follows | Base register `base`; `disp32` follows |

For every memory form, the 32-bit effective address is

```text
EA = (base if present else 0)
   + (index * scale if index != 100 else 0)
   + displacement
```

where the addition is modulo 2^32 and displacement is zero when the form
does not carry one. The memory operand is the byte or dword at virtual
address `EA`. The expression does not access memory; instructions such as
`LEA` use `EA` itself as a value.

The SIB encoding permits the following classes of address expression:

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

The notation and use of scalar fields are:

| Notation | Width | Use |
|:---|:---:|:---|
| `imm8` | 8 bits | Byte-operation immediate, or a signed dword immediate after extension |
| `imm32` | 32 bits | Dword immediate |
| `disp8` | 8 bits | Sign-extended effective-address displacement |
| `disp32` | 32 bits | Effective-address displacement or absolute address |
| `rel32` | 32 bits | Sign-extended EIP-relative branch displacement |

An 8-bit immediate used by a dword operation is sign-extended from bit 7
to 32 bits. It is not zero-extended. An 8-bit immediate used by a byte
operation remains eight bits. An immediate is never used as an address
size or operand-size selector.

For a relative control-transfer instruction with opcode at address `P`, let
`N = P + length(instruction)` be the address of the following instruction.
The target is `N + SignExtend32(rel32)`, computed modulo 2^32. A branch
whose displacement is `FFFFFFFBH` (−5) therefore goes to `N − 5`.

The notation `SignExtend8(x)` means the 32-bit value obtained by repeating
bit 7 of `x` in bits 31:8. `ZeroExtend8(x)` means placing `x` in bits 7:0
and zeroes in bits 31:8. `SignExtend32(x)` means repeating bit 31 of a
32-bit `x` through any wider intermediate result.

## Operand notation

The instruction tables use the following operand symbols:

| Symbol | Meaning |
|:---|:---|
| `r8` | One of the eight low-byte aliases `AL`, `CL`, `DL`, `BL`, `SPL`, `BPL`, `SIL`, `DIL` |
| `r32` | One of `EAX`, `ECX`, `EDX`, `EBX`, `ESP`, `EBP`, `ESI`, `EDI` |
| `r/m8` | An `r8` selected by `r/m` with `mod = 11`, or a byte at an effective address |
| `r/m32` | An `r32` selected by `r/m` with `mod = 11`, or a dword at an effective address |
| `m` | A memory operand; a ModR/M form with `mod = 11` is invalid |
| `m8`, `m32` | A memory byte or memory dword reached through an effective address |
| `imm8`, `imm32` | An 8-bit or 32-bit immediate field |
| `rel32` | A 32-bit EIP-relative signed displacement |
| `SCB` | The string-control byte following opcode `AAH` |
| `cc` | A four-bit condition code from the table below |

The first operand in assembly syntax is the destination unless the
instruction description says otherwise. Source operands are not modified
unless the entry explicitly says so. `CMP`, `TEST`, `CMPS`, and `SCAS`
produce flags without writing an arithmetic result.

In opcode tables:

- `/digit` means ModR/M `reg` is an opcode extension with value `digit`.
- `/r` means ModR/M `reg` selects a register operand.
- `+rd` means the low three bits of the opcode are a dword register code.
- `/0` means the ModR/M `reg` field is reserved and MUST be zero.

## Condition codes

The low four bits of the opcodes for `Jcc`, `SETcc`, and `CMOVcc` are a
condition code. The suffix shown is appended to the mnemonic: for example,
condition code `5` with `J` forms `JNE`, and with `SET` forms `SETNE`.
Aliases have identical encodings and behavior.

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
condition uses the `PF` value produced by the preceding instruction.

## String-control byte

The string-group opcode `AAH` is followed by one `SCB`:

| Bits | Field | Encoding |
|:---:|:---|:---|
| 7:6 | Reserved | MUST be `00` |
| 5:4 | `REP` | `00` none; `01` `REP`; `10` `REPE`/`REPZ`; `11` `REPNE`/`REPNZ` |
| 3 | `W` | `0` byte; `1` dword |
| 2:0 | Operation | `000` `MOVS`; `001` `STOS`; `010` `LODS`; `011` `SCAS`; `100` `CMPS` |

Operation values `101` through `111` are reserved and raise `#UD`.
Repeat modes `10` and `11` are valid only with `SCAS` or `CMPS`.
With `MOVS`, `STOS`, and `LODS`, only modes `00` and `01` are valid;
all other combinations raise `#UD`. With `SCAS` and `CMPS`, mode `01`
has the same repeat-while-equal behavior as mode `10`.

For example, `SCB = 18H` selects `REP MOVSD`: repeat mode `01`, dword
width, move-string operation. `SCB = 33H` selects `REPNE SCASB`: repeat
mode `11`, byte width, scan-string operation. Unused bits are not ignored
as opcode extensions: the exact combinations in this paragraph are the
only valid ones.

## Addressing and instruction examples

The examples below show the complete encoding. Spaces separate fields and
are not part of the encoding.

| Assembly syntax | Encoding | Meaning |
|:---|:---|:---|
| `MOV EAX, [EBX+ECX*4+10H]` | `43 44 8B 10` | `43` is `MOV r32, [r/m32]`; `44` has `mod=01, reg=EAX, r/m=SIB`; `8B` selects scale 4, index `ECX`, base `EBX`; then `disp8=10H` |
| `ADD BYTE PTR [ESI+4], 7FH` | `20 46 04 7F` | `20 /0` with `mod=01, reg=000, r/m=ESI`; `disp8=04H`; `imm8=7FH` |
| `IMUL EAX, [EBP−8], −3` | `C2 45 F8 FD` | `C2` with `reg=EAX`, `[EBP+disp8]`; displacement `F8H` = −8; immediate `FDH` = −3 sign-extended |
| `MOV DWORD PTR [ESP+EDI*8+12345678H], 11223344H` | `45 84 FC 78 56 34 12 44 33 22 11` | `45 /0`; `mod=10`, `r/m=SIB`; `FC` = scale 8, index `EDI`, base `ESP`; then `disp32` and `imm32`, each little-endian |
| `REP MOVSD` | `AA 18` | string group followed by `SCB=18H` |
| `JNE target` | `65 rel32` | condition `5` in opcode `60H+5=65H`, followed by a 32-bit relative displacement |

In the third example the assembler renders the immediate with a minus
sign, but the encoded byte is simply the two's-complement value `FDH`.
In the fourth example, note that `ESP` is the base and `EDI` is the
index; the SIB index field cannot select `ESP`.

## How to read the instruction reference

Each instruction entry in [Instruction Set Reference](05-instruction-reference.md#instruction-set-reference)
uses the following sequence.

1. **Opcode, Instruction, and Description.** One row for every accepted
   form. Hexadecimal opcode bytes appear in encoding order. A row may
   name a ModR/M extension such as `28 /0`.
2. **Operation.** A precise algorithmic statement. `←` assigns;
   `[addr]` reads or writes the byte or dword at `addr`; `EA` is an
   effective address. The operation is normative.
3. **Description.** The programmer-visible purpose and the cases that need
   special attention.
4. **Flags Affected.** Every status/direction flag changed by the
   instruction. Any flag not named is unchanged. Appendix A supplies the
   shared arithmetic equations.
5. **Exceptions.** The architectural faults that can be produced. A
   memory-form `#PF` condition is stated for every instruction that can
   access data memory. A reserved or illegal encoding produces `#UD`.
   Notes, where present, clarify otherwise subtle interactions.

Instruction names and assembly syntax use Intel-style destination-first
order. The suffix `B` selects a byte string operation and `D` selects a
dword string operation. Register names are always written in uppercase
in this manual; assemblers SHOULD treat mnemonic and register case as
insensitive.

Unlike the 80386 manual, there are no clock columns and no separate
Protected Mode, Real Address Mode, and Virtual-8086 exception lists.
There is one execution model, one flag model, and one exception section
per entry. The absence of a cycle count is intentional: this volume
specifies results, not performance.
