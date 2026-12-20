## LEA — Load Effective Address

| Opcode | Instruction | Description |
|:---|:---|:---|
| `16` | `LEA EA,dst` | Load a computed effective address into a dword register |

`EA` is the special address-expression operand (`C2H`) followed by a 16-bit
address descriptor and optional displacement. `dst` is `reg32` only. The
source expression is not a memory access. Byte destination operands raise
`#UD`.

**Operation**

```text
DST ← EA(SRC);                   (* modulo 2^32; no memory access *)
```

**Description**

Computes the effective address of the address expression and writes that
32-bit value to the destination. Every valid base/index/scale/displacement
combination in [Instruction Encoding](03-instruction-encoding.md#instruction-encoding)
is accepted, including base-only, index-only, no-base/disp32, and all 32
registers as base or index. `LEA` does not read memory at the computed
address and its `EA` source does not count as a memory operand slot. The old
RX/ModR/M `LEA r32,m` encoding is removed.

**Flags Affected**

None.

**Exceptions**

`#UD` if the source is not an `EA` operand, the destination is not `reg32`,
or the address descriptor is invalid. No data `#PF` is raised by the address
calculation.

## MOV — Move Data

| Opcode | Instruction | Description |
|:---|:---|:---|
| `17` | `MOV src,dst` | Copy a byte or dword, or transfer EFLAGS |

Without EFLAGS, `MOV` is byte-or-dword; `dst` selects the width. The source
may be a register, memory, or immediate, and the destination a register or
memory of the same width. Memory-to-memory moves are allowed and use two
memory slots. With one `EFLAGS` operand, the other operand is a dword
register, memory, or immediate (`imm8` is sign-extended); byte operands are
invalid for that form.

**Operation**

```text
(* ordinary register/memory forms *)
DST ← SRC;

(* source EFLAGS, destination is reg32 or mem32 *)
DST ← ZeroExtend32(EFLAGS AND 0000001FH);

(* source is reg32, mem32, imm8, or imm32; destination EFLAGS *)
EFLAGS ← (SRC AND 0000001FH);

(* no form performs an arithmetic flag update *)
```

**Description**

The ordinary forms copy a byte or dword source to a destination. The
destination is not read as a source. A byte destination register alias
changes only bits 7:0; a byte memory destination writes exactly one byte.
`MOV src,dst` is source-first; the source is never modified. Memory-to-memory
copies are ordinary two-slot instructions and are not atomic.

The special `EFLAGS` operand uses the same tag stream. `MOV EFLAGS,dst`
copies the defined flags, zero-extended to 32 bits, into a dword register or
memory. `MOV src,EFLAGS` loads only defined flag bits from a dword register,
memory, or immediate and ignores reserved bits. No `MOV` form computes
arithmetic flags; only a destination that is explicitly `EFLAGS` is changed
by a load. The old destination-first `MOV dst,src` and RX/ModR/M encodings
are removed.

**Flags Affected**

Ordinary forms and `MOV EFLAGS,dst` leave EFLAGS unchanged. `MOV src,EFLAGS`
loads defined bits from the source and calculates no other flag bits.

**Exceptions**

`#UD` for an invalid width, illegal EFLAGS pairing, invalid operand class,
or more than two memory operands. `#PF` if an ordinary memory access fails.
Two memory operands with the same address remain two slots and are not
atomic.

## MOVSX — Move with Sign Extension

| Opcode | Instruction | Description |
|:---|:---|:---|
| `18` | `MOVSX src,dst` | Sign-extend a byte source into a dword destination |

`src` is a byte register, memory byte, or `imm8`; `dst` is `reg32` or
`mem32`. `imm32` is invalid. Memory-to-memory forms use two memory slots.

**Operation**

```text
DST ← SignExtend8(SRC);
```

**Description**

Reads a byte source, copies its bit 7 into bits 31:8, and writes the dword
result to the destination. The implicit immediate source is an 8-bit value.
The old RX/ModR/M and destination-first form are removed.

**Flags Affected**

None.

**Exceptions**

`#UD` for an invalid source or destination class, `imm32` source, or more
than two memory operands. `#PF` if a required memory access fails.

## MOVZX — Move with Zero Extension

| Opcode | Instruction | Description |
|:---|:---|:---|
| `19` | `MOVZX src,dst` | Zero-extend a byte source into a dword destination |

`src` is a byte register, memory byte, or `imm8`; `dst` is `reg32` or
`mem32`. `imm32` is invalid. Memory-to-memory forms use two memory slots.

**Operation**

```text
DST ← ZeroExtend8(SRC);
```

**Description**

Reads a byte source, writes it into bits 7:0 of the destination, and clears
bits 31:8. The old RX/ModR/M and destination-first form are removed.

**Flags Affected**

None.

**Exceptions**

`#UD` for an invalid source or destination class, `imm32` source, or more
than two memory operands. `#PF` if a required memory access fails.

## MUL — Unsigned Multiply, Low Dword

| Opcode | Instruction | Description |
|:---|:---|:---|
| `1A` | `MUL src1,src2,dst` | Unsigned low-dword product of two dword sources |

`MUL` is dword-only and non-destructive. Both sources are readable dword
values and `dst` is `reg32` or `mem32`. `imm8` is sign-extended as a short
dword immediate; `imm32` is allowed. The old two-operand form is removed.

**Operation**

```text
a ← ZeroExtend64(SRC1);
b ← ZeroExtend64(SRC2);
product ← a × b;
DST ← Low32(product);
CF ← OF ← (High32(product) ≠ 0);
PF ← EvenParity(LowByte(DST));  ZF ← (DST = 0);  SF ← DST[31];
```

**Description**

Multiplies the two unsigned dword sources and writes the low 32 bits of the
64-bit product. `CF` and `OF` report whether the full product fits in the
low dword. `MULH` returns the high dword. There is no implicit accumulator
or high-half register. `MUL r5,r6,r5` is explicit in-place form.

**Flags Affected**

`CF` and `OF` report unsigned 64-bit overflow past the low dword. `PF`,
`ZF`, and `SF` are set from the low dword result. All other flags are
unchanged.

**Exceptions**

`#UD` for a byte data operand, invalid width/role, or reserved encoding. `#PF`
if a required memory access fails.

## MULH — Unsigned Multiply, High Dword

| Opcode | Instruction | Description |
|:---|:---|:---|
| `1B` | `MULH src1,src2,dst` | Unsigned high-dword product of two dword sources |

`MULH` is dword-only and non-destructive. Sources are readable dword values
and `dst` is `reg32` or `mem32`. Byte data operands raise `#UD`.

**Operation**

```text
a ← ZeroExtend64(SRC1);
b ← ZeroExtend64(SRC2);
product ← a × b;
DST ← High32(product);
CF ← 0;  OF ← 0;
PF ← EvenParity(LowByte(DST));  ZF ← (DST = 0);  SF ← DST[31];
```

**Description**

Forms the unsigned 64-bit product and writes its high dword to `dst`.
The low half is not returned; save both original operands in other registers
before `MULH` if the low half is also needed, then use `MUL` on those saved
operands. There is no implicit accumulator or high-half register.

**Flags Affected**

`CF` and `OF` are cleared. `PF`, `ZF`, and `SF` are set from the high dword
result. All other flags are unchanged.

**Exceptions**

`#UD` for a byte data operand, invalid width/role, or reserved encoding. `#PF`
if a required memory access fails.

## NEG — Two's Complement Negate

| Opcode | Instruction | Description |
|:---|:---|:---|
| `1C` | `NEG src,dst` | Negate a byte or dword source into dst |

`NEG` is byte-or-dword and non-destructive. The source is readable at the
selected width; `dst` is a writable register or memory at that width. The
old single-operand in-place form is removed.

**Operation**

```text
(result, CF, PF, ZF, SF, OF) ← SUB_FLAGS(0, SRC, 0);
DST ← result;
```

**Description**

Replaces the destination with the two's-complement negation of the source.
A nonzero source produces `CF=1`; a zero source produces `CF=0`. The most
negative signed value of the selected width is unchanged by negation and
sets `OF`. `NEG r5,r5` is explicit in-place form.

**Flags Affected**

`CF`, `PF`, `ZF`, `SF`, and `OF` are set by `SUB_FLAGS(0, SRC, 0)`. All
other flags are unchanged.

**Exceptions**

`#UD` for an invalid width/role, reserved encoding, or more than two memory
operands. `#PF` if a required memory access fails.

## NOP — No Operation

| Opcode | Instruction | Description |
|:---|:---|:---|
| `1D` | `NOP` | Perform no operation |

`NOP` has no operands. A predicate prefix may precede it; either predicate
result is an architectural no-op beyond instruction advancement.

**Operation**

```text
(* no architectural state change *)
```

**Description**

Advances `EIP` past its one opcode byte, or past a preceding predicate
prefix plus the opcode, without changing any other state. It is not an alias
for another encoding.

**Flags Affected**

None.

**Exceptions**

None for the defined encoding.

## NOT — One's Complement

| Opcode | Instruction | Description |
|:---|:---|:---|
| `1E` | `NOT src,dst` | Complement every bit of a byte or dword source into dst |

`NOT` is byte-or-dword and non-destructive. The source is readable at the
selected width; `dst` is a writable register or memory at that width. The
old single-operand in-place form is removed.

**Operation**

```text
DST ← NOT SRC;
```

**Description**

Replaces every bit of the destination with the complement of the source.
It is a bitwise inversion and changes no flag. `NOT r5,r5` is explicit
in-place form.

**Flags Affected**

None.

**Exceptions**

`#UD` for an invalid width/role, reserved encoding, or more than two memory
operands. `#PF` if a required memory access fails.

## OR — Logical OR

| Opcode | Instruction | Description |
|:---|:---|:---|
| `1F` | `OR src1,src2,dst` | Bitwise OR of two operands into dst |

`OR` is byte-or-dword; `dst` selects the width. `imm8` is sign-extended when
the operation is dword.

**Operation**

```text
result ← SRC1 OR SRC2;
DST ← result;
CF ← 0;  OF ← 0;
SF ← SignBit(result);
ZF ← (result = 0);
PF ← EvenParity(LowByte(result));
```

**Description**

Performs a bitwise disjunction. The sources are unchanged. The old
two-operand forms are removed.

**Flags Affected**

`CF` and `OF` are cleared; `SF`, `ZF`, and `PF` are set from the result. All
other flags are unchanged.

**Exceptions**

`#UD` for an invalid encoding, width mismatch, or more than two memory
operands. `#PF` if a required memory access fails.

## POP — Pop Stack

| Opcode | Instruction | Description |
|:---|:---|:---|
| `20` | `POP dst` | Pop a dword from the r2 stack into dst |

`POP` is dword-only and has one destination operand, `reg32` or `mem32`.
`r2/rSP` is implicit. The old RX/ModR/M and separate opcode-group encoding
are removed.

**Operation**

```text
value ← Read32(r2);
newSP ← r2 + 4;                   (* modulo 2^32 *)
IF destination is a register THEN
    destAddress ← none;
ELSE
    destAddress ← EA(dst) computed with r2 replaced by newSP;
FI;
IF destination is register r2 THEN
    r2 ← value;                   (* popped value becomes the new rSP *)
ELSE
    r2 ← newSP;
    IF destination is memory THEN Write32(destAddress, value);
    ELSE dst ← value;
    FI;
FI;
```

**Description**

Reads the dword at the top of the `r2/rSP` stack and advances `r2` by four.
For a memory destination, the destination effective address is computed
after the stack-pointer increment, so an address based on `r2` uses the new
`r2`. If the destination register is `r2`, the popped value becomes the
final stack pointer. A memory destination overlapping the stack slot is
written after the slot is read. A false predicate performs none of these
accesses or updates.

**Flags Affected**

None.

**Exceptions**

`#UD` for a byte destination, invalid role, or reserved encoding. `#PF` if
the stack read or destination write cannot be completed.

## PUSH — Push onto Stack

| Opcode | Instruction | Description |
|:---|:---|:---|
| `21` | `PUSH src` | Push a dword value onto the r2 stack |

`PUSH` is dword-only and has one source operand: `reg32`, `mem32`, `imm32`,
or a sign-extended `imm8`. `r2/rSP` is implicit. The old RX/ModR/M and
opcode-varying immediate forms are removed.

**Operation**

```text
value ← SRC;                     (* read a memory source before r2 changes *)
r2 ← r2 − 4;                      (* modulo 2^32 *)
Write32(r2, value);
```

**Description**

Decrements `r2/rSP` by four and writes the dword source at the new top of
stack. A memory source's effective address is computed and the dword read
before `r2` is decremented; an address using `r2` uses its old value.
`PUSH r2` pushes the old stack pointer. The short immediate `imm8` is
sign-extended to 32 bits; for example `PUSH imm8 FFH` pushes `FFFFFFFFH`. A
false predicate performs neither the source read nor the stack write.

**Flags Affected**

None.

**Exceptions**

`#UD` for a byte register/memory source, invalid role, or reserved encoding.
`#PF` if the source memory read or stack write cannot be completed.
