## REM — Unsigned Remainder

| Opcode | Instruction | Description |
|:---|:---|:---|
| `C7` | `REM r32, r/m32` | Unsigned remainder of r32 by r/m32, overwriting r32 |

RX and ModR/M are mandatory. `reg` names the dividend and remainder
register; `r/m` names the divisor.

**Operation**

```text
dividend ← ZeroExtend32(DEST);
divisor ← ZeroExtend32(SRC);
IF divisor = 0 THEN raise #DE; FI;
remainder ← dividend MOD divisor;  (* floor division remainder *)
DEST ← remainder;
CF ← 0;  PF ← 0;  ZF ← 0;  SF ← 0;  OF ← 0;
```

**Description**

`REM` computes the unsigned remainder of the old destination dword divided
by the source dword and writes it back to the destination. It is an
independent instruction, not the second result of `DIV`. The dividend is
one dword; there is no implicit high-half register or `CDQ`.

The remainder is always less than the nonzero divisor and fits in 32 bits.
A zero divisor raises `#DE`. On success all condition flags are cleared;
on `#DE` flags are unchanged. A false predicate skips the division and
suppresses `#DE`.

**Flags Affected**

On successful completion, `CF`, `PF`, `ZF`, `SF`, and `OF` are cleared.
On `#DE`, flags are unchanged.

**Exceptions**

`#DE` for a zero divisor. `#UD` for an illegal encoding. `#PF` if the
divisor is a memory operand that cannot be read.

## RET — Return from Procedure

| Opcode | Instruction | Description |
|:---|:---|:---|
| `94` | `RET` | Pop the return EIP from the `r2` stack |
| `95` | `RET imm32` | Pop the return EIP and release imm32 argument bytes |

`RET` has no RX or ModR/M. A predicate prefix is allowed and makes the
return conditional.

**Operation**

```text
returnEIP ← Read32(r2);
r2 ← r2 + 4;                      (* modulo 2^32 *)
EIP ← returnEIP;
IF imm32 form THEN
    r2 ← r2 + imm32;              (* unsigned, modulo 2^32 *)
FI;
```

**Description**

`RET` reads a 32-bit return address from the top of stack at `r2/rSP`,
advances `r2` by four, and loads the value into `EIP`. The immediate form
then adds an unsigned 32-bit immediate to `r2`, allowing a near return to
discard argument dwords pushed by the caller. The immediate is data, not
an operand-size selector; its width is 32 bits in both encoding and
arithmetic. The total stack-pointer increment, including the four-byte
return-address pop, is `4 + imm32` bytes.

Only a near return is defined. There is no far return, segment reload,
stack switch, or privilege-level change on `RET`. The return target must
be a valid 32-bit virtual address in the current address space. A false
predicate skips the stack read, stack-pointer changes, and transfer; it
also suppresses the target fetch.

**Flags Affected**

None.

**Exceptions**

`#PF` if the return-address read from the stack cannot be completed, or if
fetching the target instruction faults. `#UD` cannot be raised for either
defined form.

## ROL — Rotate Left

| Opcode | Instruction | Description |
|:---|:---|:---|
| `60` | `ROL r/m8, rXL` | Rotate byte left by an explicit register count |
| `61` | `ROL r/m32, rXL` | Rotate dword left by an explicit register count |
| `30 /0` | `ROL r/m8, imm8` | Rotate byte left by immediate count |
| `31 /0` | `ROL r/m32, imm8` | Rotate dword left by immediate count |

RX and ModR/M are mandatory. For `60` and `61`, ModR/M `reg` selects the
`rXL` count register and `r/m` selects the destination. For `30` and `31`,
`reg` is the fixed `/0` extension and the immediate supplies the count.

**Operation**

```text
count ← CountSource AND 31;       (* CountSource is rXL value or imm8 *)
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
(* PF, ZF, and SF are unchanged *)
```

**Description**

`ROL` rotates the bits of its destination left within the operand width.
The most significant bit leaving the top enters bit 0; `CF` receives a copy
of that bit. The count is an immediate byte or the low byte of any general
register, masked to five bits. The count is read before any destination
write, so the count register may also be the destination register. Repeated
single-bit rotations define the result for every masked count, including
multiples of the operand width.

A zero masked count changes no destination bit and no flag. For a nonzero
count, `CF` is the last bit rotated out. `OF` is `MSB(result) XOR CF` for
count one and is cleared for any other nonzero count. `PF`, `ZF`, and `SF`
are unchanged, so a rotate cannot set the zero or sign flag.

