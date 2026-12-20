## CALL — Call Procedure

| Opcode | Instruction | Description |
|:---|:---|:---|
| `92` | `CALL rel32` | Push next EIP and branch relative |
| `93 /0` | `CALL r/m32` | Push next EIP and branch indirectly |

The `93` form uses RX and ModR/M. No predicate prefix is included in the
opcode byte itself; an optional `PRED cc` prefix may precede it.

**Operation**

```text
nextEIP ← EIP + length(instruction);        (* includes any prefix *)
IF relative form THEN
    target ← nextEIP + SignExtend32(rel32); (* modulo 2^32 *)
ELSE
    target ← SRC;                           (* read before the push *)
FI;
r2 ← r2 − 4;                                (* r2 is rSP *)
[r2] ← nextEIP;
EIP ← target;
```

**Description**

`CALL` pushes the address of the instruction following the call onto the
stack and transfers control to the target. The relative form adds a
sign-extended 32-bit displacement to `nextEIP`. The indirect form reads the
dword target from a register or memory. For a memory operand, its effective
address is computed with the `r2` value before the call pushes anything.
`r2` is the only general register used implicitly.

Only a near call is defined. The pushed value is a 32-bit `EIP`, not a
code pointer containing a privilege level or segment selector. A call does
not change privilege level or select another stack. It does not allocate
argument dwords; software uses `PUSH`/`POP` or `RET imm32` under its own
calling convention.

A `PRED cc` prefix makes the call conditional: a false predicate skips the
target read, push, and `EIP` change completely.

**Flags Affected**

None.

**Exceptions**

`#UD` for an illegal ModR/M extension or other reserved encoding. `#PF`
if an indirect target memory operand cannot be read, if the return-address
store to the stack faults, or if fetching the target instruction faults. A
fault before the transfer completes leaves `EIP` and `r2` unchanged.

## CLF — Clear Flags by Mask

| Opcode | Instruction | Description |
|:---|:---|:---|
| `6A` | `CLF imm32` | Clear defined EFLAGS bits selected by immediate mask |
| `6D /0` | `CLF r32` | Clear defined EFLAGS bits selected by register mask |

The `6D` form uses RX and ModR/M with `mod = 11` and `reg = /0`; the
register is selected by `r/m`. `6A` has no RX.

**Operation**

```text
mask ← SRC AND 000008C5H;         (* defined bits only *)
EFLAGS ← EFLAGS AND (NOT mask);
```

**Description**

`CLF` clears the defined flags selected by its dword mask. Bit 0 selects
`CF`, bit 2 selects `PF`, bit 6 selects `ZF`, bit 7 selects `SF`, and bit
11 selects `OF`. Reserved mask bits are ignored; reserved EFLAGS bits stay
zero. A zero mask changes nothing. The instruction does not perform an
arithmetic operation and does not compute any other flag values.

`CLF` replaces the single-flag `CLC` without requiring separate
instructions for every flag. A false predicate suppresses the mask write.

**Flags Affected**

Only the bits of `EFLAGS` selected by `mask AND 000008C5H` are cleared.
All other `EFLAGS` bits are unchanged, with reserved bits remaining zero.

**Exceptions**

`#UD` for a reserved ModR/M form, a nonzero `reg` extension, a nonzero
unused RX field, or an illegal encoding of the register form.

## CMP — Compare

| Opcode | Instruction | Description |
|:---|:---|:---|
| `1C` | `CMP r/m8, r8` | Compare r/m8 with byte register |
| `1D` | `CMP r/m32, r32` | Compare r/m32 with dword register |
| `1E` | `CMP r8, r/m8` | Compare byte register with r/m8 |
| `1F` | `CMP r32, r/m32` | Compare dword register with r/m32 |
| `20 /7` | `CMP r/m8, imm8` | Compare r/m8 with immediate byte |
| `21 /7` | `CMP r/m32, imm32` | Compare r/m32 with immediate dword |
| `22 /7` | `CMP r/m32, imm8` | Compare r/m32 with sign-extended imm8 |

Each row uses ModR/M and its mandatory RX byte.

**Operation**

```text
a ← DEST;
b ← SRC;                         (* imm8 is sign-extended when DEST is dword *)
(result, CF, PF, ZF, SF, OF) ← SUB_FLAGS(a, b, 0);
(* result is discarded; neither operand is changed *)
```

**Description**

`CMP` subtracts the source from the destination and sets flags according
to that subtraction, discards the arithmetic result, and leaves both
operands unchanged. It is the usual instruction before a predicate prefix
on a later branch or other operation. Unsigned comparisons use `CF`;
signed and unsigned multi-flag conditions are defined by the condition
table for the predicate prefix.

**Flags Affected**

`CF`, `PF`, `ZF`, `SF`, and `OF` are written by `SUB_FLAGS` with borrow-in
zero. All other flags are unchanged.

