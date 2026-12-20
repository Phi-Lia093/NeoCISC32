## CALL — Call Procedure

| Opcode | Instruction | Description |
|:---|:---|:---|
| `0A` | `CALL target` | Push next EIP and branch to a target |

`target` may be a `REL32` special operand, an absolute `imm32`, a `reg32`,
or a `mem32`. Byte targets raise `#UD`. The compact old opcode-relative
target encoding and the old separate direct/indirect opcodes are removed.

**Operation**

```text
nextEIP ← EIP + length(instruction);        (* includes any prefix *)
IF operand is REL32 THEN
    target ← nextEIP + SignExtend32(rel32); (* modulo 2^32 *)
ELSE
    target ← SRC;                           (* absolute imm32, reg32, or mem32 *)
FI;
r2 ← r2 − 4;                                (* r2 is rSP *)
[r2] ← nextEIP;
EIP ← target;
```

**Description**

Pushes the address of the following instruction and transfers control to
the target. A `REL32` target is relative to the end of the complete
instruction, including any predicate prefix. An `imm32` target is an
absolute address; `reg32` and `mem32` are indirect dword targets. A memory
target is read before the old `r2` is decremented. Only a near call exists;
no privilege or segment change occurs.

The target is a dword address. A `reg8`, `mem8`, or `imm8` target is invalid
and raises `#UD`. A false predicate suppresses the target read, the push,
and the EIP change.

**Flags Affected**

None.

**Exceptions**

`#UD` for a byte target, invalid target class, or reserved encoding. `#PF`
if an indirect target memory read cannot be completed, the return-address
store faults, or target instruction fetch faults. A fault before transfer
leaves EIP and `r2` unchanged.

## CLF — Clear Flags by Mask

| Opcode | Instruction | Description |
|:---|:---|:---|
| `0B` | `CLF mask` | Clear defined EFLAGS bits selected by a dword mask |

`mask` is a dword register, memory dword, `imm32`, or sign-extended `imm8`.
The destination is implicit EFLAGS. There is no old RX/ModR/M mask form.

**Operation**

```text
mask ← SRC AND 000008C5H;
EFLAGS ← EFLAGS AND (NOT mask);
```

**Description**

Clears the defined flags selected by the dword mask. Bit 0 selects `CF`,
bit 2 `PF`, bit 6 `ZF`, bit 7 `SF`, and bit 11 `OF`. Reserved mask and
EFLAGS bits are ignored. A zero mask changes nothing. No arithmetic result
or other flag is calculated.

**Flags Affected**

Only bits of EFLAGS selected by `mask AND 000008C5H` are cleared; all other
flags are unchanged.

**Exceptions**

`#UD` for an invalid operand class, width, or reserved encoding. `#PF` if a
memory mask cannot be read.

## CMP — Compare

| Opcode | Instruction | Description |
|:---|:---|:---|
| `0C` | `CMP src1,src2` | Compare src1 with src2 and set flags |

`CMP` is byte-or-dword and has no result destination. The first non-immediate
source selects the width; if both sources are immediate, both `imm8` select
byte and both `imm32` select dword. `imm8` is sign-extended in a dword
comparison.

**Operation**

```text
(result, CF, PF, ZF, SF, OF) ← SUB_FLAGS(SRC1, SRC2, 0);
(* result is discarded; both sources are unchanged *)
```

**Description**

Computes `src1 − src2`, discards the arithmetic result, and sets flags.
Both sources may be registers, memory, or immediates, subject to the
two-memory operand limit. It is the normal producer for a following
predicate prefix. The old two-operand destination-first forms are removed.

**Flags Affected**

`CF`, `PF`, `ZF`, `SF`, and `OF` are written by `SUB_FLAGS` with borrow-in
zero. All other flags are unchanged.

**Exceptions**

`#UD` for an invalid width combination, invalid encoding, or more than two
memory operands. `#PF` if a required memory access fails.

## CMPXCHG — Compare and Exchange

| Opcode | Instruction | Description |
|:---|:---|:---|
| `0D` | `CMPXCHG rExpected,newSrc,dst` | Compare, then conditionally replace the dword destination |