**Flags Affected**

For a nonzero masked count, `CF` and `OF` are written as shown. For a zero
masked count, all flags are unchanged. `PF`, `ZF`, and `SF` are unchanged.

**Exceptions**

`#UD` for an illegal ModR/M extension or other reserved encoding. `#PF`
if a memory operand cannot be read or written.

## ROR — Rotate Right

| Opcode | Instruction | Description |
|:---|:---|:---|
| `62` | `ROR r/m8, rXL` | Rotate byte right by an explicit register count |
| `63` | `ROR r/m32, rXL` | Rotate dword right by an explicit register count |
| `30 /1` | `ROR r/m8, imm8` | Rotate byte right by immediate count |
| `31 /1` | `ROR r/m32, imm8` | Rotate dword right by immediate count |

RX and ModR/M are mandatory. For `62` and `63`, ModR/M `reg` selects the
`rXL` count register and `r/m` selects the destination. For `30` and `31`,
`reg` is the fixed `/1` extension and the immediate supplies the count.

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
(* PF, ZF, and SF are unchanged *)
```

**Description**

`ROR` rotates the destination bits right within the operand width. The
least significant bit leaving the bottom enters the most significant bit;
`CF` receives a copy of that bit. The count is an immediate byte or the low
byte of any general register, masked to five bits and read before any
destination write. A zero masked count changes no state. For a nonzero
count, `OF` is the XOR of the two most significant bits of the result when
the count is one, and is cleared for any other nonzero count. `PF`, `ZF`,
and `SF` are unchanged.

**Flags Affected**

For a nonzero masked count, `CF` and `OF` are written as shown. For a zero
masked count, all flags are unchanged. `PF`, `ZF`, and `SF` are unchanged.

**Exceptions**

`#UD` for an illegal ModR/M extension or other reserved encoding. `#PF`
if a memory operand cannot be read or written.

## RVF — Reverse Flags by Mask

| Opcode | Instruction | Description |
|:---|:---|:---|
| `6C` | `RVF imm32` | Complement defined EFLAGS bits selected by immediate mask |
| `6F /0` | `RVF r32` | Complement defined EFLAGS bits selected by register mask |

The `6F` form uses RX and ModR/M with `mod = 11` and `reg = /0`; `r/m`
selects the mask register. `6C` has no RX or ModR/M.

**Operation**

```text
mask ← SRC AND 000008C5H;         (* defined bits only *)
EFLAGS ← EFLAGS XOR mask;
```

**Description**

`RVF` reverses each defined flag selected by its dword mask and leaves the
other flags unchanged. Bit 0 selects `CF`, bit 2 selects `PF`, bit 6
selects `ZF`, bit 7 selects `SF`, and bit 11 selects `OF`. Reserved mask
bits and reserved EFLAGS bits are unaffected. This is also known as the
complement or toggle operation; the mnemonic is spelled `RVF`.

**Flags Affected**

Only the defined bits selected by `mask AND 000008C5H` are toggled. All
other `EFLAGS` bits are unchanged.

**Exceptions**

`#UD` for a reserved ModR/M form, nonzero `reg`, nonzero unused RX field,
or illegal encoding of the register form.

## SAR — Shift Arithmetic Right

| Opcode | Instruction | Description |
|:---|:---|:---|
| `68` | `SAR r/m8, rXL` | Arithmetic shift right by an explicit register count |
| `69` | `SAR r/m32, rXL` | Arithmetic shift right by an explicit register count |
| `30 /7` | `SAR r/m8, imm8` | Arithmetic shift right by immediate count |
| `31 /7` | `SAR r/m32, imm8` | Arithmetic shift right by immediate count |

RX and ModR/M are mandatory. For `68` and `69`, ModR/M `reg` selects the
`rXL` count register and `r/m` selects the destination. For `30` and `31`,
`reg` is the fixed `/7` extension and the immediate supplies the count.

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
    OF ← 0;
