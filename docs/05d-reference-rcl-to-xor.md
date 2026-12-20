## RCL — Rotate Through Carry Left

| Opcode | Instruction | Description |
|:---|:---|:---|
| `30 /2` | `RCL r/m8, imm8` | Rotate CF and byte left by count |
| `31 /2` | `RCL r/m32, imm8` | Rotate CF and dword left by count |
| `32 /2` | `RCL r/m8, CL` | Rotate CF and byte left by CL |
| `33 /2` | `RCL r/m32, CL` | Rotate CF and dword left by CL |

**Operation**

```text
count ← CountSource AND 31;       (* CL or imm8; five low bits only *)
IF count ≠ 0 THEN
    REPEAT count TIMES
        oldCF ← CF;
        CF ← MostSignificantBit(DEST);
        DEST ← (DEST << 1) OR oldCF;  (* truncated to operand width *)
    OD;
    IF count = 1 THEN
        OF ← MostSignificantBit(DEST) XOR CF;
    ELSE
        OF ← 0;
    FI;
FI;
(* AF, SF, ZF, and PF are unchanged *)
```

**Description**

`RCL` treats `CF` as an additional most significant bit of the
destination and rotates the combined `(CF, DEST)` value left. The former
most significant bit of the destination becomes the new `CF`; the former
`CF` enters bit 0. The operand width is eight or 32 bits, so the combined
rotate width is nine or 33 bits.

The count is the byte in `CL` or the immediate byte, reduced to its low
five bits. If that value is zero, the destination and all flags are
unchanged. For a nonzero count, `CF` is the last bit rotated out of the
destination. `OF` is defined for count one as `MSB(result) XOR CF`; for
all other nonzero counts it is cleared. `AF`, `SF`, `ZF`, and `PF` are
never changed by `RCL`.

**Flags Affected**

For a nonzero masked count, `CF` and `OF` are written as shown. For a
zero masked count, all flags are unchanged. `AF`, `SF`, `ZF`, `PF`, and
`DF` are unchanged.

**Exceptions**

`#UD` for an illegal ModR/M extension or other reserved encoding. `#PF`
if a memory operand cannot be read or written.

## RCR — Rotate Through Carry Right

| Opcode | Instruction | Description |
|:---|:---|:---|
| `30 /3` | `RCR r/m8, imm8` | Rotate CF and byte right by count |
| `31 /3` | `RCR r/m32, imm8` | Rotate CF and dword right by count |
| `32 /3` | `RCR r/m8, CL` | Rotate CF and byte right by CL |
| `33 /3` | `RCR r/m32, CL` | Rotate CF and dword right by CL |

**Operation**

```text
count ← CountSource AND 31;
IF count ≠ 0 THEN
    REPEAT count TIMES
        oldCF ← CF;
        CF ← LeastSignificantBit(DEST);
        DEST ← (DEST >>> 1) OR (oldCF << (Width−1));
    OD;
    IF count = 1 THEN
        OF ← MostSignificantBit(DEST) XOR Bit(DEST, Width−2);
    ELSE
        OF ← 0;
    FI;
FI;
(* AF, SF, ZF, and PF are unchanged *)
```

**Description**

`RCR` rotates the combined `(CF, DEST)` value right. The former least
significant bit of the destination becomes the new `CF`; the former `CF`
enters the most significant bit of the destination. The combined rotate
width is nine bits for a byte and 33 bits for a dword.

The count is masked to five bits. A zero masked count leaves the
destination and every flag unchanged. For a nonzero count, `CF` is the
last bit rotated out of the destination. For count one, `OF` is the XOR
of the two most significant bits of the result; for any other nonzero
count it is cleared. `AF`, `SF`, `ZF`, and `PF` are unchanged.

**Flags Affected**

For a nonzero masked count, `CF` and `OF` are written as shown. For a
zero masked count, all flags are unchanged. `AF`, `SF`, `ZF`, `PF`, and
`DF` are unchanged.

**Exceptions**

`#UD` for an illegal ModR/M extension or other reserved encoding. `#PF`
if a memory operand cannot be read or written.

## RET — Return from Procedure

| Opcode | Instruction | Description |
|:---|:---|:---|
| `94` | `RET` | Pop return EIP |
| `95` | `RET imm32` | Pop return EIP and release imm32 argument bytes |