`CMPXCHG` is dword-only and uses the uniform tag format. `rExpected` MUST be
a `reg32` operand and is read-write. `newSrc` may be any readable dword
source, including memory or immediate. `dst` is `reg32` or `mem32`. Byte
operands raise `#UD`. A memory destination is always locked; a register
destination is ordinary.

**Operation**

```text
expected ← rExpected;
replacement ← newSrc;            (* memory newSrc is read before the locked destination event *)
old ← DST;                       (* locked destination read before result writes *)
(result, CF, PF, ZF, SF, OF) ← SUB_FLAGS(expected, old, 0);
IF expected = old THEN
    DST ← replacement;
ELSE
    rExpected ← old;             (* DST is unchanged *)
FI;
```

**Description**

Compares the old destination with `rExpected`. If equal, `dst` receives
`newSrc` and `ZF=1`; if unequal, `dst` is unchanged and `rExpected` receives
the old destination value, with `ZF=0`. The other flags come from the same
subtraction as a dword `CMP` of `rExpected` and the old destination.

All source operands are read before writes, and aliasing among `rExpected`,
`newSrc`, and a register destination follows the operation above. There is
no implicit accumulator. A memory destination is one atomic locked
read-modify-write, naturally aligned, and requires write permission
regardless of whether the comparison succeeds. If `newSrc` is memory, it is
read before the locked destination event and is the second memory slot when
the destination is also memory; the two must not exceed the limit. Alignment
of the destination is checked before paging, so misalignment raises `#GP`
even if the page would also fault. The instruction is not a transaction over
a memory `newSrc`; that source is read before the destination's atomic event.

**Flags Affected**

`CF`, `PF`, `ZF`, `SF`, and `OF` are written from
`SUB_FLAGS(oldExpected, oldDst, 0)`. `ZF=1` exactly on a successful exchange.

**Exceptions**

`#UD` for a byte data operand, non-`reg32` expected operand, invalid role, or
reserved encoding. `#GP` for a misaligned locked memory destination,
checked before paging. `#PF` for an unavailable required memory read or the
destination access, including a destination that is not writable on either
comparison outcome. `#DE` cannot be raised. A false predicate suppresses
all data faults and the locked access.

## DEC — Decrement

| Opcode | Instruction | Description |
|:---|:---|:---|
| `0E` | `DEC src,dst` | Decrement a byte or dword source into dst |

`DEC` is byte-or-dword and non-destructive. `src` is readable at the
selected width; `dst` is a writable register or memory at that width. The
old single-operand in-place form is removed.

**Operation**

```text
(result, CF_ignored, PF, ZF, SF, OF) ← SUB_FLAGS(SRC, 1, 0);
DST ← result;                    (* CF is not changed *)
```

**Description**

Subtracts one from the source and writes the result to the destination. It
updates the status flags as a subtraction of one, except that `CF` keeps its
old value. The result wraps modulo the operand width. `DEC r5,r5` is the
explicit in-place form.

**Flags Affected**

`PF`, `ZF`, `SF`, and `OF` are set by `SUB_FLAGS(SRC, 1, 0)`. `CF` is
unchanged.

**Exceptions**

`#UD` for an invalid width/role, reserved encoding, or more than two memory
operands. `#PF` if a required memory access fails.

## DIV — Unsigned Divide

| Opcode | Instruction | Description |
|:---|:---|:---|
| `0F` | `DIV dividend,divisor,dst` | Unsigned quotient of dividend by divisor into dst |

`DIV` is dword-only. `dividend` and `divisor` are readable dword sources;
`dst` is a writable dword register or memory. Byte data operands raise `#UD`.
The old two-operand form is removed.

**Operation**

```text
dividend ← ZeroExtend32(SRC1);
divisor ← ZeroExtend32(SRC2);
IF divisor = 0 THEN raise #DE; FI;
quotient ← dividend DIV divisor;
DST ← quotient;
CF ← 0;  PF ← 0;  ZF ← 0;  SF ← 0;  OF ← 0;
```

**Description**

Computes the unsigned dword quotient of the first source by the second and
writes it to the destination. The dividend is one dword, not a register
pair; there is no implicit high half and no `CDQ`. `REM` computes the
remainder independently. On success all five condition flags are cleared;
on `#DE` flags are unchanged.