**Exceptions**

`#UD` for an illegal encoding. `#PF` if a memory operand cannot be read.

## CMPXCHG — Compare and Exchange

| Opcode | Instruction | Description |
|:---|:---|:---|
| `4A` | `CMPXCHG r/m32, rExpected, rNew` | Compare destination with explicit expected value and conditionally replace it |

`CMPXCHG` uses RX, the R3 expected-register byte, and ModR/M. R3 names
`rExpected`; ModR/M `reg` names `rNew`; ModR/M `r/m` names the destination.
A memory destination is always locked; a register destination (`mod=11`)
is an ordinary register operation.

**Operation**

```text
old ← DEST;                       (* read memory or register before writes *)
expected ← rExpected;
replacement ← rNew;
(result, CF, PF, ZF, SF, OF) ← SUB_FLAGS(expected, old, 0);
IF expected = old THEN
    DEST ← replacement;
ELSE
    rExpected ← old;              (* DEST is unchanged *)
FI;
```

**Description**

`CMPXCHG` is an explicit-operand compare-and-exchange instruction. It
compares the old destination with `rExpected`. If they are equal, the
destination receives `rNew` and `ZF` is one. If they are unequal, the
destination is unchanged and the old destination is copied into
`rExpected`; `ZF` is zero. The other condition flags come from the same
subtraction as a `CMP` of `rExpected` and the old destination.

All operands are read before any result is written. Aliasing among
`rExpected`, `rNew`, and a register destination is therefore defined by
this operation. There is no implicit accumulator.

Every memory-destination `CMPXCHG` is a single globally atomic read-modify-
write and is included in the sequentially consistent memory order. It
always performs a locked access; there is no unlocked memory variant. The
memory dword must be naturally aligned; an unaligned locked access raises
`#GP`. Alignment is checked before paging. The memory form requires write
permission regardless of whether the comparison succeeds, so a read-only
or otherwise non-writable dword raises `#PF` even on the failure path. A
false predicate suppresses the memory access, lock, and every data exception
from the instruction.

**Flags Affected**

`CF`, `PF`, `ZF`, `SF`, and `OF` are written from `SUB_FLAGS(expected,
old, 0)`. In particular `ZF = 1` exactly when the exchange succeeds.

**Exceptions**

`#UD` for an illegal encoding, including a nonzero R3 reserved field. `#GP`
if the destination is memory and is not naturally aligned. `#PF` if a
memory destination cannot be accessed, including when it is not writable
on either the success or failure path. `#DE` cannot be raised.

## DEC — Decrement

| Opcode | Instruction | Description |
|:---|:---|:---|
| `28 /3` | `DEC r/m8` | Decrement r/m8 by one |
| `29 /3` | `DEC r/m32` | Decrement r/m32 by one |

RX and ModR/M are mandatory.

**Operation**

```text
(result, CF_ignored, PF, ZF, SF, OF) ← SUB_FLAGS(DEST, 1, 0);
DEST ← result;                    (* CF is not changed *)
```

**Description**

`DEC` subtracts one from its destination. It updates the status flags as
a subtraction of one would, except that `CF` keeps its old value. The
decrement wraps modulo the operand width; zero becomes all one bits and the
minimum signed value becomes the maximum signed value.

**Flags Affected**

`PF`, `ZF`, `SF`, and `OF` are set by `SUB_FLAGS(DEST, 1, 0)`. `CF` is
unchanged.

**Exceptions**

`#UD` for an illegal ModR/M extension or other reserved encoding. `#PF`
if a memory operand cannot be read or written.

## DIV — Unsigned Divide

| Opcode | Instruction | Description |
|:---|:---|:---|
| `C6` | `DIV r32, r/m32` | Unsigned quotient of r32 by r/m32, overwriting r32 |

RX and ModR/M are mandatory. ModR/M `reg` names the dividend and quotient
register; `r/m` names the divisor.

**Operation**

```text
dividend ← ZeroExtend32(DEST);    (* unsigned 32-bit value *)
divisor ← ZeroExtend32(SRC);
IF divisor = 0 THEN raise #DE; FI;
quotient ← dividend DIV divisor;  (* floor *)
DEST ← quotient;
CF ← 0;  PF ← 0;  ZF ← 0;  SF ← 0;  OF ← 0;
```

**Description**

`DIV` computes the unsigned 32-bit quotient of the old destination value
by the source and writes the quotient back to the destination register.
The dividend is one dword, not a 64-bit register pair; the quotient always
fits in 32 bits. There is no implicit high-half register. `REM` computes
the corresponding remainder independently, and there is no `CDQ`.

A zero divisor raises `#DE`. On success all condition flags are cleared;
on `#DE` flags are unchanged. A `PRED cc` prefix false skips the division
and suppresses `#DE`.

**Flags Affected**

