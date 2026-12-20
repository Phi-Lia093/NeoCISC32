## LEA — Load Effective Address

| Opcode | Instruction | Description |
|:---|:---|:---|
| `49` | `LEA r32, m` | Load effective address of memory operand into a register |

RX and ModR/M are mandatory. `reg` selects the destination and the `r/m`
field must specify memory with `mod ≠ 11`.

**Operation**

```text
DEST ← EA(SRC);                   (* modulo 2^32; no memory access *)
```

**Description**

`LEA` computes the 32-bit effective address of its memory operand and
writes that value into the destination register. Every valid addressing
expression in [Instruction Encoding](03-instruction-encoding.md#instruction-encoding)
is accepted, including a base, scaled index, 8-bit or 32-bit displacement,
or a no-base indexed form. The calculation wraps modulo 2^32.

`LEA` does not read memory at the computed address and therefore cannot
raise `#PF` by itself. It can compute address expressions such as
`r5 + r6*4 + 8` or obtain the address of a stack object without using an
`ADD`. A `mod = 11` form is illegal and raises `#UD`.

**Flags Affected**

None.

**Exceptions**

`#UD` if the ModR/M byte selects a register operand or uses a reserved
encoding. `#PF` is not raised because `LEA` performs no data access.

## MOV — Move Data

| Opcode | Instruction | Description |
|:---|:---|:---|
| `40` | `MOV r/m8, r8` | Copy byte register to r/m8 |
| `41` | `MOV r/m32, r32` | Copy dword register to r/m32 |
| `42` | `MOV r8, r/m8` | Copy r/m8 to byte register |
| `43` | `MOV r32, r/m32` | Copy r/m32 to dword register |
| `44 /0` | `MOV r/m8, imm8` | Copy immediate byte to r/m8 |
| `45 /0` | `MOV r/m32, imm32` | Copy immediate dword to r/m32 |
| `70 /0` | `MOV r32, EFLAGS` | Copy the defined EFLAGS bits into a general register |
| `71 /0` | `MOV EFLAGS, r32` | Copy the defined bits of a general register into EFLAGS |
| `72` | `MOV EFLAGS, imm32` | Copy the defined bits of an immediate dword into EFLAGS |

The first six rows use RX and ModR/M. The `70` and `71` forms also use RX
and ModR/M, with `mod = 11` and `reg = /0`; `r/m` selects the general
register. `72` has no RX or ModR/M.

**Operation**

```text
(* ordinary forms 40–45 *)
DEST ← SRC;

(* flags-reading form 70 *)
DEST_GPR ← ZeroExtend32(EFLAGS AND 000008C5H);

(* flags-loading forms 71 and 72 *)
EFLAGS ← (SRC AND 000008C5H);

(* no form performs an arithmetic flag update *)
```

**Description**

The ordinary forms of `MOV` copy a byte or dword between a register and
memory, between two registers, from memory to a register, or from an
immediate to a register or memory. The destination is not read as an
operand. A byte move to a register alias updates only bits 7:0; a byte move
to memory writes exactly one byte. The immediate forms use `r/m` for the
destination and require `reg = /0`.

The flags forms are the only `MOV` forms involving the independent EFLAGS
register:

- `MOV r32, EFLAGS` copies the zero-extended defined flags into `r32`;
- `MOV EFLAGS, r32` loads flags from the low 32 bits of `r32`;
- `MOV EFLAGS, imm32` loads flags from the immediate.

In all cases only bits 0, 2, 6, 7, and 11 are written; reserved bits are
ignored and remain zero. No `MOV` form writes any other memory or register
as an implicit flag result. `MOV` does not perform an arithmetic flag
update: ordinary forms leave EFLAGS unchanged, and the forms with EFLAGS
as destination only replace its bits with the masked source value.

**Flags Affected**

The ordinary forms leave EFLAGS unchanged. `MOV r32, EFLAGS` leaves EFLAGS
unchanged. `MOV EFLAGS, r32` and `MOV EFLAGS, imm32` replace the defined
EFLAGS bits from the source and do not compute any additional flag bits.

**Exceptions**

`#UD` for an illegal ModR/M extension or other reserved encoding. `#PF`
if an ordinary memory source cannot be read or a memory destination cannot
be written. A fault leaves architectural state unchanged.

## MOVSX — Move with Sign Extension

| Opcode | Instruction | Description |
|:---|:---|:---|
| `48` | `MOVSX r32, r/m8` | Sign-extend a byte source to a dword register |

RX and ModR/M are mandatory.

**Operation**

```text
DEST ← SignExtend8(SRC);
```

**Description**

`MOVSX` reads a byte source, copies its bit 7 into bits 31:8 of the dword
destination, and writes the resulting dword. The source may be `rXL` or a
memory byte. It is the instruction for converting a signed byte to a
signed dword without changing the arithmetic flags. There is no 16-bit
sign-extension form in this edition.

**Flags Affected**

None.

**Exceptions**

`#UD` for an illegal encoding. `#PF` if a byte source in memory cannot be
read.

## MOVZX — Move with Zero Extension

| Opcode | Instruction | Description |
|:---|:---|:---|
| `47` | `MOVZX r32, r/m8` | Zero-extend a byte source to a dword register |

RX and ModR/M are mandatory.

**Operation**

```text
DEST ← ZeroExtend8(SRC);
```

**Description**

`MOVZX` reads a byte source, writes it into bits 7:0 of the destination,
and clears bits 31:8. The source may be `rXL` or a memory byte. It is
commonly used after a byte load because a byte operation changes only the
low byte of its register. There is no 16-bit zero-extension form.

**Flags Affected**

None.

**Exceptions**

`#UD` for an illegal encoding. `#PF` if a byte source in memory cannot be
read.

## MUL — Unsigned Multiply, Low Dword

| Opcode | Instruction | Description |
|:---|:---|:---|
| `C0` | `MUL r32, r/m32` | Unsigned low-dword product of destination and source |

RX and ModR/M are mandatory. `reg` names the first multiplicand and the
destination; `r/m` names the second source.

**Operation**

```text
a ← ZeroExtend64(DEST);
b ← ZeroExtend64(SRC);
product ← a × b;                  (* unsigned 64-bit product *)
DEST ← Low32(product);
CF ← OF ← (High32(product) ≠ 0);
PF ← EvenParity(LowByte(DEST));  ZF ← (DEST = 0);  SF ← DEST[31];
```

**Description**

`MUL` multiplies the old unsigned destination dword by the source and
writes the low 32 bits of the product back to the destination. It is a
normal two-address instruction with no hidden accumulator or high-half
register. `MULH` returns the high 32 bits using the same two operands; the
low and high instructions are independent.

`CF` and `OF` are set when the full unsigned product does not fit in 32
bits (`High32(product) ≠ 0`). On success all condition flags are defined:
`PF`, `ZF`, and `SF` describe the low dword result.

**Flags Affected**

`CF` and `OF` report whether the unsigned 64-bit product fits in the low
dword. `PF`, `ZF`, and `SF` are set from the low dword result. All other
flags are unchanged.

**Exceptions**

`#UD` for an illegal encoding. `#PF` if a memory source operand cannot be
read.

## MULH — Unsigned Multiply, High Dword

| Opcode | Instruction | Description |
|:---|:---|:---|
| `C4` | `MULH r32, r/m32` | Unsigned high-dword product of destination and source |

RX and ModR/M are mandatory. `reg` names the first multiplicand and the
destination; `r/m` names the second source.

**Operation**

```text
a ← ZeroExtend64(DEST);
b ← ZeroExtend64(SRC);
product ← a × b;                  (* unsigned 64-bit product *)
DEST ← High32(product);
CF ← 0;  OF ← 0;
PF ← EvenParity(LowByte(DEST));  ZF ← (DEST = 0);  SF ← DEST[31];
```

**Description**

`MULH` forms the unsigned 64-bit product of its two explicit operands and
writes the high 32 bits into the destination, overwriting the first
multiplicand. The low half is not returned; save both original operands in
other registers before `MULH` if the low half is also needed, then use
`MUL` on those saved operands. There is no implicit accumulator or
high-half register.

**Flags Affected**

`CF` and `OF` are cleared. `PF`, `ZF`, and `SF` are set from the high
dword result. All other flags are unchanged.

**Exceptions**

`#UD` for an illegal encoding. `#PF` if a memory source operand cannot be
read.

## NEG — Two's Complement Negate

| Opcode | Instruction | Description |
|:---|:---|:---|
| `28 /1` | `NEG r/m8` | Negate r/m8 |
| `29 /1` | `NEG r/m32` | Negate r/m32 |

RX and ModR/M are mandatory.

**Operation**

```text
(result, CF, PF, ZF, SF, OF) ← SUB_FLAGS(0, DEST, 0);
DEST ← result;
```

**Description**

`NEG` replaces its operand by its two's-complement negation, equivalent to
subtracting it from zero. A nonzero operand produces a set `CF`; a zero
operand clears `CF`. The most negative signed value of the operand width is
unchanged by negation and sets `OF`.

**Flags Affected**

`CF`, `PF`, `ZF`, `SF`, and `OF` are set by `SUB_FLAGS(0, DEST, 0)`. In
particular `CF` is zero when the original operand was zero and one
otherwise. All other flags are unchanged.

**Exceptions**

`#UD` for an illegal ModR/M extension or other reserved encoding. `#PF`
if a memory operand cannot be read or written.

## NOP — No Operation

| Opcode | Instruction | Description |
|:---|:---|:---|
| `AB` | `NOP` | Perform no operation |

`NOP` has no RX or ModR/M. It may be preceded by a predicate prefix; both
a true and a false predicate produce the same no-op architectural result.

**Operation**

```text
(* no architectural state change *)
```

**Description**

`NOP` advances `EIP` past its single opcode byte, or past a preceding
predicate prefix plus the opcode byte, without changing any other state.
It is not an alias for another instruction's encoding.

**Flags Affected**

None.

**Exceptions**

None for a defined encoding.

## NOT — One's Complement

| Opcode | Instruction | Description |
|:---|:---|:---|
| `28 /0` | `NOT r/m8` | Complement all bits of r/m8 |
| `29 /0` | `NOT r/m32` | Complement all bits of r/m32 |

RX and ModR/M are mandatory.

**Operation**

```text
DEST ← NOT DEST;
```

**Description**

`NOT` replaces every bit of its destination with its complement. It is a
bitwise inversion and changes no flag. The operand may be a byte or dword
register or memory location.

**Flags Affected**

None.

**Exceptions**

`#UD` for an illegal ModR/M extension or other reserved encoding. `#PF`
if a memory operand cannot be read or written.

## OR — Logical OR

| Opcode | Instruction | Description |
|:---|:---|:---|
| `04` | `OR r/m8, r8` | Bitwise OR byte register with r/m8 |
| `05` | `OR r/m32, r32` | Bitwise OR dword register with r/m32 |
| `06` | `OR r8, r/m8` | Bitwise OR r/m8 with byte register |
| `07` | `OR r32, r/m32` | Bitwise OR r/m32 with dword register |
| `20 /1` | `OR r/m8, imm8` | Bitwise OR r/m8 with immediate |
| `21 /1` | `OR r/m32, imm32` | Bitwise OR r/m32 with immediate dword |
| `22 /1` | `OR r/m32, imm8` | Bitwise OR r/m32 with sign-extended imm8 |

Each row uses ModR/M and its mandatory RX byte.

**Operation**

```text
result ← DEST OR SRC;
DEST ← result;
CF ← 0;  OF ← 0;
SF ← SignBit(result);
ZF ← (result = 0);
PF ← EvenParity(LowByte(result));
```

**Description**

`OR` performs a bitwise logical disjunction on every bit position. It is
typically used to set selected bits. Immediate operands are extended to the
destination width before the operation. The source is unchanged.

**Flags Affected**

`CF` and `OF` are cleared. `SF`, `ZF`, and `PF` are set from the result.
All other flags are unchanged.

**Exceptions**

`#UD` for an illegal encoding. `#PF` if a memory operand cannot be read or
written.

## POP — Pop Stack

| Opcode | Instruction | Description |
|:---|:---|:---|
| `4D /0` | `POP r/m32` | Pop dword from stack into register or memory |

RX and ModR/M are mandatory.

**Operation**

```text
value ← Read32(r2);               (* old top of stack *)
newSP ← r2 + 4;                   (* modulo 2^32 *)
IF destination is a register THEN
    destAddress ← none;
ELSE
    destAddress ← EA(DEST) computed with r2 replaced by newSP;
FI;
IF destination is register r2 THEN
    r2 ← value;                   (* popped value becomes the new rSP *)
ELSE
    r2 ← newSP;
    IF destination is memory THEN Write32(destAddress, value);
    ELSE DEST ← value;
    FI;
FI;
```

**Description**

`POP` reads the dword at the current top of stack (`r2/rSP`) and advances
`r2` by four. The destination is a dword register or memory dword encoded
by `r/m`; `reg` is reserved as `/0`. For a memory destination, the effective
address is computed after the stack-pointer increment. Thus an address
based on `r2` refers to the new `r2`, not the old top.

If the destination register is `r2`, the loaded value replaces the
incremented stack pointer and becomes the final `r2`. The old top slot has
still been consumed. A memory destination that overlaps the stack slot is
written after the slot has been read. A false predicate performs none of
these accesses or updates.

**Flags Affected**

None.

**Exceptions**

`#UD` for an illegal ModR/M extension or other reserved encoding. `#PF`
if the stack read or destination memory write cannot be completed.

## PUSH — Push onto Stack

| Opcode | Instruction | Description |
|:---|:---|:---|
| `4C /0` | `PUSH r/m32` | Push dword register or memory operand |
| `4E` | `PUSH imm32` | Push immediate dword |
| `4F` | `PUSH imm8` | Push sign-extended immediate byte |

The `4C` form uses RX and ModR/M; the immediate forms have no RX.

**Operation**

```text
IF opcode is 4EH THEN value ← imm32;
ELSE IF opcode is 4FH THEN value ← SignExtend8(imm8);
ELSE value ← SRC;                (* read before r2 is decremented *)
FI;
r2 ← r2 − 4;                      (* modulo 2^32 *)
Write32(r2, value);
```

**Description**

`PUSH` decrements `r2/rSP` by four and writes a dword at the new top of
stack. For a memory operand, the effective address is computed and the
dword read before `r2` is decremented; an address using `r2` therefore uses
the value from before the push. The register form `PUSH r2` pushes the old
value of `r2` from before the decrement. For the `r/m32` form, ModR/M `reg`
is reserved as `/0`.

`PUSH imm32` places the 32-bit immediate directly on the stack.
`PUSH imm8` sign-extends its byte operand to 32 bits first, so immediate
`FFH` pushes `FFFFFFFFH`. Only dword stack operands exist. A false predicate
performs neither the source read nor the stack write.

**Flags Affected**

None.

**Exceptions**

`#UD` for an illegal ModR/M extension or other reserved encoding. `#PF`
if a source memory operand cannot be read or the stack write cannot be
completed.