**Flags Affected**

On success, `CF`, `PF`, `ZF`, `SF`, and `OF` are cleared. On `#DE`, flags
are unchanged.

**Exceptions**

`#DE` for a zero divisor. `#UD` for a byte data operand, invalid width/role, or
reserved encoding. `#PF` if a required memory access fails.

## IDIV — Signed Divide

| Opcode | Instruction | Description |
|:---|:---|:---|
| `10` | `IDIV dividend,divisor,dst` | Signed quotient of dividend by divisor into dst |

`IDIV` is dword-only. `dividend` and `divisor` are readable dword sources;
`dst` is a writable dword register or memory. Byte data operands raise `#UD`.

**Operation**

```text
dividend ← Signed32(SRC1);
divisor ← Signed32(SRC2);
IF divisor = 0 THEN raise #DE; FI;
q ← truncate_toward_zero(Widen32to64(dividend) / Widen32to64(divisor));
IF q < −2147483648 OR q > 2147483647 THEN raise #DE; FI;
DST ← Low32(q);
CF ← 0;  PF ← 0;  ZF ← 0;  SF ← 0;  OF ← 0;
```

**Description**

Divides the signed first source dword by the signed second source dword,
truncating toward zero, and writes the quotient to `dst`. It raises `#DE`
when the divisor is zero or the quotient is outside the signed dword range
(the `−2,147,483,648 / −1` case). The remainder is returned by `IREM`.
On success all condition flags are cleared; on `#DE` flags are unchanged.

**Flags Affected**

On success, `CF`, `PF`, `ZF`, `SF`, and `OF` are cleared. On `#DE`, flags
are unchanged.

**Exceptions**

`#DE` for a zero divisor or quotient overflow. `#UD` for a byte data operand,
invalid width/role, or reserved encoding. `#PF` if a required memory access
fails.

## IMUL — Signed Multiply, Low Dword

| Opcode | Instruction | Description |
|:---|:---|:---|
| `11` | `IMUL src1,src2,dst` | Signed low-dword product of two dword sources |

`IMUL` is dword-only and non-destructive. Both sources are readable dword
values and `dst` is `reg32` or `mem32`. `imm8` is a sign-extended short
dword immediate; `imm32` is also allowed. The old two-operand form and the
old separate immediate-suffix forms are removed.

**Operation**

```text
a ← Signed32(SRC1);
b ← Signed32(SRC2);
product ← Widen32to64(a) × Widen32to64(b);
DST ← Low32(product);
CF ← OF ← (product ≠ Widen32to64(Signed32(DST)));
PF ← EvenParity(LowByte(DST));  ZF ← (DST = 0);  SF ← DST[31];
```

**Description**

Forms the signed 64-bit product of the two explicit source values and writes
the low 32 bits to the destination. `CF` and `OF` report whether the full
signed product is not the sign extension of the low dword result.
`IMULH` returns the high dword. There is no implicit accumulator or high-half
register. `IMUL r5,r6,r5` is the explicit in-place form.

**Flags Affected**

`CF` and `OF` report signed overflow past the signed dword result. `PF`,
`ZF`, and `SF` are set from the low dword result. All other flags are
unchanged.

**Exceptions**

`#UD` for a byte data operand, invalid width/role, or reserved encoding. `#PF`
if a required memory access fails.

## IMULH — Signed Multiply, High Dword

| Opcode | Instruction | Description |
|:---|:---|:---|
| `12` | `IMULH src1,src2,dst` | Signed high-dword product of two dword sources |

`IMULH` is dword-only and non-destructive. Both sources are readable dword
values and `dst` is `reg32` or `mem32`. Byte data operands raise `#UD`.

**Operation**

```text
a ← Signed32(SRC1);
b ← Signed32(SRC2);
product ← Widen32to64(a) × Widen32to64(b);
DST ← High32(product);
CF ← 0;  OF ← 0;
PF ← EvenParity(LowByte(DST));  ZF ← (DST = 0);  SF ← DST[31];
```

**Description**