**Operation**

```text
returnEIP ← Read32(ESP);
ESP ← ESP + 4;                    (* modulo 2^32 *)
EIP ← returnEIP;
IF imm32 form THEN
    ESP ← ESP + imm32;            (* unsigned, modulo 2^32 *)
FI;
```

**Description**

`RET` reads a 32-bit return address from the top of stack, advances
`ESP` by four, and loads the value into `EIP`. The immediate form then
adds an unsigned 32-bit immediate to `ESP`, allowing a near-return to
discard argument dwords pushed by the caller. The immediate is data, not
an operand-size selector; its width is 32 bits in both the encoding and
the arithmetic. The total stack-pointer increment, including the
four-byte return-address pop, is `4 + imm32` bytes.

Only a near return is defined. There is no far return, segment reload,
stack switch, or privilege-level change on `RET`. The return target must
be a valid 32-bit virtual address in the current address space. A fault
while reading the return address leaves `EIP` and `ESP` unchanged; a
fault on fetching the target occurs after the return has committed.

**Flags Affected**

None.

**Exceptions**

`#PF` if the return-address read from the stack cannot be completed, or
if fetching the target instruction faults. `#UD` cannot be raised for
either defined form.

## ROL — Rotate Left

| Opcode | Instruction | Description |
|:---|:---|:---|
| `30 /0` | `ROL r/m8, imm8` | Rotate byte left by count |
| `31 /0` | `ROL r/m32, imm8` | Rotate dword left by count |
| `32 /0` | `ROL r/m8, CL` | Rotate byte left by CL |
| `33 /0` | `ROL r/m32, CL` | Rotate dword left by CL |

**Operation**

```text
count ← CountSource AND 31;
IF count ≠ 0 THEN
    REPEAT count TIMES
        temp ← MostSignificantBit(DEST);
        DEST ← (DEST << 1) OR temp;
        CF ← temp;
    OD;
    IF count = 1 THEN
        OF ← MostSignificantBit(DEST) XOR CF;
    ELSE
        OF ← 0;
    FI;
FI;
(* AF, SF, ZF, and PF are unchanged *)
```

**Description**

`ROL` rotates the bits of its destination to the left within the operand
width. The most significant bit leaving the top enters bit 0; `CF`
receives a copy of that bit. The rotate count is `CL` or an immediate
byte, masked to five bits. Repeated single-bit rotations define results
for every masked count, including multiples of the operand width.

A zero masked count changes no destination bit and no flag. For a
nonzero count, `CF` is the last bit rotated out. `OF` is
`MSB(result) XOR CF` for count one and is cleared for any other nonzero
count. `AF`, `SF`, `ZF`, and `PF` are unchanged, so a rotate cannot be
used to set the zero or sign flag.

**Flags Affected**

For a nonzero masked count, `CF` and `OF` are written as shown. For a
zero masked count, all flags are unchanged. `AF`, `SF`, `ZF`, `PF`, and
`DF` are unchanged.

**Exceptions**

`#UD` for an illegal ModR/M extension or other reserved encoding. `#PF`
if a memory operand cannot be read or written.

## ROR — Rotate Right

| Opcode | Instruction | Description |
|:---|:---|:---|
| `30 /1` | `ROR r/m8, imm8` | Rotate byte right by count |
| `31 /1` | `ROR r/m32, imm8` | Rotate dword right by count |
| `32 /1` | `ROR r/m8, CL` | Rotate byte right by CL |
| `33 /1` | `ROR r/m32, CL` | Rotate dword right by CL |

**Operation**

```text
count ← CountSource AND 31;
IF count ≠ 0 THEN
    REPEAT count TIMES
        temp ← LeastSignificantBit(DEST);
        DEST ← (DEST >>> 1) OR (temp << (Width−1));
        CF ← temp;
    OD;
    IF count = 1 THEN
        OF ← MostSignificantBit(DEST) XOR Bit(DEST, Width−2);
    ELSE
        OF ← 0;
    FI;
FI;
(* AF, SF, ZF, and PF are unchanged *)
```

**Description**

`ROR` rotates the destination bits to the right within the operand width.
The least significant bit leaving the bottom enters the most significant
bit; `CF` receives a copy of that bit. The count is masked to five bits
as for `ROL`, and a zero masked count changes no state. For a nonzero
count, `OF` is the XOR of the two most significant bits of the result
when count is one, and is cleared for any other nonzero count. `AF`,
`SF`, `ZF`, and `PF` are unchanged.

