# Instruction Encoding

NeoCISC32 revision 0.5.0 uses variable-length, byte-aligned instructions.
An instruction consists of an optional predicate prefix, one opcode byte,
and a schema-defined sequence of tagged operands. Every explicit operand—
register, memory, immediate, relative target, or special—is encoded in the
same operand stream. There are no RX, ModR/M, SIB, or R3 bytes, no direction
bits, and no prefix chains.

## Instruction format

| Field | Size | Presence |
|:---|:---:|:---|
| Predicate prefix | 8 bits | Optional; at most one |
| Opcode | 8 bits | Always |
| Operand stream | Variable | Exactly the operands required by the opcode schema |

Each operand is self-delimiting: a tag byte determines its kind, and any
address descriptor, displacement, or immediate payload follows that tag.
The opcode schema determines the number and roles of the operands; there is
no separate operand-count field. All multi-byte fields are little-endian.

The maximum length is 20 bytes without a predicate prefix and 21 bytes with
one. It is reached by a three-operand instruction with two `disp32` memory
operands and an `imm32` third operand, such as
`ADD [disp32A],imm32,[disp32B]`: one opcode, two 7-byte memory operands,
and one 5-byte immediate operand. There are no shorter reserved encodings
for the same operand values: an implementation MUST use the representation
defined here.

An unassigned opcode, a reserved tag, a nonzero reserved tag payload, an
illegal address-descriptor combination, a width mismatch, a byte data
operand on a dword-only schema, or a third memory operand raises `#UD` before any
architectural state changes. Software MUST NOT execute reserved encodings.

## Predicate prefix

A predicate prefix is one byte:

```text
bits 7..4   bits 3..0
  1111        cccc
```

