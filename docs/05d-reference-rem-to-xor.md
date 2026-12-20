## REM — Unsigned Remainder

| Opcode | Instruction | Description |
|:---|:---|:---|
| `22` | `REM dividend,divisor,dst` | Unsigned remainder of dividend by divisor into dst |

`REM` is dword-only and non-destructive. Both sources are readable dword
values and `dst` is `reg32` or `mem32`. Byte data operands raise `#UD`.

**Operation**

```text
dividend ← ZeroExtend32(SRC1);
divisor ← ZeroExtend32(SRC2);
IF divisor = 0 THEN raise #DE; FI;
remainder ← dividend MOD divisor;
DST ← remainder;
CF ← 0;  PF ← 0;  ZF ← 0;  SF ← 0;  OF ← 0;
```

**Description**

Computes the unsigned remainder of the first source dword divided by the
second and writes it to the destination. It is independent of `DIV`. A zero
divisor raises `#DE`; on `#DE` flags are unchanged.

**Flags Affected**

On success, `CF`, `PF`, `ZF`, `SF`, and `OF` are cleared. On `#DE`, flags
are unchanged.

**Exceptions**

`#DE` for a zero divisor. `#UD` for a byte data operand, invalid width/role, or
reserved encoding. `#PF` if a required memory access fails.

## RET — Return from Procedure

| Opcode | Instruction | Description |
|:---|:---|:---|
| `23` | `RET` | Pop the return EIP from the r2 stack |
| `2F` | `RET imm32` | Pop the return EIP and release imm32 argument bytes |

`RET` has no operand and uses opcode `23H`. The stack-adjustment form uses
opcode `2FH` and exactly one `imm32` operand; `imm8` and other operands are
invalid. Both forms use implicit `r2/rSP`. The old RX/opcode encoding is
removed.

**Operation**

```text
returnEIP ← Read32(r2);
r2 ← r2 + 4;
EIP ← returnEIP;
IF imm32 form THEN
    r2 ← r2 + imm32;              (* unsigned, modulo 2^32 *)
FI;
```

**Description**

Reads a 32-bit return address from the top of the `r2/rSP` stack, advances
`r2` by four, and loads the return address into EIP. The second form then
adds the dword immediate to `r2` to discard argument bytes. The total
increment is `4 + imm32`. Only a near return exists; no segment reload,
stack switch, or privilege change occurs. A false predicate skips the stack
read and transfer.

**Flags Affected**

None.

**Exceptions**

`#UD` for an operand or opcode combination other than the two defined
schemas. `#PF` if the return-address read or target fetch faults.

## ROL — Rotate Left

| Opcode | Instruction | Description |
|:---|:---|:---|
| `24` | `ROL value,count,dst` | Rotate a byte or dword left by a control count |

`ROL` is byte-or-dword; `dst` selects the data width and `value` must match
it. `count` is a width-neutral control value from a register, memory, or
immediate; only its low five bits are used. The old two-operand and
CL-style forms are removed.

**Operation**

```text
v ← SRC1;
count ← CountSource AND 31;
IF count ≠ 0 THEN
    REPEAT count TIMES
        temp ← MostSignificantBit(v);
        v ← (v << 1) OR temp;
        CF ← temp;
    OD;
    DST ← v;
    IF count = 1 THEN OF ← MostSignificantBit(DST) XOR CF;
    ELSE OF ← 0; FI;
FI;
(* PF, ZF, and SF are unchanged *)
```

**Description**

Rotates the value bits left within the selected width. The bit leaving the
top enters bit 0 and is copied to `CF`. The count is read before any
destination write; a memory count is a separate memory operand. A zero
masked count leaves the result and all flags unchanged. For any nonzero
count, `OF` is `MSB(result) XOR CF` when count is one and is cleared for
other counts. `PF`, `ZF`, and `SF` are unchanged.

**Flags Affected**

For a nonzero count, `CF` and `OF` are written; for count zero, no flags
change. `PF`, `ZF`, and `SF` are unchanged.

**Exceptions**

`#UD` for an invalid data width, invalid role, or more than two memory
operands. `#PF` if a required memory access fails.