**Flags Affected**

For a nonzero masked count, `CF` and `OF` are written as shown. For a
zero masked count, all flags are unchanged. `AF`, `SF`, `ZF`, `PF`, and
`DF` are unchanged.

**Exceptions**

`#UD` for an illegal ModR/M extension or other reserved encoding. `#PF`
if a memory operand cannot be read or written.

## SAR — Shift Arithmetic Right

| Opcode | Instruction | Description |
|:---|:---|:---|
| `30 /7` | `SAR r/m8, imm8` | Arithmetic shift right by count |
| `31 /7` | `SAR r/m32, imm8` | Arithmetic shift right by count |
| `32 /7` | `SAR r/m8, CL` | Arithmetic shift right by CL |
| `33 /7` | `SAR r/m32, CL` | Arithmetic shift right by CL |

**Operation**

```text
count ← CountSource AND 31;
IF count ≠ 0 THEN
    sign ← MostSignificantBit(DEST);             (* original sign *)
    REPEAT count TIMES
        CF ← LeastSignificantBit(DEST);
        DEST ← (DEST >>> 1) OR (sign << (Width−1));
    OD;
    SF ← sign;
    ZF ← (DEST = 0);
    PF ← EvenParity(LowByte(DEST));
    AF ← 0;
    OF ← 0;
FI;
```

**Description**

`SAR` shifts its destination right by the masked count, replicating the
original most significant bit into each vacated upper position. Thus a
negative value remains negative and a nonnegative value remains
nonnegative. Shifting by a count at least as large as the width fills
the destination entirely with its original sign bit. `CF` is the last
bit shifted out: after the value has become all zeros it is zero, and
after a negative value has become all ones it is one.

A zero masked count leaves the destination and all flags unchanged. For
a nonzero count, `SF` is the resulting sign, `ZF` reports whether the
result is zero, `PF` describes its low byte, `AF` is cleared, `OF` is
cleared, and `CF` is the last bit shifted out. All flag results are
defined for every masked count.

**Flags Affected**

For a nonzero masked count, `CF`, `PF`, `AF`, `ZF`, `SF`, and `OF` are
written as shown. For a zero masked count, all flags are unchanged. `DF`
is never changed.

**Exceptions**

`#UD` for an illegal ModR/M extension or other reserved encoding. `#PF`
if a memory operand cannot be read or written.

## SBB — Subtract with Borrow

| Opcode | Instruction | Description |
|:---|:---|:---|
| `0C` | `SBB r/m8, r8` | Subtract byte register and borrow from r/m8 |
| `0D` | `SBB r/m32, r32` | Subtract dword register and borrow from r/m32 |
| `0E` | `SBB r8, r/m8` | Subtract r/m8 and borrow from byte register |
| `0F` | `SBB r32, r/m32` | Subtract r/m32 and borrow from dword register |
| `20 /3` | `SBB r/m8, imm8` | Subtract immediate byte and borrow from r/m8 |
| `21 /3` | `SBB r/m32, imm32` | Subtract immediate dword and borrow from r/m32 |
| `22 /3` | `SBB r/m32, imm8` | Subtract sign-extended imm8 and borrow from r/m32 |

**Operation**

```text
a ← DEST;
b ← SRC;                         (* imm8 is sign-extended when DEST is dword *)
(result, CF, PF, AF, ZF, SF, OF) ← SUB_FLAGS(a, b, CF);
DEST ← result;
```

**Description**

`SBB` subtracts the source and the incoming `CF` from the destination.
It is the borrow-propagating companion of `ADD`/`ADC` for multi-word
unsigned arithmetic: the resulting `CF` is the borrow passed to the next
higher dword. The source is not changed. An 8-bit immediate is sign-
extended when the destination is a dword.

**Flags Affected**

`CF`, `PF`, `AF`, `ZF`, `SF`, and `OF` are written by `SUB_FLAGS` using
the old `CF` as borrow-in. `DF` is unchanged. All flag results are
defined.

**Exceptions**

`#UD` for an illegal encoding. `#PF` if a memory operand cannot be read or
written. A fault leaves architectural state unchanged.