The high nibble `1111` is the indicator. The low nibble is one of the
sixteen condition codes in [Condition Codes](#condition-codes). The prefix
byte is `F0H + cc`.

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
primary opcode. A prefix applies to exactly the next instruction and is
part of its length.

The predicate is evaluated from the EFLAGS value present before the
instruction. If the condition is true, the instruction executes normally.
If the condition is false, the complete instruction is architecturally a
NOP:

- no general register, `EFLAGS` bit, memory location, or `r2/rSP` value
  changes beyond normal sequential advancement of `EIP`;
- no memory operand is accessed and no data-dependent exception (`#DE`,
  `#GP`, or `#PF`) is raised by the skipped operation;
- `#UD` for a reserved opcode, illegal operand tag, invalid width, or a
  third memory operand is still raised because the whole instruction must be
  decoded and validated to determine its length;
- an instruction-fetch `#PF` can still occur on any byte that must be
  fetched.

The documentation notation is:

```text
PRED cc instruction
```

For example, `PRED NE JMP target` means jump when `ZF = 0`. There are no
`Jcc`, `SETcc`, or `CMOVcc` opcode families. A prefix followed by another
prefix byte (`F0H`–`FFH`) raises `#UD`. A prefix without a complete following
instruction raises `#UD`, unless instruction fetching raises `#PF`.

## Operand tags

Every operand begins with one tag byte. Bits 7:5 are the kind; bits 4:0
carry a register code or kind-specific selector.

| Kind | Tag bits 7:5 | Payload / following bytes |
|:---:|:---:|:---|
| `reg8` | `000` | Low five bits are the GPR code; selects `rXL` |
| `reg32` | `001` | Low five bits are the GPR code; selects `rX` |
| `mem8` | `010` | Low five bits MUST be zero; followed by a 16-bit address descriptor and displacement |
| `mem32` | `011` | Low five bits MUST be zero; followed by a 16-bit address descriptor and displacement |
| `imm8` | `100` | Low five bits MUST be zero; followed by one immediate byte |
| `imm32` | `101` | Low five bits MUST be zero; followed by four immediate bytes |
| `special` | `110` | Low five bits select `EFLAGS` (`0`), `REL32` (`1`), or `EA` (`2`); other values reserved |
| reserved | `111` | `#UD` |

The exact tag byte ranges are:

| Operand | Byte values |
|:---|:---|
| `reg8` | `00H`–`1FH`, with low five bits = register code `0`–`31` |
| `reg32` | `20H`–`3FH` |
| `mem8` | `40H` |
| `mem32` | `60H` |
| `imm8` | `80H` |
| `imm32` | `A0H` |
| `EFLAGS` | `C0H` |
| `REL32` | `C1H` |
| `EA` (address expression only) | `C2H` |

A `reg8` operand is one of `r0L`–`r31L`; a `reg32` operand is one of
`r0`–`r31`. There are no byte fields in other positions of a GPR and no
register names embedded in opcodes.

`REL32` is followed by four displacement bytes. `EA` is followed by a
16-bit address descriptor and optional displacement; it computes an
effective address but does not access memory. It is used only for the
source of `LEA`. `EFLAGS` has no payload and is not one of the 32 GPRs.

## Address descriptor

A `mem8`, `mem32`, or `EA` operand after its tag contains a 16-bit address
descriptor in little-endian byte order:

| Bits | Field | Meaning |
|:---:|:---|:---|
| 15 | `Bpresent` | A base register is present |
| 14 | `Ipresent` | An index register is present |
| 13:12 | `scale` | `00` = 1, `01` = 2, `10` = 4, `11` = 8 |
| 11:7 | `base` | Five-bit GPR code when `Bpresent = 1`; zero otherwise |
| 6:2 | `index` | Five-bit GPR code when `Ipresent = 1`; zero otherwise |
| 1:0 | `dispMode` | `00` = none, `01` = disp8, `10` = disp32, `11` = EIP-relative disp32 |

The effective address is:

```text
baseTerm = Bpresent ? baseRegister : (dispMode = 11 ? EIP_next : 0)
EA = baseTerm
   + (Ipresent ? indexRegister × scale : 0)
   + displacement
```

`EIP_next` is the address of the instruction after the complete instruction,
including its predicate prefix and all immediate bytes. Additions wrap
modulo 2^32. The EIP-relative form is valid only when `Bpresent=0` and the
`base` field is zero; when `dispMode=11`, an index is optional:

```text
[EIP + disp32]                  ; Ipresent = 0
[EIP + index*scale + disp32]    ; Ipresent = 1
```

The scale is `1`, `2`, `4`, or `8`; the addition wraps modulo 2^32. There
is no sentinel register code: any code `0`–`31` is a real base or index
when its presence bit is one. In particular, `r4` may be used as an index,
and `r5`, `r13`, `r21`, and `r29` may be used without a displacement.

Canonical validity rules:

- If `Bpresent = 0`, the `base` field MUST be zero.
- If `Ipresent = 0`, the `index` field and `scale` MUST both be zero.
- If both `Bpresent` and `Ipresent` are zero, `dispMode` MUST be `10`
  (absolute `disp32`) or `11` (EIP-relative `disp32`).
- `dispMode = 11` requires `Bpresent = 0`; `Ipresent` may be zero or one.
  The base field is zero and the index fields follow the normal canonical
  rules.
- If `dispMode = 00`, no displacement bytes follow; if `01`, one signed
  byte follows; if `10` or `11`, four little-endian bytes follow. A `disp8` is
  sign-extended before addition. A `disp32` is a 32-bit two's-complement
  displacement added modulo 2^32.

These rules allow all of:

```text
[disp32]
[base]
[base + disp8]
[base + disp32]
[index*scale + disp32]
[base + index*scale]
[base + index*scale + disp8]
[base + index*scale + disp32]
[EIP + disp32]
[EIP + index*scale + disp32]
```

EIP is an implicit base and has no five-bit GPR code; all 32 register codes
remain available for real GPRs. `LEA` uses the same descriptor, including the
EIP-relative form, but its `EA` operand has no memory width and never performs
a data access.

## Operand widths and immediate rules

A tag carries its own width class. The instruction schema determines which
widths are legal and how the operation width is chosen.

### Fixed and flexible widths

- **Byte-or-dword operations:** `ADD`, `ADC`, `SUB`, `SBB`, `AND`, `OR`,
  `XOR`, `CMP`, `TEST`, `MOV`, `NOT`, `NEG`, `INC`, `DEC`, `SHL`/`SAL`,
  `SHR`, `SAR`, `ROL`, `ROR`.
- **Fixed byte source, dword destination:** `MOVSX`, `MOVZX`.
- **Dword-only operations:** `MUL`, `IMUL`, `MULH`, `IMULH`, `DIV`, `REM`,
  `IDIV`, `IREM`, `BT`, `BTS`, `BTR`, `BTC`, `BSF`, `BSR`, `BSWAP`,
  `CMPXCHG`, `PUSH`, `POP`, `CALL`, `JMP`, `LEA`, `CLF`, `STF`, `RVF`, and
  the `RET imm32` form.

For byte-or-dword operations with a destination, the destination tag
selects the width: `reg8` or `mem8` selects byte; `reg32` or `mem32` selects
dword. All non-immediate data operands and the destination MUST have that
width. For `CMP` and `TEST`, which have no destination, the first
non-immediate source selects the width. If both sources are immediate, two
`imm8` operands select a byte comparison and two `imm32` operands select a
dword comparison; mixing immediate widths raises `#UD`.

`imm8` is a short scalar immediate: in a dword operation it is sign-extended
from bit 7 to 32 bits. `imm32` is valid only where the selected operation
width is dword. A byte operation accepts `imm8` only. A `reg8` or `mem8`
data operand on a dword-only schema raises `#UD`; so does an `imm32` in a
byte operation. Width validity is checked even when the predicate is false.

`MOVSX` and `MOVZX` accept a `reg8`, `mem8`, or `imm8` source and a
`reg32` or `mem32` destination. Their immediate source is an 8-bit value
that is sign-extended or zero-extended to 32 bits. They do not accept an
`imm32` source.

Shift counts and bit indexes are **control values**, not data-width
operands. They may be `reg8`, `reg32`, `mem8`, `mem32`, `imm8`, or `imm32`;
the operation uses the low five bits of the value. They do not participate
in the data-width match and do not change the operation width. A memory
count or index still counts as a memory operand for the two-memory limit.

`PUSH` accepts a dword register or memory value, or an `imm8`/`imm32` scalar
that denotes a dword (an `imm8` is sign-extended). `POP` accepts a dword
register or memory destination. `RET imm32` accepts only `imm32`; a byte
stack adjustment is invalid. `CLF`, `STF`, and `RVF` accept a dword register
or memory mask, or an `imm8`/`imm32` dword mask; an `imm8` is sign-extended
before masking.

`JMP` and `CALL` accept a dword target: `REL32`, absolute `imm32`, `reg32`,
or `mem32`. A byte target (`reg8`, `mem8`, or `imm8`) raises `#UD`.
`LEA` accepts only an `EA` source and a `reg32` destination. `CMPXCHG` is
dword-only: `rExpected` must be `reg32`, `newSrc` may be any readable
dword source, and the destination must be `reg32` or `mem32`.

## Operand order and roles

The instruction form is source-first:

```text
src1, src2, dst
```

The destination is last and is never an immediate. A source is never
modified unless the instruction entry explicitly says it is read-write
(`CMPXCHG`'s `rExpected`). When the destination repeats a source, as in
`ADD r5,r6,r5` or `ADD [EA],rS,[EA]`, the instruction is an explicit
in-place operation; the repeated operand still counts as a separate
operand.

`CMPXCHG` is written:

```text
CMPXCHG rExpected, newSrc, dst
```

`rExpected` is a read-write GPR32 and must be a `reg32` tag. `newSrc` is a
readable dword source; `dst` is `reg32` or `mem32`. No other instruction
uses the `EA` special operand as a normal data source.

## Memory operand limit

An instruction may contain **at most two explicit memory operand slots**.
A slot is a `mem8` or `mem32` operand descriptor. The count is by slot,
not by distinct address:

```text
ADD [memA],[memB],rD       ; allowed (two source slots)
ADD [memA],rS,[memA]       ; allowed (two slots, same address)
ADD [memA],[memB],[memC]   ; forbidden: #UD
BTS [memBase],[memIndex],rD ; allowed (two slots)
```

A third memory operand is an invalid encoding and raises `#UD` before the
predicate is evaluated. Two slots with the same address remain two separate
memory accesses for ordinary instructions; the implementation may optimize
the address calculation but MUST NOT change the architectural ordering or
make the operation atomic. Only the memory destination of `CMPXCHG` is
locked and atomic.

`LEA`'s `EA` operand is an address expression, not a memory access, and does
not count as a memory operand slot. Implicit stack accesses are not an
explicit operand slot; stack instructions have at most one explicit memory
operand. Thus `PUSH [mem]`, `POP [mem]`, and `CALL [mem]` are permitted.

## Opcode and schema relation

There are 48 one-byte opcode schemas: one for each of the 47 instruction
families, plus a second schema for `RET imm32` (the no-operand `RET` uses
the primary family opcode). These base schemas occupy `00H`–`2FH` in
alphabetical family order. Volume 2 assigns additional primary schemas
outside the base range (`30H`–`35H` and `E0H`); all unassigned primary
values are reserved, and `F0H`–`FFH` are predicate prefixes. The exact
full assignment is given in [Opcode Map](appendix-b-opcode-map.md#appendix-b).

The tag stream alone does not decide the number of operands; the opcode
schema does. For example, `ADD` has exactly three operands
(`src1,src2,dst`), while `MOV` has exactly two (`src,dst`). `RET` has no
operand, and `RET imm32` has exactly one operand descriptor (`imm32`).
There is no optional trailing operand whose presence must be guessed from
the next instruction stream.

There are no separate immediate-width opcodes, direction bits, or byte/dword
opcode variants: the operands carry their width classes and the schema
validates them. There is no RX extension and no opcode-embedded register
field.

## Condition codes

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

## Worked encoding examples

The following examples show complete encodings. Spaces separate bytes and
are not part of the encoding. All examples omit a predicate prefix unless
shown; adding a valid prefix adds one byte at the front.

| Assembly syntax | Encoding | Length | Meaning |
|:---|:---|:---:|:---|
| `ADD r10,r8,r5` | `01 2A 28 25` | 4 | Three register tags; destination `r5` |
| `ADD r10,imm8 7,r12` | `01 2A 80 07 2C` | 5 | `imm8` is sign-extended to a dword |
| `ADD [r8+r9*4+10H],r10,r12` | `01 60 25 E4 10 2A 2C` | 7 | `mem32` tag, address descriptor `E425H`, `disp8 10H` |
| `ADD [r8],[r9],r10` | `01 60 00 84 60 80 84 2A` | 8 | Two memory sources, register destination |
| `ADD [r8+10H],r9,[r8+10H]` | `01 60 01 84 10 29 60 01 84 10` | 10 | Explicit in-place memory operation; two memory slots, not atomic |
| `SHL r10,r9L,r12` | `29 2A 09 2C` | 4 | Count register is a byte alias; low five bits used |
| `CMPXCHG r13,r12,[r10+8]` | `0D 2D 2C 60 01 85 08` | 7 | Source-first: expected, new value, destination |
| `MOV r31,[r8+r9*8+12345678H]` | `17 3F 60 26 F4 78 56 34 12` | 9 | Store `r31` to memory |
| `MOV r31,[EIP+12345678H]` | `17 3F 60 03 00 78 56 34 12` | 9 | Store `r31`; descriptor `0003H` selects EIP-relative `disp32` |
| `MOV [EIP+12345678H],r31` | `17 60 03 00 78 56 34 12 3F` | 9 | Load `r31` from EIP-relative memory |
| `LEA [EIP+r10*4+10H],r5` | `16 C2 2B 60 10 00 00 00 25` | 9 | Effective address is `EIP_next + r10*4 + 10H` |
| `BSWAP r17,r18` | `05 31 32` | 3 | Non-destructive unary operation |
| `JMP −5` | `15 C1 FB FF FF FF` | 6 | `REL32` special operand; target is five bytes before the next EIP |
| `PRED NE JMP −5` | `F5 15 C1 FB FF FF FF` | 7 | Prefix is included in the length and relative target |

For `ADD [r8+r9*4+10H],r10,r12`, the address descriptor word is `E425H`:
`Bpresent=1`, `Ipresent=1`, scale 4, base `r8`, index `r9`, `dispMode=01`.
It is stored as the little-endian bytes `25 E4`. The `mem32` tag is `60H`.
The following `10H` is the signed `disp8`; then come the source register tag
`2AH` (`reg32 r10`) and destination tag `2CH` (`reg32 r12`).

For `MOV r31,[EIP+12345678H]`, the source reg32 tag `3FH` comes after the
opcode, then the `mem32` tag `60H` and descriptor `0003H` (bytes `03 00`):
`Bpresent=0`, `Ipresent=0`, `base=0`, `dispMode=11`; the following four bytes
`78 56 34 12` are the EIP-relative displacement. With operands reversed as
`MOV [EIP+12345678H],r31`, the `mem32` tag and descriptor come first and
the destination reg32 tag is last. For the `LEA` example, `Ipresent=1`,
scale 4, index `r10`, and `dispMode=11` produce descriptor `602BH` (bytes
`2B 60`); the resulting EA is `EIP_next + r10*4 + 10H` and no data memory is
accessed.

`ADD [r8+10H],r9,[r8+10H]` has two `mem32` slots with the same address; it
is the required explicit form of in-place memory addition. It reads the
first source, reads `r9`, calculates the result, then writes the destination
memory. Another execution context may run between those accesses; the
instruction is not an atomic read-modify-write.

## Removed encodings

There is no RX extension, no RX.R/RX.X/RX.B field, no ModR/M, no SIB, no R3
byte, no direction bit, no opcode-embedded `+rd` field, and no immediate
group extension. The old two-operand and one-operand in-place forms of the
converted instructions are not aliases in revision 0.5.0. Old v0.2 opcode
numbers have no meaning in this map.

## How to read the instruction reference

Each instruction entry in [Instruction Set Reference](05-instruction-reference.md#instruction-set-reference)
uses the following sequence:

1. **Opcode, Instruction, and Description.** One row per accepted schema
   or distinguished form. The opcode is one byte. There are no RX/R3 or
   ModR/M columns. A schema row's operand spelling includes special names
   such as `rExpected` and `newSrc` where the roles are not simply
   `src1` and `src2`.
2. **Operation.** A precise algorithmic statement. `←` assigns; `[addr]`
   reads or writes the byte or dword at `addr`; `EA` is an effective
   address. The operation is normative.
3. **Description.** The programmer-visible purpose and the cases that need
   special attention, including width and memory-slot limits.
4. **Flags Affected.** Every status flag changed by the instruction. Any
   flag not named is unchanged. Appendix A supplies the shared equations.
5. **Exceptions.** The faults that can be produced. Every instruction can
   produce `#UD` for an illegal encoding; memory forms can produce `#PF`;
   the locked memory `CMPXCHG` can also produce `#GP`; divide and remainder
   forms can produce `#DE`.

An optional `Notes` paragraph may follow the Exceptions paragraph.

The operand order is source-first and destination-last. All ordinary
operands, including the destination, use the tagged operand format. The
assembler syntax is a documentation convention; the encoding is determined
only by the tag stream, the opcode schema, and the byte payloads.

There are no cycle columns. This volume specifies architectural results, not
performance. It also has one execution model, one flag model, and one
exception section per entry; the real-mode and virtual-8086 exception lists
of the 80386 manual do not apply.