## ROR — Rotate Right

| Opcode | Instruction | Description |
|:---|:---|:---|
| `25` | `ROR value,count,dst` | Rotate a byte or dword right by a control count |

`ROR` is byte-or-dword; `value` and `dst` must match the width selected by
`dst`. `count` is a width-neutral control value; only its low five bits are
used.

**Operation**

```text
v ← SRC1;
count ← CountSource AND 31;
IF count ≠ 0 THEN
    REPEAT count TIMES
        temp ← LeastSignificantBit(v);
        v ← (v >>> 1) OR (temp << (Width−1));
        CF ← temp;
    OD;
    DST ← v;
    IF count = 1 THEN
        OF ← MostSignificantBit(DST) XOR Bit(DST, Width−2);
    ELSE OF ← 0; FI;
FI;
(* PF, ZF, and SF are unchanged *)
```

**Description**

Rotates the value bits right within the selected width. The bit leaving the
bottom enters the top and is copied to `CF`. A zero masked count leaves the
value and flags unchanged. For nonzero count, `OF` is the XOR of the two
most significant result bits when count is one and is zero otherwise.
`PF`, `ZF`, and `SF` are unchanged.

**Flags Affected**

For a nonzero count, `CF` and `OF` are written; for count zero, no flags
change. `PF`, `ZF`, and `SF` are unchanged.

**Exceptions**

`#UD` for an invalid data width, invalid role, or more than two memory
operands. `#PF` if a required memory access fails.

## RVF — Reverse Flags by Mask

| Opcode | Instruction | Description |
|:---|:---|:---|
| `26` | `RVF mask` | Complement defined EFLAGS bits selected by a dword mask |

`mask` is a dword register, memory dword, `imm32`, or sign-extended `imm8`.
The destination is implicit EFLAGS.

**Operation**

```text
mask ← SRC AND 000008C5H;
EFLAGS ← EFLAGS XOR mask;
```

**Description**

Reverses each defined flag selected by the dword mask and leaves other
flags unchanged. Bit 0 selects `CF`, bit 2 `PF`, bit 6 `ZF`, bit 7 `SF`,
and bit 11 `OF`. Reserved bits are ignored. It is also called the toggle or
complement operation.

**Flags Affected**

Only defined bits selected by `mask AND 000008C5H` are toggled. All other
EFLAGS bits are unchanged.

**Exceptions**

`#UD` for an invalid operand class, width, or reserved encoding. `#PF` if a
memory mask cannot be read.

## SAR — Shift Arithmetic Right

| Opcode | Instruction | Description |
|:---|:---|:---|
| `27` | `SAR value,count,dst` | Shift a byte or dword right, replicating the sign |

`SAR` is byte-or-dword; `value` and `dst` match the width selected by `dst`.
`count` is a width-neutral control value from a register, memory, or
immediate; only its low five bits are used.

**Operation**

```text
v ← SRC1;
count ← CountSource AND 31;
IF count ≠ 0 THEN
    sign ← MostSignificantBit(v);
    REPEAT count TIMES
        CF ← LeastSignificantBit(v);
        v ← (v >>> 1) OR (sign << (Width−1));
    OD;
    DST ← v;
    SF ← sign;
    ZF ← (DST = 0);
    PF ← EvenParity(LowByte(DST));
    OF ← 0;
FI;
```

**Description**

Shifts the value right, filling vacated upper positions with the original
sign bit. For a count at least the width, the result becomes all copies of
the sign bit. `CF` is the last bit shifted out. A zero masked count leaves
the value and all flags unchanged. For nonzero count, `SF` is the resulting
sign, `ZF` reports zero, `PF` describes the low byte, and `OF` is cleared.
The count is read before any destination write.

**Flags Affected**

For nonzero count, `CF`, `PF`, `ZF`, `SF`, and `OF` are written as shown;
for count zero, no flags change.

**Exceptions**

`#UD` for an invalid data width, invalid role, or more than two memory
operands. `#PF` if a required memory access fails.

## SBB — Subtract with Borrow