## SCAS — Scan String

| Opcode | Instruction | Description |
|:---|:---|:---|
| `AA 03` | `SCASB` | Compare AL with byte [EDI], update EDI |
| `AA 0B` | `SCASD` | Compare EAX with dword [EDI], update EDI |
| `AA 13` | `REP SCASB` | Repeat byte scan while equal |
| `AA 1B` | `REP SCASD` | Repeat dword scan while equal |
| `AA 23` | `REPE SCASB` | Repeat byte scan while equal |
| `AA 2B` | `REPE SCASD` | Repeat dword scan while equal |
| `AA 33` | `REPNE SCASB` | Repeat byte scan while not equal |
| `AA 3B` | `REPNE SCASD` | Repeat dword scan while not equal |

`REPZ` and `REPNZ` are aliases for `REPE` and `REPNE`. The `REP` spelling
with `SCAS` has the same behavior as `REPE`. The string-control encoding
is defined in [String Operations](04-instruction-set-overview.md#string-operations).

**Operation**

```text
(* One primitive iteration; W = 1 for B, W = 4 for D *)
left ← LowWidth(EAX);             (* AL for B, EAX for D *)
right ← memW[EDI];
(result, CF, PF, AF, ZF, SF, OF) ← SUB_FLAGS(left, right, 0);
(* result is discarded; accumulator and memory are unchanged *)
EDI ← EDI + (DF ? −W : +W);       (* modulo 2^32 *)
```

Without a repeat mode, exactly one primitive iteration runs. With a
repeat mode, the loop, zero-count rule, stopping condition, and restart
state are those of [String Operations](04-instruction-set-overview.md#string-operations): `REPE`/`REP`
continues while `ZF = 1` after the decremented count remains nonzero,
and `REPNE` continues while `ZF = 0`. `ECX` is decremented once per
completed repeated iteration.

**Description**

`SCASB` subtracts the byte at `[EDI]` from `AL` and sets flags from the
result without storing the difference. `SCASD` performs the same
comparison with the dword at `[EDI]` and `EAX`. `EDI` is then advanced
by one or four when `DF = 0` or moved backward by that amount when
`DF = 1`. The accumulator is not changed, and `ESI` is not used.

`SCAS` is the primitive for finding a value in a memory block: with
`REPE` it repeats while elements equal the accumulator and stops at the
first mismatch; with `REPNE` it stops at the first match. The count is
the full dword `ECX`. The terminating comparison's flags are visible to
the following conditional instruction.

**Flags Affected**

When at least one comparison executes, `CF`, `PF`, `AF`, `ZF`, `SF`, and
`OF` are written by `SUB_FLAGS` from the last comparison. When a repeated
form begins with `ECX = 0`, all flags are unchanged. `DF` is never changed.

**Exceptions**

`#UD` for a reserved string-control encoding or invalid repeat mode.
`#PF` if the scanned memory operand cannot be read. For a repeated
instruction, completed iterations remain committed; the faulting
iteration has no partial architectural effect, and `EIP` identifies the
instruction for restart.

## SETcc — Set Byte on Condition

| Opcode | Instruction | Description |
|:---|:---|:---|
| `70+cc /0` | `SETcc r/m8` | Store 01H if condition is true, otherwise 00H |

The low four bits of the opcode select a condition from
[Condition Codes](03-instruction-encoding.md#condition-codes). Every opcode from `70H` through
`7FH` is defined. ModR/M `reg` is reserved as `/0`; `r/m` selects the byte
register or memory byte destination.

**Operation**

```text
IF Condition(cc) THEN DEST ← 01H; ELSE DEST ← 00H; FI;
```

**Description**

`SETcc` materializes the current value of a condition as a byte. It
writes exactly `01H` when the condition is true and `00H` when false.
The destination may be a low-byte register alias or a memory byte; a
memory byte write affects neither the neighboring bytes nor the
surrounding dword. The condition is evaluated from flags before the
destination is written. `SETcc` never changes a flag.

**Flags Affected**

None.

**Exceptions**

`#UD` for an illegal ModR/M `reg` value or other reserved encoding. `#PF`
if the destination is a memory byte that cannot be written. All sixteen
condition codes are defined.

## SHL — Shift Left

| Opcode | Instruction | Description |
|:---|:---|:---|
| `30 /4` | `SHL r/m8, imm8` | Logical shift left by count |
| `31 /4` | `SHL r/m32, imm8` | Logical shift left by count |
| `32 /4` | `SHL r/m8, CL` | Logical shift left by CL |
| `33 /4` | `SHL r/m32, CL` | Logical shift left by CL |

**Operation**

```text
count ← CountSource AND 31;
IF count ≠ 0 THEN
    REPEAT count TIMES
        temp ← MostSignificantBit(DEST);
        DEST ← (DEST << 1) AND WidthMask;
        CF ← temp;
    OD;
    SF ← MostSignificantBit(DEST);
    ZF ← (DEST = 0);
    PF ← EvenParity(LowByte(DEST));
    AF ← 0;
    IF count = 1 THEN
        OF ← MostSignificantBit(DEST) XOR CF;
    ELSE
        OF ← 0;
    FI;
FI;
```

**Description**

`SHL` shifts the destination left, inserting zeros into bit 0 and
discarding the most significant bit. `SAL` is an alias with exactly the
same encoding and behavior. The count is `CL` or an immediate byte masked
to five bits. A zero masked count changes no destination bit and no flag.
For a nonzero count, `CF` is the last bit shifted out, `SF`, `ZF`, and
`PF` describe the result, `AF` is cleared, and `OF` is
`MSB(result) XOR CF` for count one and is cleared for larger counts.

Repeated shifting in the operation is the definition even when the count
is greater than the operand width. A byte shifted left by exactly eight
places produces zero, but `CF` is the original bit 0, the eighth bit
shifted out. For masked counts from 9 through 31, `CF` is zero because
the later outgoing bits are the zeros that entered after the original
bits were exhausted. The flag rules above still apply.

**Flags Affected**

For a nonzero masked count, `CF`, `PF`, `AF`, `ZF`, `SF`, and `OF` are
written as shown. For a zero masked count, all flags are unchanged. `DF`
is never changed.

**Exceptions**

`#UD` for an illegal ModR/M extension or other reserved encoding. `#PF`
if a memory operand cannot be read or written.

## SHR — Shift Right Logical

| Opcode | Instruction | Description |
|:---|:---|:---|
| `30 /5` | `SHR r/m8, imm8` | Logical shift right by count |
| `31 /5` | `SHR r/m32, imm8` | Logical shift right by count |
| `32 /5` | `SHR r/m8, CL` | Logical shift right by CL |
| `33 /5` | `SHR r/m32, CL` | Logical shift right by CL |

**Operation**

```text
count ← CountSource AND 31;
IF count ≠ 0 THEN
    originalMSB ← MostSignificantBit(DEST);
    REPEAT count TIMES
        temp ← LeastSignificantBit(DEST);
        DEST ← DEST >>> 1;                      (* zero-filled *)
        CF ← temp;
    OD;
    SF ← MostSignificantBit(DEST);
    ZF ← (DEST = 0);
    PF ← EvenParity(LowByte(DEST));
    AF ← 0;
    IF count = 1 THEN OF ← originalMSB; ELSE OF ← 0; FI;
FI;
```

**Description**

`SHR` shifts the destination right, inserting zeros into the most
significant bit and discarding the least significant bit. The masked
count zero case leaves the destination and flags unchanged. For a
nonzero count, `CF` is the last bit shifted out, `SF` is always zero
because bit 31/7 was filled with zero, `ZF` and `PF` describe the result,
`AF` is cleared, and `OF` is the original most significant bit for count
one and is cleared for larger counts.

For a count greater than or equal to the operand width, the destination
becomes zero. With the loop definition, `CF` is the final low bit shifted
out within the masked count (so it can become zero before the count is
exhausted); it is not undefined.

**Flags Affected**

For a nonzero masked count, `CF`, `PF`, `AF`, `ZF`, `SF`, and `OF` are
written as shown. For a zero masked count, all flags are unchanged. `DF`
is never changed.

**Exceptions**

`#UD` for an illegal ModR/M extension or other reserved encoding. `#PF`
if a memory operand cannot be read or written.

## STC — Set Carry Flag

| Opcode | Instruction | Description |
|:---|:---|:---|
| `AD` | `STC` | Set carry flag |

**Operation**

```text
CF ← 1;
```

**Description**

`STC` sets the carry flag to one. It is one byte long and has no
operands. All other flags are unchanged. It is commonly used to seed a
multi-precision addition or to indicate a caller-visible failure through
a carry return.

**Flags Affected**

`CF` only.

**Exceptions**

None.

## STD — Set Direction Flag

| Opcode | Instruction | Description |
|:---|:---|:---|
| `B0` | `STD` | Set direction flag |

**Operation**

```text
DF ← 1;
```

**Description**

`STD` sets the direction flag. Subsequent string operations decrement
`ESI` and `EDI` by the element width on each iteration. The flag remains
set until cleared by `CLD` or overwritten by `POPFD`. No other flag is
changed. Software normally pairs `STD` with a backward copy and restores
`DF` with `CLD` before returning to code that assumes the forward
direction.

**Flags Affected**

`DF` only.

**Exceptions**

None.

## STOS — Store String

| Opcode | Instruction | Description |
|:---|:---|:---|
| `AA 01` | `STOSB` | Store AL to byte [EDI], update EDI |
| `AA 09` | `STOSD` | Store EAX to dword [EDI], update EDI |
| `AA 11` | `REP STOSB` | Repeat byte store from AL to [EDI] |
| `AA 19` | `REP STOSD` | Repeat dword store from EAX to [EDI] |

The string-control encoding and permitted repeat modes are defined in
[String Operations](04-instruction-set-overview.md#string-operations). `REPE` and `REPNE` are invalid
with `STOS`.

**Operation**

```text
(* One primitive iteration; W = 1 for B, W = 4 for D *)
memW[EDI] ← LowWidth(EAX);         (* AL for B, EAX for D *)
EDI ← EDI + (DF ? −W : +W);       (* modulo 2^32 *)
```

Without a repeat mode, one primitive iteration runs. With `REP`, if
`ECX = 0` no store or update occurs; otherwise each iteration stores the
same accumulator value, adjusts `EDI`, and decrements `ECX` until it
reaches zero. The repeat loop and fault-restart rules are in
[String Operations](04-instruction-set-overview.md#string-operations).

**Description**

`STOSB` stores `AL` into the byte at `[EDI]`. `STOSD` stores the full
dword `EAX` into the dword at `[EDI]` in little-endian byte order. The
accumulator is unchanged. `EDI` then advances by one or four when
`DF = 0` or moves backward by that amount when `DF = 1`. `ESI` and
`ECX` are not used except that `ECX` is the count for a repeated form.
`STOS` is commonly used to fill a memory block with a constant byte or
dword.

**Flags Affected**

None. `DF` controls the pointer direction but is unchanged.

**Exceptions**

`#UD` for a reserved string-control encoding or invalid repeat mode.
`#PF` if a destination write cannot be completed. For a repeated
instruction, completed stores remain committed; the faulting iteration
has no partial architectural effect.

## SUB — Subtract

| Opcode | Instruction | Description |
|:---|:---|:---|
| `14` | `SUB r/m8, r8` | Subtract byte register from r/m8 |
| `15` | `SUB r/m32, r32` | Subtract dword register from r/m32 |
| `16` | `SUB r8, r/m8` | Subtract r/m8 from byte register |
| `17` | `SUB r32, r/m32` | Subtract r/m32 from dword register |
| `20 /5` | `SUB r/m8, imm8` | Subtract immediate byte from r/m8 |
| `21 /5` | `SUB r/m32, imm32` | Subtract immediate dword from r/m32 |
| `22 /5` | `SUB r/m32, imm8` | Subtract sign-extended imm8 from r/m32 |

**Operation**

```text
a ← DEST;
b ← SRC;                         (* imm8 is sign-extended when DEST is dword *)
(result, CF, PF, AF, ZF, SF, OF) ← SUB_FLAGS(a, b, 0);
DEST ← result;
```

**Description**

`SUB` subtracts the source from the destination and stores the result
in the destination. Unsigned borrow appears in `CF`; signed overflow
appears in `OF`. The source is unchanged. The destination may be a
register or memory dword/byte. Immediate values are extended to the
destination width as described for `ADD`.

**Flags Affected**

`CF`, `PF`, `AF`, `ZF`, `SF`, and `OF` are written by `SUB_FLAGS` with
borrow-in zero. `DF` is unchanged. All flag results are defined.

**Exceptions**

`#UD` for an illegal encoding. `#PF` if a memory operand cannot be read or
written. A fault leaves architectural state unchanged.

## TEST — Logical Compare

| Opcode | Instruction | Description |
|:---|:---|:---|
| `23` | `TEST r/m8, r8` | AND byte register with r/m8 for flags only |
| `24` | `TEST r/m32, r32` | AND dword register with r/m32 for flags only |
| `25 /0` | `TEST r/m8, imm8` | AND immediate byte with r/m8 for flags only |
| `26 /0` | `TEST r/m32, imm32` | AND immediate dword with r/m32 for flags only |

**Operation**

```text
result ← DEST AND SRC;
CF ← 0;  OF ← 0;  AF ← 0;
SF ← SignBit(result);
ZF ← (result = 0);
PF ← EvenParity(LowByte(result));
(* result is discarded; operands are unchanged *)
```

**Description**

`TEST` performs a bitwise AND of its operands and sets the logical flags
without storing the result. Neither a register nor a memory destination
is written; a memory source is only read. It is used to test selected
bits: `ZF` is set when no tested bit is one. The register source may be
on either side because AND is commutative; immediate forms use
ModR/M `reg = 000` (`/0`) and select the r/m operand as the destination
field for encoding purposes only.

**Flags Affected**

`CF`, `OF`, and `AF` are cleared. `SF`, `ZF`, and `PF` are set from the
tested result. `DF` is unchanged.

**Exceptions**

`#UD` for an illegal ModR/M extension or other reserved encoding. `#PF`
if a memory operand cannot be read. `#DE` cannot be raised.

## XCHG — Exchange

| Opcode | Instruction | Description |
|:---|:---|:---|
| `4A` | `XCHG r/m8, r8` | Exchange byte register and r/m8 |
| `4B` | `XCHG r/m32, r32` | Exchange dword register and r/m32 |

**Operation**

```text
temp ← DEST;
DEST ← SRC;
SRC ← temp;
```

**Description**

`XCHG` swaps the contents of its two operands. One operand is selected
by ModR/M `reg` and the other by `r/m`; either operand may be the
register and the other may be register or memory. A register-register
form with both selectors naming the same register has no effect. A
memory form reads the dword or byte at its effective address, writes the
register value there, and places the old memory value in the register.
No immediate form exists.

This edition defines the single-instruction result of `XCHG`. It does not
specify interprocessor atomicity, cache coherency, or memory ordering for
a memory form; those guarantees are outside this volume.

**Flags Affected**

None.

**Exceptions**

`#UD` for an illegal encoding. `#PF` if a memory operand cannot be read or
written. A fault leaves architectural state unchanged.

## XOR — Logical Exclusive OR

| Opcode | Instruction | Description |
|:---|:---|:---|
| `18` | `XOR r/m8, r8` | Bitwise XOR byte register with r/m8 |
| `19` | `XOR r/m32, r32` | Bitwise XOR dword register with r/m32 |
| `1A` | `XOR r8, r/m8` | Bitwise XOR r/m8 with byte register |
| `1B` | `XOR r32, r/m32` | Bitwise XOR r/m32 with dword register |
| `20 /6` | `XOR r/m8, imm8` | Bitwise XOR r/m8 with immediate |
| `21 /6` | `XOR r/m32, imm32` | Bitwise XOR r/m32 with immediate dword |
| `22 /6` | `XOR r/m32, imm8` | Bitwise XOR r/m32 with sign-extended imm8 |

**Operation**

```text
result ← DEST XOR SRC;
DEST ← result;
CF ← 0;  OF ← 0;  AF ← 0;
SF ← SignBit(result);
ZF ← (result = 0);
PF ← EvenParity(LowByte(result));
```

**Description**

`XOR` sets each destination bit to one when the corresponding destination
and source bits differ. It is used for bit toggling, parity construction,
and clearing a register by XORing it with itself. Immediate operands are
extended to the destination width before the operation. The source is
unchanged.

**Flags Affected**

`CF`, `OF`, and `AF` are cleared. `SF`, `ZF`, and `PF` are set from the
result. `DF` is unchanged.

**Exceptions**

`#UD` for an illegal encoding. `#PF` if a memory operand cannot be read or
written. A fault leaves architectural state unchanged.
