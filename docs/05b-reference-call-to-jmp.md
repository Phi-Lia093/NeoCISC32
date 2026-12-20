## CALL — Call Procedure

| Opcode | Instruction | Description |
|:---|:---|:---|
| `92` | `CALL rel32` | Push next EIP and branch relative |
| `93 /0` | `CALL r/m32` | Push next EIP and branch indirectly |

**Operation**

```text
nextEIP ← EIP + length(instruction);
IF relative form THEN
    target ← nextEIP + SignExtend32(rel32);       (* modulo 2^32 *)
ELSE
    target ← SRC;                                 (* read before the push *)
FI;
ESP ← ESP − 4;
[ESP] ← nextEIP;
EIP ← target;
```

**Description**

`CALL` pushes the address of the instruction following the call onto the
stack and then transfers control to the target. The relative form adds a
sign-extended 32-bit displacement to `nextEIP`. The indirect form reads
the 32-bit target from a register or from memory. For a memory operand,
the effective address is computed using the `ESP` value before the call
pushes anything; this includes an address based on `ESP` itself.

Only a near call is defined. The pushed value is a 32-bit `EIP`, not a
code pointer containing a privilege level or segment selector. A call
does not change privilege level or stack pointer selection by itself.
The instruction does not allocate or remove argument dwords; the called
procedure and the caller's convention do that using `RET` and `RET
imm32`.

**Flags Affected**

None.

**Exceptions**

`#UD` for an illegal ModR/M extension or other reserved encoding. `#PF`
if an indirect target memory operand cannot be read, if the return-address
store to the stack faults, or if fetching the target instruction faults.
A fault before the transfer completes leaves `EIP` and `ESP` unchanged.

## CDQ — Convert Doubleword to Quadword

| Opcode | Instruction | Description |
|:---|:---|:---|
| `55` | `CDQ` | Sign-extend EAX into EDX:EAX |

**Operation**

```text
IF EAX[31] = 1 THEN EDX ← FFFFFFFFH; ELSE EDX ← 00000000H; FI;
```

**Description**

`CDQ` copies the sign bit of `EAX` into all 32 bits of `EDX`. Together,
`EDX:EAX` then holds the 64-bit two's-complement value whose low 32 bits
are `EAX`. The instruction is normally placed before a signed dword
`IDIV` to form the required 64-bit dividend. It has no operands and no
ModR/M byte.

**Flags Affected**

None.

**Exceptions**

None.

## CLC — Clear Carry Flag

| Opcode | Instruction | Description |
|:---|:---|:---|
| `AC` | `CLC` | Clear carry flag |

**Operation**

```text
CF ← 0;
```

**Description**

`CLC` clears the carry flag. It is one byte long and has no operands.
Other flags are unchanged.

**Flags Affected**

`CF` only.

**Exceptions**

None.

## CLD — Clear Direction Flag

| Opcode | Instruction | Description |
|:---|:---|:---|
| `AF` | `CLD` | Clear direction flag |

**Operation**

```text
DF ← 0;
```

**Description**

`CLD` clears the direction flag. Subsequent string operations advance
`ESI` and `EDI` by adding the element width. No other flag is changed.
The direction flag persists until changed by `STD` or `POPFD`.

**Flags Affected**

`DF` only.

**Exceptions**

None.

## CMC — Complement Carry Flag

| Opcode | Instruction | Description |
|:---|:---|:---|
| `AE` | `CMC` | Complement carry flag |

**Operation**

```text
CF ← NOT CF;
```

**Description**

`CMC` reverses the carry flag. It is useful in multi-precision arithmetic
sequences that need to invert a carried condition. Other flags are
unchanged.

**Flags Affected**

`CF` only.

**Exceptions**

None.

## CMOVcc — Conditional Move

| Opcode | Instruction | Description |
|:---|:---|:---|
| `80+cc` | `CMOVcc r32, r/m32` | Move source to destination if condition is true |

**Operation**

```text
IF Condition(cc) THEN
    DEST ← SRC;
ELSE
    (* DEST is unchanged; SRC is not accessed *)
FI;
```

**Description**