| Opcode | Instruction | Description |
|:---|:---|:---|
| `28` | `SBB src1,src2,dst` | Subtract src2 and old CF from src1 into dst |

`SBB` is byte-or-dword; `dst` selects the width. `imm8` is sign-extended
when the operation is dword. The old two-operand forms are removed.

**Operation**

```text
a ← SRC1;  b ← SRC2;
(result, CF, PF, ZF, SF, OF) ← SUB_FLAGS(a, b, CF);
DST ← result;
```

**Description**

Subtracts the second source and the old borrow `CF` from the first source
and writes the result to the destination. It is the borrow-propagating
companion of `ADC` in multi-dword unsigned arithmetic. The sources are
unchanged.

**Flags Affected**

`CF`, `PF`, `ZF`, `SF`, and `OF` are written by `SUB_FLAGS` with the old
`CF` as borrow-in. All other flags are unchanged.

**Exceptions**

`#UD` for an invalid encoding, width mismatch, or more than two memory
operands. `#PF` if a required memory access fails.

## SHL — Shift Left

| Opcode | Instruction | Description |
|:---|:---|:---|
| `29` | `SHL value,count,dst` | Logical shift left by a control count |

`SAL` is an assembler alias for `SHL`; it uses the same opcode and is not a
separate family. `SHL` is byte-or-dword; `value` and `dst` match the width
selected by `dst`. The count is a width-neutral control value; only its low
five bits are used.

**Operation**

```text
v ← SRC1;
count ← CountSource AND 31;
IF count ≠ 0 THEN
    REPEAT count TIMES
        temp ← MostSignificantBit(v);
        v ← (v << 1) AND WidthMask;
        CF ← temp;
    OD;
    DST ← v;
    SF ← MostSignificantBit(DST);
    ZF ← (DST = 0);
    PF ← EvenParity(LowByte(DST));
    IF count = 1 THEN OF ← MostSignificantBit(DST) XOR CF;
    ELSE OF ← 0; FI;
FI;
```

**Description**

Shifts the value left, inserting zero at bit 0 and discarding the most
significant bit. A zero masked count leaves the value and all flags
unchanged. For nonzero count, `CF` is the last bit shifted out, `SF`, `ZF`,
and `PF` describe the result, and `OF` is `MSB(result) XOR CF` for count one
and cleared for larger counts. The count is read before any destination
write.

**Flags Affected**

For nonzero count, `CF`, `PF`, `ZF`, `SF`, and `OF` are written as shown;
for count zero, no flags change.

**Exceptions**

`#UD` for an invalid data width, invalid role, or more than two memory
operands. `#PF` if a required memory access fails.

## SHR — Shift Right Logical

| Opcode | Instruction | Description |
|:---|:---|:---|
| `2A` | `SHR value,count,dst` | Logical shift right by a control count |

`SHR` is byte-or-dword; `value` and `dst` match the width selected by `dst`.
The count is a width-neutral control value; only its low five bits are used.

**Operation**

```text
v ← SRC1;
count ← CountSource AND 31;
IF count ≠ 0 THEN
    originalMSB ← MostSignificantBit(v);
    REPEAT count TIMES
        temp ← LeastSignificantBit(v);
        v ← v >>> 1;
        CF ← temp;
    OD;
    DST ← v;
    SF ← MostSignificantBit(DST);
    ZF ← (DST = 0);
    PF ← EvenParity(LowByte(DST));
    IF count = 1 THEN OF ← originalMSB; ELSE OF ← 0; FI;
FI;
```

**Description**

Shifts the value right, inserting zero at the most significant bit and
discarding the least significant bit. A zero masked count leaves the value
and flags unchanged. For nonzero count, `CF` is the last bit shifted out,
`SF` is zero because the top bit receives zero, `ZF` and `PF` describe the
result, and `OF` is the original most significant bit for count one and is
cleared for larger counts. The count is read before any destination write.

**Flags Affected**

For nonzero count, `CF`, `PF`, `ZF`, `SF`, and `OF` are written as shown;
for count zero, no flags change.

**Exceptions**

`#UD` for an invalid data width, invalid role, or more than two memory
operands. `#PF` if a required memory access fails.