FI;
```

**Description**

`SAR` shifts its destination right by the masked count, replicating the
original most significant bit into each vacated upper position. Thus a
negative value remains negative and a nonnegative value remains
nonnegative. Shifting by a count at least as large as the width fills the
destination with its original sign bit. `CF` is the last bit shifted out:
after the value has become all zeros it is zero, and after a negative value
has become all ones it is one.

A zero masked count leaves the destination and all flags unchanged. For a
nonzero count, `SF` is the resulting sign, `ZF` reports whether the result
is zero, `PF` describes its low byte, and `OF` is cleared. The count is
read before a destination write, so the count register may alias the
destination.

**Flags Affected**

For a nonzero masked count, `CF`, `PF`, `ZF`, `SF`, and `OF` are written
as shown. For a zero masked count, all flags are unchanged.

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

Each row uses ModR/M and its mandatory RX byte.

**Operation**

```text
a ← DEST;
b ← SRC;                         (* imm8 is sign-extended when DEST is dword *)
(result, CF, PF, ZF, SF, OF) ← SUB_FLAGS(a, b, CF);
DEST ← result;
```

**Description**

`SBB` subtracts the source and the old `CF` from the destination. It is the
borrow-propagating companion of `ADD`/`ADC` for multi-dword unsigned
arithmetic. The source is not changed. An 8-bit immediate is sign-extended
when the destination is a dword.

**Flags Affected**

`CF`, `PF`, `ZF`, `SF`, and `OF` are written by `SUB_FLAGS` using the old
`CF` as borrow-in. All other flags are unchanged.

**Exceptions**

`#UD` for an illegal encoding. `#PF` if a memory operand cannot be read or
written.

## SHL — Shift Left

| Opcode | Instruction | Description |
|:---|:---|:---|
| `64` | `SHL r/m8, rXL` | Logical shift left by an explicit register count |
| `65` | `SHL r/m32, rXL` | Logical shift left by an explicit register count |
| `30 /4` | `SHL r/m8, imm8` | Logical shift left by immediate count |
| `31 /4` | `SHL r/m32, imm8` | Logical shift left by immediate count |

`SAL` is an assembler alias for `SHL` and uses the same encodings. RX and
ModR/M are mandatory. For `64` and `65`, `reg` selects the `rXL` count
register and `r/m` selects the destination. For `30` and `31`, `reg` is
the fixed `/4` extension and the immediate supplies the count.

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
    IF count = 1 THEN
        OF ← MostSignificantBit(DEST) XOR CF;
    ELSE
        OF ← 0;
    FI;
FI;
```

**Description**

`SHL` shifts the destination left, inserting zeros into bit 0 and
discarding the most significant bit. The count is an immediate byte or
the low byte of any general register, masked to five bits and read before
any destination write. A zero masked count changes no destination bit and
no flag. For a nonzero count, `CF` is the last bit shifted out, `SF`, `ZF`,
and `PF` describe the result, and `OF` is `MSB(result) XOR CF` for count one
and is cleared for larger counts.

A byte shifted left by exactly eight places produces zero, but `CF` is the
original bit 0, the eighth bit shifted out. For masked counts from 9
through 31, `CF` is zero because later outgoing bits are the zeros that
entered after the original bits were exhausted.

**Flags Affected**

For a nonzero masked count, `CF`, `PF`, `ZF`, `SF`, and `OF` are written
as shown. For a zero masked count, all flags are unchanged.

**Exceptions**

`#UD` for an illegal ModR/M extension or other reserved encoding. `#PF`
if a memory operand cannot be read or written.

## SHR — Shift Right Logical

| Opcode | Instruction | Description |
|:---|:---|:---|
| `66` | `SHR r/m8, rXL` | Logical shift right by an explicit register count |
| `67` | `SHR r/m32, rXL` | Logical shift right by an explicit register count |
| `30 /5` | `SHR r/m8, imm8` | Logical shift right by immediate count |
| `31 /5` | `SHR r/m32, imm8` | Logical shift right by immediate count |

RX and ModR/M are mandatory. For `66` and `67`, `reg` selects the `rXL`
count register and `r/m` selects the destination. For `30` and `31`, `reg`
is the fixed `/5` extension and the immediate supplies the count.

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
    IF count = 1 THEN OF ← originalMSB; ELSE OF ← 0; FI;