On successful completion, `CF`, `PF`, `ZF`, `SF`, and `OF` are cleared.
On `#DE`, flags are unchanged.

**Exceptions**

`#DE` for a zero divisor. `#UD` for an illegal encoding. `#PF` if the
divisor is a memory operand that cannot be read.

## IDIV — Signed Divide

| Opcode | Instruction | Description |
|:---|:---|:---|
| `C8` | `IDIV r32, r/m32` | Signed quotient of r32 by r/m32, overwriting r32 |

RX and ModR/M are mandatory. ModR/M `reg` names the dividend and quotient
register; `r/m` names the divisor.

**Operation**

```text
dividend ← Signed32(DEST);
divisor ← Signed32(SRC);
IF divisor = 0 THEN raise #DE; FI;
q ← truncate_toward_zero(Widen32to64(dividend) / Widen32to64(divisor));
IF q < −2147483648 OR q > 2147483647 THEN raise #DE; FI;
DEST ← Low32(q);
CF ← 0;  PF ← 0;  ZF ← 0;  SF ← 0;  OF ← 0;
```

**Description**

`IDIV` divides the signed destination dword by the signed source dword.
Division truncates toward zero. Because the quotient must fit in a signed
dword, `IDIV` raises `#DE` when the source is zero or when the only
overflowing case `−2,147,483,648 / −1` occurs. The remainder is not
returned; use `IREM` for it. On success all condition flags are cleared;
on `#DE` flags are unchanged.

**Flags Affected**

On successful completion, `CF`, `PF`, `ZF`, `SF`, and `OF` are cleared.
On `#DE`, flags are unchanged.

**Exceptions**

`#DE` for a zero divisor or a quotient outside the signed dword range.
`#UD` for an illegal encoding. `#PF` if the divisor is a memory operand
that cannot be read.

## IMUL — Signed Multiply, Low Dword

| Opcode | Instruction | Description |
|:---|:---|:---|
| `C1` | `IMUL r32, r/m32` | Signed low-dword product of destination and source |
| `C2` | `IMUL r32, r/m32, imm8` | Signed low-dword product of source and sign-extended imm8 |
| `C3` | `IMUL r32, r/m32, imm32` | Signed low-dword product of source and imm32 |

RX and ModR/M are mandatory. For `C1`, `reg` is the destination and one
multiplicand; `r/m` is the other source. For `C2` and `C3`, `r/m` is the
first source, the immediate is the second, and `reg` is the destination.

**Operation**

```text
(* C1: two-operand form *)
a ← Signed32(DEST);
b ← Signed32(SRC);
product ← Widen32to64(a) × Widen32to64(b);
DEST ← Low32(product);
CF ← OF ← (product ≠ Widen32to64(Signed32(DEST)));
PF ← EvenParity(LowByte(DEST));  ZF ← (DEST = 0);  SF ← DEST[31];

(* C2: immediate byte is sign-extended first *)
a ← Signed32(SRC);
b ← Signed32(SignExtend8(imm8));
product ← Widen32to64(a) × Widen32to64(b);
DEST ← Low32(product);
CF ← OF ← (product ≠ Widen32to64(Signed32(DEST)));
PF ← EvenParity(LowByte(DEST));  ZF ← (DEST = 0);  SF ← DEST[31];

(* C3: immediate dword *)
a ← Signed32(SRC);
b ← Signed32(imm32);
product ← Widen32to64(a) × Widen32to64(b);
DEST ← Low32(product);
CF ← OF ← (product ≠ Widen32to64(Signed32(DEST)));
PF ← EvenParity(LowByte(DEST));  ZF ← (DEST = 0);  SF ← DEST[31];
```

**Description**

Low-half signed multiplication has explicit operands. The full signed
64-bit product is formed internally, the low 32 bits are written to the
destination, and `CF` and `OF` report whether the full signed product is
not the signed extension of the low dword. The high 32 bits are available
through `IMULH`. There is no implicit accumulator or high-half register.
The two-operand form multiplies the old destination by the source; the
three-operand immediate forms use the source and immediate as the two
multiplicands.

**Flags Affected**

`CF` and `OF` report signed 64-bit overflow past the signed dword result.
`PF`, `ZF`, and `SF` are set from the low dword result. All other flags
are unchanged.

**Exceptions**

`#UD` for an illegal encoding. `#PF` if a memory source operand cannot be
read.

## IMULH — Signed Multiply, High Dword

| Opcode | Instruction | Description |
|:---|:---|:---|
| `C5` | `IMULH r32, r/m32` | Signed high-dword product of destination and source |

RX and ModR/M are mandatory. `reg` names both the first multiplicand and
the destination; `r/m` names the second source.

**Operation**