## STF — Set Flags by Mask

| Opcode | Instruction | Description |
|:---|:---|:---|
| `2B` | `STF mask` | Set defined EFLAGS bits selected by a dword mask |

`mask` is a dword register, memory dword, `imm32`, or sign-extended `imm8`.
The destination is implicit EFLAGS.

**Operation**

```text
mask ← SRC AND 000008C5H;
EFLAGS ← EFLAGS OR mask;
```

**Description**

Sets each defined flag selected by the dword mask and leaves other flags
unchanged. Bit 0 selects `CF`, bit 2 `PF`, bit 6 `ZF`, bit 7 `SF`, and
bit 11 `OF`. Reserved bits are ignored. A zero mask changes nothing.

**Flags Affected**

Only defined bits selected by `mask AND 000008C5H` are set. All other
EFLAGS bits are unchanged.

**Exceptions**

`#UD` for an invalid operand class, width, or reserved encoding. `#PF` if a
memory mask cannot be read.

## SUB — Subtract

| Opcode | Instruction | Description |
|:---|:---|:---|
| `2C` | `SUB src1,src2,dst` | Subtract src2 from src1 into dst |

`SUB` is byte-or-dword; `dst` selects the width. `imm8` is sign-extended
when the operation is dword. The old two-operand forms are removed.

**Operation**

```text
(result, CF, PF, ZF, SF, OF) ← SUB_FLAGS(SRC1, SRC2, 0);
DST ← result;
```

**Description**

Subtracts the second source from the first and writes the result to the
destination. Unsigned borrow appears in `CF`; signed overflow in `OF`. The
sources are unchanged.

**Flags Affected**

`CF`, `PF`, `ZF`, `SF`, and `OF` are written by `SUB_FLAGS` with borrow-in
zero. All other flags are unchanged.

**Exceptions**

`#UD` for an invalid encoding, width mismatch, or more than two memory
operands. `#PF` if a required memory access fails.

## TEST — Logical Compare

| Opcode | Instruction | Description |
|:---|:---|:---|
| `2D` | `TEST src1,src2` | Bitwise AND for flags only; no result destination |

`TEST` is byte-or-dword and has no result destination. The first
non-immediate source selects the width; if both are immediate, two `imm8`
select byte and two `imm32` select dword. Mixing immediate widths raises
`#UD`. `imm8` is sign-extended in a dword test.

**Operation**

```text
result ← SRC1 AND SRC2;
CF ← 0;  OF ← 0;
SF ← SignBit(result);
ZF ← (result = 0);
PF ← EvenParity(LowByte(result));
(* result is discarded; both sources are unchanged *)
```

**Description**

Performs a bitwise AND of the two sources and sets logical flags without
writing a result. Neither source is modified. Both sources may be memory or
immediate, subject to the two-memory limit. The old immediate-specific
opcode group is removed.

**Flags Affected**

`CF` and `OF` are cleared. `SF`, `ZF`, and `PF` are set from the tested
result. All other flags are unchanged.

**Exceptions**

`#UD` for an invalid width combination, invalid encoding, or more than two
memory operands. `#PF` if a required memory access fails.

## XOR — Logical Exclusive OR

| Opcode | Instruction | Description |
|:---|:---|:---|
| `2E` | `XOR src1,src2,dst` | Bitwise XOR of two operands into dst |

`XOR` is byte-or-dword; `dst` selects the width. `imm8` is sign-extended
when the operation is dword.

**Operation**

```text
result ← SRC1 XOR SRC2;
DST ← result;
CF ← 0;  OF ← 0;
SF ← SignBit(result);
ZF ← (result = 0);
PF ← EvenParity(LowByte(result));
```

**Description**

Sets each destination bit to one exactly when the corresponding source bits
differ. The sources are unchanged. Immediate sources follow the width rules
above. The old two-operand forms are removed.

**Flags Affected**

`CF` and `OF` are cleared. `SF`, `ZF`, and `PF` are set from the result. All
other flags are unchanged.

**Exceptions**

`#UD` for an invalid encoding, width mismatch, or more than two memory
operands. `#PF` if a required memory access fails.