FI;
```

**Description**

`SHR` shifts the destination right, inserting zeros into the most
significant bit and discarding the least significant bit. The count is an
immediate byte or the low byte of any general register, masked to five bits
and read before any destination write. The zero-count case leaves the
destination and flags unchanged.

For a nonzero count, `CF` is the last bit shifted out, `SF` is zero because
the top bit is filled with zero, `ZF` and `PF` describe the result, and
`OF` is the original most significant bit for count one and is cleared for
larger counts. For a count at least as large as the width, the destination
becomes zero and `CF` is the last zero/one bit shifted out by the defined
loop.

**Flags Affected**

For a nonzero masked count, `CF`, `PF`, `ZF`, `SF`, and `OF` are written
as shown. For a zero masked count, all flags are unchanged.

**Exceptions**

`#UD` for an illegal ModR/M extension or other reserved encoding. `#PF`
if a memory operand cannot be read or written.

## STF — Set Flags by Mask

| Opcode | Instruction | Description |
|:---|:---|:---|
| `6B` | `STF imm32` | Set defined EFLAGS bits selected by immediate mask |
| `6E /0` | `STF r32` | Set defined EFLAGS bits selected by register mask |

The `6E` form uses RX and ModR/M with `mod = 11` and `reg = /0`; `r/m`
selects the mask register. `6B` has no RX or ModR/M.

**Operation**

```text
mask ← SRC AND 000008C5H;         (* defined bits only *)
EFLAGS ← EFLAGS OR mask;
```

**Description**

`STF` sets each defined flag selected by its dword mask and leaves the
others unchanged. Bit 0 selects `CF`, bit 2 selects `PF`, bit 6 selects
`ZF`, bit 7 selects `SF`, and bit 11 selects `OF`. Reserved mask bits are
ignored. A zero mask changes nothing. The instruction performs no
arithmetic flag calculation.

**Flags Affected**

Only the defined bits selected by `mask AND 000008C5H` are set. All other
`EFLAGS` bits are unchanged.

**Exceptions**

`#UD` for a reserved ModR/M form, nonzero `reg`, nonzero unused RX field,
or illegal encoding of the register form.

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

Each row uses ModR/M and its mandatory RX byte.

**Operation**

```text
a ← DEST;
b ← SRC;                         (* imm8 is sign-extended when DEST is dword *)
(result, CF, PF, ZF, SF, OF) ← SUB_FLAGS(a, b, 0);
DEST ← result;
```

**Description**

`SUB` subtracts the source from the destination and stores the result in
the destination. Unsigned borrow appears in `CF`; signed overflow appears
in `OF`. The source is unchanged. The destination may be a register or
memory byte or dword. Immediate values are extended to the destination
width as described for `ADD`.

**Flags Affected**

`CF`, `PF`, `ZF`, `SF`, and `OF` are written by `SUB_FLAGS` with borrow-in
zero. All other flags are unchanged.

**Exceptions**

`#UD` for an illegal encoding. `#PF` if a memory operand cannot be read or
written.

## TEST — Logical Compare

| Opcode | Instruction | Description |
|:---|:---|:---|
| `23` | `TEST r/m8, r8` | AND byte register with r/m8 for flags only |
| `24` | `TEST r/m32, r32` | AND dword register with r/m32 for flags only |
| `25 /0` | `TEST r/m8, imm8` | AND immediate byte with r/m8 for flags only |
| `26 /0` | `TEST r/m32, imm32` | AND immediate dword with r/m32 for flags only |

RX and ModR/M are mandatory.

**Operation**

```text
result ← DEST AND SRC;
CF ← 0;  OF ← 0;
SF ← SignBit(result);
ZF ← (result = 0);
PF ← EvenParity(LowByte(result));
(* result is discarded; operands are unchanged *)
```

**Description**

`TEST` performs a bitwise AND of its operands and sets the logical flags
without storing the result. Neither a register nor a memory destination
is written; a memory source is only read. It is used to test selected bits:
`ZF` is set when no tested bit is one. The register source may be on either
side because AND is commutative; immediate forms use `reg = /0` and select
the r/m operand as the destination field for encoding purposes only.

**Flags Affected**

`CF` and `OF` are cleared. `SF`, `ZF`, and `PF` are set from the tested
result. All other flags are unchanged.

**Exceptions**

`#UD` for an illegal ModR/M extension or other reserved encoding. `#PF`
if a memory operand cannot be read.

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

Each row uses ModR/M and its mandatory RX byte.

**Operation**

```text
result ← DEST XOR SRC;
DEST ← result;
CF ← 0;  OF ← 0;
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

`CF` and `OF` are cleared. `SF`, `ZF`, and `PF` are set from the result.
All other flags are unchanged.

**Exceptions**

`#UD` for an illegal encoding. `#PF` if a memory operand cannot be read or
written.