Forms the signed 64-bit product and writes its high 32 bits to `dst`.
The low half is not returned; save both original operands elsewhere before
`IMULH` if the low product is also needed, then use `IMUL` on those saved
operands. There is no implicit accumulator or high-half register.

**Flags Affected**

`CF` and `OF` are cleared. `PF`, `ZF`, and `SF` are set from the high dword
result. All other flags are unchanged.

**Exceptions**

`#UD` for a byte data operand, invalid width/role, or reserved encoding. `#PF`
if a required memory access fails.

## INC — Increment

| Opcode | Instruction | Description |
|:---|:---|:---|
| `13` | `INC src,dst` | Increment a byte or dword source into dst |

`INC` is byte-or-dword and non-destructive. The source is readable at the
selected width; the destination is a writable register or memory at that
width. The old single-operand in-place form is removed.

**Operation**

```text
(result, CF_ignored, PF, ZF, SF, OF) ← ADD_FLAGS(SRC, 1, 0);
DST ← result;                    (* CF is not changed *)
```

**Description**

Adds one to the source and writes the result to the destination. It updates
flags as an addition of one, except that `CF` is preserved. The result wraps
modulo the operand width. `INC r5,r5` is explicit in-place form.

**Flags Affected**

`PF`, `ZF`, `SF`, and `OF` are set by `ADD_FLAGS(SRC, 1, 0)`. `CF` is
unchanged.

**Exceptions**

`#UD` for an invalid width/role, reserved encoding, or too many memory
operands. `#PF` if a required memory access fails.

## IREM — Signed Remainder

| Opcode | Instruction | Description |
|:---|:---|:---|
| `14` | `IREM dividend,divisor,dst` | Signed remainder of dividend by divisor into dst |

`IREM` is dword-only. `dividend` and `divisor` are readable dword sources;
`dst` is a writable dword register or memory. Byte data operands raise `#UD`.

**Operation**

```text
dividend ← Signed32(SRC1);
divisor ← Signed32(SRC2);
IF divisor = 0 THEN raise #DE; FI;
q ← truncate_toward_zero(Widen32to64(dividend) / Widen32to64(divisor));
remainder ← Widen32to64(dividend) − q × Widen32to64(divisor);
DST ← Low32(remainder);
CF ← 0;  PF ← 0;  ZF ← 0;  SF ← 0;  OF ← 0;
```

**Description**

Computes the signed remainder corresponding to division truncating toward
zero. The remainder has the sign of the dividend, or is zero when the
dividend is exactly divisible. It raises `#DE` only for a zero divisor;
`INT_MIN IREM −1` returns remainder zero. It is independent of `IDIV`.

**Flags Affected**

On success, `CF`, `PF`, `ZF`, `SF`, and `OF` are cleared. On `#DE`, flags
are unchanged.

**Exceptions**

`#DE` for a zero divisor. `#UD` for a byte data operand, invalid width/role, or
reserved encoding. `#PF` if a required memory access fails.

## JMP — Jump

| Opcode | Instruction | Description |
|:---|:---|:---|
| `15` | `JMP target` | Transfer control to a relative, absolute, register, or memory target |

`target` may be `REL32`, absolute `imm32`, `reg32`, or `mem32`. Byte targets
raise `#UD`. The old separate relative and register/memory opcodes are
removed; a `PRED cc` prefix makes the jump conditional.

**Operation**

```text
nextEIP ← EIP + length(instruction);        (* includes any prefix *)
IF operand is REL32 THEN
    EIP ← nextEIP + SignExtend32(rel32);    (* modulo 2^32 *)
ELSE
    EIP ← SRC;                              (* absolute imm32, reg32, or mem32 *)
FI;
```

**Description**

Unconditionally transfers control to a near target when executed. A `REL32`
target is relative to the end of the complete instruction, including a
prefix. `imm32` is an absolute target; `reg32` and `mem32` are indirect
targets. A memory target is read before EIP changes. `JMP` does not push a
return address. A false predicate skips an indirect target read and branch.

**Flags Affected**

None.

**Exceptions**

`#UD` for a byte target, invalid target class, or reserved encoding. `#PF`
if an indirect target memory read faults or target instruction fetch faults.
A fault before transfer leaves EIP unchanged.