```text
a ← Signed32(DEST);
b ← Signed32(SRC);
product ← Widen32to64(a) × Widen32to64(b);
DEST ← High32(product);
CF ← 0;  OF ← 0;
PF ← EvenParity(LowByte(DEST));  ZF ← (DEST = 0);  SF ← DEST[31];
```

**Description**

`IMULH` forms the signed 64-bit product of two dword operands and writes
its high 32 bits into the destination, overwriting the first multiplicand.
The low half is not returned; save both original operands in other registers
before `IMULH` if the low half is also needed, then use `IMUL` on those
saved operands. There is no implicit accumulator or high-half register.

**Flags Affected**

`CF` and `OF` are cleared. `PF`, `ZF`, and `SF` are set from the high dword
result. All other flags are unchanged.

**Exceptions**

`#UD` for an illegal encoding. `#PF` if a memory source operand cannot be
read.

## INC — Increment

| Opcode | Instruction | Description |
|:---|:---|:---|
| `28 /2` | `INC r/m8` | Increment r/m8 by one |
| `29 /2` | `INC r/m32` | Increment r/m32 by one |

RX and ModR/M are mandatory.

**Operation**

```text
(result, CF_ignored, PF, ZF, SF, OF) ← ADD_FLAGS(DEST, 1, 0);
DEST ← result;                    (* CF is not changed *)
```

**Description**

`INC` adds one to its destination modulo the operand width. It updates
the status flags as an addition of one would, except that `CF` keeps its
old value. Zero becomes one and the maximum unsigned value wraps to zero.

**Flags Affected**

`PF`, `ZF`, `SF`, and `OF` are set by `ADD_FLAGS(DEST, 1, 0)`. `CF` is
unchanged.

**Exceptions**

`#UD` for an illegal ModR/M extension or other reserved encoding. `#PF`
if a memory operand cannot be read or written.

## IREM — Signed Remainder

| Opcode | Instruction | Description |
|:---|:---|:---|
| `C9` | `IREM r32, r/m32` | Signed remainder of r32 by r/m32, overwriting r32 |

RX and ModR/M are mandatory. `reg` names the dividend and result;
`r/m` names the divisor.

**Operation**

```text
dividend ← Signed32(DEST);
divisor ← Signed32(SRC);
IF divisor = 0 THEN raise #DE; FI;
q ← truncate_toward_zero(Widen32to64(dividend) / Widen32to64(divisor));
remainder ← Widen32to64(dividend) − q × Widen32to64(divisor);
DEST ← Low32(remainder);
CF ← 0;  PF ← 0;  ZF ← 0;  SF ← 0;  OF ← 0;
```

**Description**

`IREM` computes the signed remainder corresponding to truncating division
toward zero. The remainder has the sign of the dividend, or is zero when
the dividend is exactly divisible. It is an independent instruction, not
a second result of `IDIV`.

`IREM` raises `#DE` only for a zero divisor. In the `−2,147,483,648 / −1`
case the remainder is zero and `IREM` completes without raising `#DE`,
even though `IDIV` raises `#DE` because its quotient does not fit. On
success all condition flags are cleared; on `#DE` they are unchanged.

**Flags Affected**

On successful completion, `CF`, `PF`, `ZF`, `SF`, and `OF` are cleared.
On `#DE`, flags are unchanged.

**Exceptions**

`#DE` for a zero divisor. `#UD` for an illegal encoding. `#PF` if the
divisor is a memory operand that cannot be read.

## JMP — Jump

| Opcode | Instruction | Description |
|:---|:---|:---|
| `90` | `JMP rel32` | Jump relative to next EIP |
| `91 /0` | `JMP r/m32` | Jump to dword register or memory target |

The `91` form uses RX and ModR/M. A `PRED cc` prefix before either form is
the conditional branch facility of this architecture.

**Operation**

```text
nextEIP ← EIP + length(instruction);        (* includes any prefix *)
IF relative form THEN
    EIP ← nextEIP + SignExtend32(rel32);    (* modulo 2^32 *)
ELSE
    EIP ← SRC;                              (* 32-bit target *)
FI;
```

**Description**

`JMP` unconditionally transfers control to a near target when it executes.
With a true predicate prefix it is a conditional jump; with a false prefix
it is a NOP and the memory target of an indirect form is not read. The
relative form adds a sign-extended `rel32` to the address following the
complete instruction, including the one-byte prefix when present.

The indirect form uses a dword register or memory operand as the new `EIP`.
For `JMP r/m32`, ModR/M `reg` is reserved as `/0`. A memory target is read
completely before `EIP` is changed. `JMP` does not push a return address
and cannot change privilege level or select another address space.

**Flags Affected**

None.

**Exceptions**

`#UD` for an illegal ModR/M extension or other reserved encoding. `#PF`
if an indirect target memory operand cannot be read, or if fetching the
target instruction faults. A fault before the transfer leaves `EIP`
unchanged. A false predicate skips the indirect read and branch.