`CMOVcc` conditionally copies a dword source into a dword register
destination. The low four bits of the opcode select a condition from
[Condition Codes](03-instruction-encoding.md#condition-codes). ModR/M `reg` is the destination and
`r/m` is the source. The condition is evaluated before the source is
accessed. If it is false, the destination retains its value and a memory
source is not read; consequently, that memory source cannot raise `#PF`
in the false case.

A CMOVcc provides a branchless data selection only when the source
expression is safe to access for the true case. It does not suppress
faults from a memory source when the condition is true.

**Flags Affected**

None.

**Exceptions**

`#UD` for an illegal encoding. `#PF` if the source is a memory operand,
the condition is true, and the read cannot be completed. All sixteen
condition codes from `80H` through `8FH` are defined forms.

## CMP — Compare

| Opcode | Instruction | Description |
|:---|:---|:---|
| `1C` | `CMP r/m8, r8` | Compare r/m8 with byte register |
| `1D` | `CMP r/m32, r32` | Compare r/m32 with dword register |
| `1E` | `CMP r8, r/m8` | Compare byte register with r/m8 |
| `1F` | `CMP r32, r/m32` | Compare dword register with r/m32 |
| `22 /7` | `CMP r/m32, imm8` | Compare r/m32 with sign-extended imm8 |
| `21 /7` | `CMP r/m32, imm32` | Compare r/m32 with immediate dword |
| `20 /7` | `CMP r/m8, imm8` | Compare r/m8 with immediate byte |

**Operation**

```text
a ← DEST;
b ← SRC;                         (* imm8 is sign-extended when DEST is dword *)
(result, CF, PF, AF, ZF, SF, OF) ← SUB_FLAGS(a, b, 0);
(* result is discarded; neither operand is changed *)
```

**Description**

`CMP` subtracts the source from the destination and sets flags according
to that subtraction, but discards the arithmetic result. It is the usual
instruction before an unsigned conditional jump, a signed conditional
jump, `SETcc`, or `CMOVcc`. For unsigned comparisons, destination below
source gives `CF = 1`; for signed comparisons, the condition codes
combine `SF`, `OF`, and `ZF` as listed in the condition table.

**Flags Affected**

`CF`, `PF`, `AF`, `ZF`, `SF`, and `OF` are written by `SUB_FLAGS` with
borrow-in zero. `DF` is unchanged.

**Exceptions**

`#UD` for an illegal encoding. `#PF` if a memory operand cannot be read.
`#DE` cannot be raised.

## CMPS — Compare String

| Opcode | Instruction | Description |
|:---|:---|:---|
| `AA 04` | `CMPSB` | Compare byte [ESI] with byte [EDI], update both indexes |
| `AA 0C` | `CMPSD` | Compare dword [ESI] with dword [EDI], update both indexes |
| `AA 14` | `REP CMPSB` | Repeat byte comparison while equal |
| `AA 1C` | `REP CMPSD` | Repeat dword comparison while equal |
| `AA 24` | `REPE CMPSB` | Repeat byte comparison while equal |
| `AA 2C` | `REPE CMPSD` | Repeat dword comparison while equal |
| `AA 34` | `REPNE CMPSB` | Repeat byte comparison while not equal |
| `AA 3C` | `REPNE CMPSD` | Repeat dword comparison while not equal |

`REPZ` is an alias for `REPE` and `REPNZ` is an alias for `REPNE`. The
`REP` form of `CMPS` has the same architecture as `REPE`. The shared
string-control encoding and repeat rules are defined in
[String Operations](04-instruction-set-overview.md#string-operations).

**Operation**

```text
(* One primitive iteration; W = 1 for B, W = 4 for D *)
left ← memW[ESI];
right ← memW[EDI];
(result, CF, PF, AF, ZF, SF, OF) ← SUB_FLAGS(left, right, 0);
(* result is discarded *)
ESI ← ESI + (DF ? −W : +W);       (* modulo 2^32 *)
EDI ← EDI + (DF ? −W : +W);       (* modulo 2^32 *)
```

Without a repeat mode, the primitive iteration is performed exactly
once. With a repeat mode, the loop, zero-count rule, stopping condition,
and restart state are those of [String Operations](04-instruction-set-overview.md#string-operations):
the loop continues for `REPE` or `REP CMPS` while `ZF = 1` after an
iteration, and for `REPNE` while `ZF = 0`, provided `ECX` remains nonzero.
When repeated, `ECX` is decremented once per completed iteration.

**Description**

`CMPSB` and `CMPSD` compare the element at `[ESI]` with the element at
`[EDI]`. The comparison is the subtraction `[ESI] − [EDI]`: the ESI
operand is the minuend and the EDI operand is the subtrahend. Neither
memory operand is written. Both index registers are then incremented by
the element width when `DF = 0` or decremented when `DF = 1`.

`CMPS` is intended for comparing memory blocks, often with `REPE` to find
the first unequal element or with `REPNE` to find the first equal
element. The terminating comparison sets the flags used by the following
conditional instruction. The repeat count is a dword in `ECX`, not a
16-bit count.

**Flags Affected**

When at least one iteration executes, `CF`, `PF`, `AF`, `ZF`, `SF`, and
`OF` are written by `SUB_FLAGS` from the last comparison. When a repeated
form starts with `ECX = 0`, all flags are unchanged. `DF` is never changed
by `CMPS`.

**Exceptions**

`#UD` for a reserved string-control encoding or an invalid repeat mode.
`#PF` if either memory operand cannot be read. If a repeated iteration
faults, completed earlier iterations remain committed; the faulting
iteration has no partial architectural effect, and `EIP` identifies the
string instruction for restart.

## DEC — Decrement

| Opcode | Instruction | Description |
|:---|:---|:---|
| `28 /3` | `DEC r/m8` | Decrement r/m8 by one |
| `29 /3` | `DEC r/m32` | Decrement r/m32 by one |

**Operation**

```text
(result, CF_ignored, AF, ZF, SF, PF, OF) ← SUB_FLAGS(DEST, 1, 0);
DEST ← result;                    (* CF is not changed *)
```

**Description**

`DEC` subtracts one from its destination. It updates the flags exactly as
subtracting one would, except that `CF` retains its old value. This makes
`DEC` convenient for loop counters that must not destroy an incoming
carry. The decrement wraps modulo the operand width, so zero becomes all
one bits and the minimum signed value becomes the maximum signed value.

**Flags Affected**

`PF`, `AF`, `ZF`, `SF`, and `OF` are set by `SUB_FLAGS(DEST, 1, 0)`.
`CF` and `DF` are unchanged.

**Exceptions**

`#UD` for an illegal ModR/M extension or other reserved encoding. `#PF`
if a memory operand cannot be read or written.

## DIV — Unsigned Divide

| Opcode | Instruction | Description |
|:---|:---|:---|
| `C0 /2` | `DIV r/m32` | Divide unsigned EDX:EAX by r/m32 |

**Operation**

```text
dividend ← (EDX << 32) OR EAX;    (* unsigned 64-bit value *)
divisor ← ZeroExtend32(SRC);      (* unsigned 32-bit value *)
IF divisor = 0 OR (dividend DIV divisor) > FFFFFFFFH THEN
    raise #DE;
FI;
quotient ← dividend DIV divisor;  (* floor *)
remainder ← dividend MOD divisor;
EAX ← quotient;
EDX ← remainder;
CF ← 0;  PF ← 0;  AF ← 0;  ZF ← 0;  SF ← 0;  OF ← 0;
```

**Description**

`DIV` performs an unsigned 64-by-32-bit division. The dividend is the
64-bit unsigned value in `EDX:EAX`, with `EDX` holding the high 32 bits.
The divisor is the 32-bit unsigned source operand. On success, `EAX`
receives the quotient and `EDX` receives the remainder. The remainder is
strictly less than the divisor.

If the divisor is zero or the mathematical quotient exceeds `FFFFFFFFH`,
the instruction raises `#DE` and does not alter `EAX`, `EDX`, or any
flag. Only the dword form exists in this edition. To divide two unsigned
dwords, clear `EDX` before executing `DIV`.

**Flags Affected**

On successful completion, `CF`, `PF`, `AF`, `ZF`, `SF`, and `OF` are all
cleared. On `#DE`, flags are unchanged. `DF` is unchanged either way.

**Exceptions**

`#DE` for a zero divisor or an out-of-range quotient. `#UD` for an
illegal ModR/M extension or other reserved encoding. `#PF` if the divisor
is a memory operand and cannot be read. A fault leaves architectural
state unchanged.

## IDIV — Signed Divide

| Opcode | Instruction | Description |
|:---|:---|:---|
| `C0 /3` | `IDIV r/m32` | Divide signed EDX:EAX by r/m32 |

**Operation**

```text
dividend ← Signed64(EDX:EAX);     (* two's-complement 64-bit value *)
divisor ← Signed32(SRC);
IF divisor = 0 THEN raise #DE; FI;
q ← truncate_toward_zero(dividend / divisor);
IF q < −2147483648 OR q > 2147483647 THEN raise #DE; FI;
EAX ← q;                           (* 32-bit two's-complement *)
remainder ← dividend − q * divisor;
EDX ← SignExtend32(remainder);
CF ← 0;  PF ← 0;  AF ← 0;  ZF ← 0;  SF ← 0;  OF ← 0;
```

**Description**

`IDIV` divides the signed 64-bit value in `EDX:EAX` by the signed 32-bit
source operand. Division truncates toward zero. On success, `EAX` holds
the signed quotient and `EDX` holds the signed remainder, which has the
same sign as the dividend and zero only when the dividend is exactly
divisible. The remainder's magnitude is less than the divisor's
magnitude.

`#DE` is raised for a zero divisor or when the quotient is outside the
signed dword range. In particular, the mathematically representable
intermediate `−2,147,483,648 / −1` overflows the signed dword range and
raises `#DE`. `CDQ` is normally used to sign-extend `EAX` into `EDX`
before `IDIV`. Only the dword form exists in this edition.

**Flags Affected**

On successful completion, `CF`, `PF`, `AF`, `ZF`, `SF`, and `OF` are all
cleared. On `#DE`, flags are unchanged. `DF` is unchanged either way.

**Exceptions**

`#DE` for a zero divisor or a quotient outside the signed dword range.
`#UD` for an illegal ModR/M extension or other reserved encoding. `#PF`
if the divisor is a memory operand and cannot be read. A fault leaves
architectural state unchanged.

## IMUL — Signed Multiply

| Opcode | Instruction | Description |
|:---|:---|:---|
| `C0 /1` | `IMUL r/m32` | Signed multiply EAX by r/m32, result in EDX:EAX |
| `C1` | `IMUL r32, r/m32` | Signed multiply destination by source, low dword result |
| `C2` | `IMUL r32, r/m32, imm8` | Signed multiply source by sign-extended imm8 |
| `C3` | `IMUL r32, r/m32, imm32` | Signed multiply source by immediate dword |

**Operation**

```text
(* One-operand form: full signed 64-bit product *)
a ← Signed32(EAX);            (* signed 32-bit integer *)
b ← Signed32(SRC);
product ← Widen32to64(a) × Widen32to64(b);
EDX:EAX ← Low64(product);
CF ← OF ← (EDX ≠ SignExtensionOf(EAX[31]));
AF ← 0;
SF ← EAX[31];  ZF ← (EAX = 0);  PF ← EvenParity(LowByte(EAX));

(* Two-operand form *)
a ← Signed32(DEST);
b ← Signed32(SRC);
product ← Widen32to64(a) × Widen32to64(b);
DEST ← Low32(product);
CF ← OF ← (product ≠ Widen32to64(Signed32(DEST)));
AF ← 0;
SF ← DEST[31];  ZF ← (DEST = 0);  PF ← EvenParity(LowByte(DEST));

(* Three-operand form with imm8 (C2) *)
a ← Signed32(SRC);
b ← Signed32(SignExtend8(imm8));
product ← Widen32to64(a) × Widen32to64(b);
DEST ← Low32(product);
CF ← OF ← (product ≠ Widen32to64(Signed32(DEST)));
AF ← 0;
SF ← DEST[31];  ZF ← (DEST = 0);  PF ← EvenParity(LowByte(DEST));

(* Three-operand form with imm32 (C3) *)
a ← Signed32(SRC);
b ← Signed32(imm32);
product ← Widen32to64(a) × Widen32to64(b);
DEST ← Low32(product);
CF ← OF ← (product ≠ Widen32to64(Signed32(DEST)));
AF ← 0;
SF ← DEST[31];  ZF ← (DEST = 0);  PF ← EvenParity(LowByte(DEST));
```

**Description**

`IMUL` interprets its operands as signed two's-complement integers.

- The one-operand form multiplies `EAX` by the source and writes the full
  64-bit signed product to `EDX:EAX`. `CF` and `OF` are set together when
  the high half `EDX` is not merely the sign extension of `EAX`.
- The two-operand form multiplies the destination register by the source
  and stores the low 32 bits of the product back in the destination. Its
  destination must be a register; the source may be a register or memory.
- The three-operand forms multiply the source by an immediate and write
  the low 32 bits to the destination register. The 8-bit immediate form
  sign-extends the immediate before multiplying. The immediate does not
  replace the source; the source operand remains unchanged.

For every form, `CF = OF = 1` reports that the full signed product cannot
be represented in the 32-bit destination, and `CF = OF = 0` reports that
it can. `SF`, `ZF`, and `PF` describe the low dword result. Unlike the
80386, the unused flag results are fixed: `AF` is cleared and every flag
result is defined. No byte or word form exists in this edition.

**Flags Affected**

`CF`, `PF`, `AF`, `ZF`, `SF`, and `OF` are written as shown. `DF` is
unchanged.

**Exceptions**

`#UD` for an illegal encoding. `#PF` if a memory source operand cannot be
read. A fault leaves architectural state unchanged.

## INC — Increment

| Opcode | Instruction | Description |
|:---|:---|:---|
| `28 /2` | `INC r/m8` | Increment r/m8 by one |
| `29 /2` | `INC r/m32` | Increment r/m32 by one |

**Operation**

```text
(result, CF_ignored, AF, ZF, SF, PF, OF) ← ADD_FLAGS(DEST, 1, 0);
DEST ← result;                    (* CF is not changed *)
```

**Description**

`INC` adds one to its destination modulo the operand width. It sets the
status flags exactly as an addition of one would, except that `CF`
retains its old value. Zero becomes one and the maximum unsigned value
wraps to zero. It is suitable for counters that must preserve a carry
from an earlier wider operation.

**Flags Affected**

`PF`, `AF`, `ZF`, `SF`, and `OF` are set by `ADD_FLAGS(DEST, 1, 0)`.
`CF` and `DF` are unchanged.

**Exceptions**

`#UD` for an illegal ModR/M extension or other reserved encoding. `#PF`
if a memory operand cannot be read or written.

## Jcc — Conditional Jump

| Opcode | Instruction | Description |
|:---|:---|:---|
| `60+cc` | `Jcc rel32` | Jump if condition `cc` is true |

The opcode byte is `60H + cc`; it is followed directly by a 32-bit
relative displacement. Each of the sixteen condition codes and its
mnemonic aliases is defined in [Condition Codes](03-instruction-encoding.md#condition-codes). For
example, `60H` is `JO rel32` and `65H` is `JNE rel32`.

**Operation**

```text
nextEIP ← EIP + 5;
IF Condition(cc) THEN
    EIP ← nextEIP + SignExtend32(rel32);          (* modulo 2^32 *)
ELSE
    EIP ← nextEIP;
FI;
```

**Description**

`Jcc` tests one of the sixteen architectural conditions and conditionally
loads `EIP` with the relative target. The condition is evaluated before
the branch is taken. If it is false, execution continues sequentially and
no target fetch is performed. The displacement is always 32 bits and is
relative to the next instruction. A conditional jump is a near transfer;
it cannot change privilege level.

`Jcc` only tests flags. It does not combine counters such as `ECX`
(`LOOP` and `JECXZ` do that) and it does not modify any flag.

**Flags Affected**

None.

**Exceptions**

None for a defined condition. `#PF` can occur on fetching the target
instruction after a taken branch. Every opcode from `60H` through `6FH`
is defined.

## JECXZ — Jump if ECX is Zero

| Opcode | Instruction | Description |
|:---|:---|:---|
| `99` | `JECXZ rel32` | Jump if ECX is zero |

**Operation**

```text
nextEIP ← EIP + 5;
IF ECX = 0 THEN
    EIP ← nextEIP + SignExtend32(rel32);
ELSE
    EIP ← nextEIP;
FI;
```

**Description**

`JECXZ` transfers control to a relative target when the full 32-bit
`ECX` register is zero. It does not decrement `ECX` and does not inspect
any flag. It provides a direct test for the zero-trip case of a loop
whose count is held in `ECX`. The historical `JCXZ` name is not defined
because this architecture has no 16-bit `CX` register.

**Flags Affected**

None.

**Exceptions**

None for a defined encoding. `#PF` can occur on fetching the target
instruction after a taken branch.

## JMP — Jump

| Opcode | Instruction | Description |
|:---|:---|:---|
| `90` | `JMP rel32` | Jump relative to next EIP |
| `91 /0` | `JMP r/m32` | Jump to dword register or memory target |

**Operation**

```text
nextEIP ← EIP + length(instruction);
IF relative form THEN
    EIP ← nextEIP + SignExtend32(rel32);          (* modulo 2^32 *)
ELSE
    EIP ← SRC;                                    (* 32-bit target *)
FI;
```

**Description**

`JMP` unconditionally transfers control to a near target. The relative
form is five bytes long and adds a sign-extended `rel32` to the following
instruction's address. The indirect form uses the contents of a dword
register or a dword read from memory as the new value of `EIP`. For
`JMP r/m32`, ModR/M `reg` is reserved as `/0`. A memory target is read
completely before `EIP` is changed.

`JMP` does not push a return address. It cannot load a segment selector,
change privilege level, or select a new address space. A jump target
must be a 32-bit virtual address in the current address space.

**Flags Affected**

None.

**Exceptions**

`#UD` for an illegal ModR/M extension or other reserved encoding. `#PF`
if an indirect target memory operand cannot be read, or if fetching the
target instruction faults. A fault before the transfer leaves `EIP`
unchanged.
