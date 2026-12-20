## ADC — Add with Carry

| Opcode | Instruction | Description |
|:---|:---|:---|
| `08` | `ADC r/m8, r8` | Add byte register and carry to r/m8 |
| `09` | `ADC r/m32, r32` | Add dword register and carry to r/m32 |
| `0A` | `ADC r8, r/m8` | Add r/m8 and carry to byte register |
| `0B` | `ADC r32, r/m32` | Add r/m32 and carry to dword register |
| `20 /2` | `ADC r/m8, imm8` | Add immediate byte and carry to r/m8 |
| `21 /2` | `ADC r/m32, imm32` | Add immediate dword and carry to r/m32 |
| `22 /2` | `ADC r/m32, imm8` | Add sign-extended imm8 and carry to r/m32 |

Each row uses ModR/M and its mandatory RX byte.

**Operation**

```text
a ← DEST;
b ← SRC;                         (* imm8 is sign-extended when DEST is dword *)
(result, CF, PF, ZF, SF, OF) ← ADD_FLAGS(a, b, CF);
DEST ← result;
```

`ADD_FLAGS` is defined in [Flag-Setting Rules](appendix-a-flag-rules.md#flag-setting-rules).
A byte register destination is one of `r0L`–`r31L`; only its bits 7:0
change.

**Description**

`ADC` adds the destination, the source, and the old `CF` as one integer
operation. It propagates a carry from a preceding addition. The source is
unchanged. A one-byte `PRED cc` prefix may precede the instruction; a false
predicate suppresses every write and all data-dependent faults.

**Flags Affected**

`CF`, `PF`, `ZF`, `SF`, and `OF` are written by `ADD_FLAGS` using the old
`CF` as carry-in. All other flags, including no other status bits, are
unchanged.

**Exceptions**

`#UD` for an illegal encoding. `#PF` if a required memory operand cannot
be read or written. A false predicate suppresses a data fault from a valid
instruction.

## ADD — Add

| Opcode | Instruction | Description |
|:---|:---|:---|
| `00` | `ADD r/m8, r8` | Add byte register to r/m8 |
| `01` | `ADD r/m32, r32` | Add dword register to r/m32 |
| `02` | `ADD r8, r/m8` | Add r/m8 to byte register |
| `03` | `ADD r32, r/m32` | Add r/m32 to dword register |
| `20 /0` | `ADD r/m8, imm8` | Add immediate byte to r/m8 |
| `21 /0` | `ADD r/m32, imm32` | Add immediate dword to r/m32 |
| `22 /0` | `ADD r/m32, imm8` | Add sign-extended imm8 to r/m32 |

Each row uses ModR/M and its mandatory RX byte.

**Operation**

```text
a ← DEST;
b ← SRC;                         (* imm8 is sign-extended when DEST is dword *)
(result, CF, PF, ZF, SF, OF) ← ADD_FLAGS(a, b, 0);
DEST ← result;
```

**Description**

`ADD` adds source to destination modulo 2^8 or 2^32 and stores the result
in the destination. It accepts a register or memory destination and a
register or immediate source. The three immediate forms differ only in
immediate width and destination width.

**Flags Affected**

`CF`, `PF`, `ZF`, `SF`, and `OF` are written by `ADD_FLAGS` with carry-in
zero. All other flags are unchanged.

**Exceptions**

`#UD` for an illegal encoding. `#PF` if a required memory operand cannot
be read or written. A false predicate suppresses a data fault from a valid
instruction.

## AND — Logical AND

| Opcode | Instruction | Description |
|:---|:---|:---|
| `10` | `AND r/m8, r8` | Bitwise AND byte register with r/m8 |
| `11` | `AND r/m32, r32` | Bitwise AND dword register with r/m32 |
| `12` | `AND r8, r/m8` | Bitwise AND r/m8 with byte register |
| `13` | `AND r32, r/m32` | Bitwise AND r/m32 with dword register |
| `20 /4` | `AND r/m8, imm8` | Bitwise AND r/m8 with immediate |
| `21 /4` | `AND r/m32, imm32` | Bitwise AND r/m32 with immediate dword |
| `22 /4` | `AND r/m32, imm8` | Bitwise AND r/m32 with sign-extended imm8 |

Each row uses ModR/M and its mandatory RX byte.

**Operation**

```text
result ← DEST AND SRC;
DEST ← result;
CF ← 0;  OF ← 0;
SF ← SignBit(result);
ZF ← (result = 0);
PF ← EvenParity(LowByte(result));
```

**Description**

`AND` performs a bitwise logical conjunction on each bit position. It is
the usual instruction for masking selected bits. Every immediate is
extended to the destination width before the operation.

**Flags Affected**

`CF` and `OF` are cleared. `SF`, `ZF`, and `PF` are set from the result.
All other flags are unchanged.

**Exceptions**

`#UD` for an illegal encoding. `#PF` if a required memory operand cannot
be read or written.

## BSF — Bit Scan Forward

| Opcode | Instruction | Description |
|:---|:---|:---|
| `36` | `BSF r32, r/m32` | Find least significant set bit in source |

RX and ModR/M are mandatory.

**Operation**

```text
IF SRC = 0 THEN
    ZF ← 1;                      (* DEST is unchanged *)
ELSE
    ZF ← 0;
    i ← 0;
    WHILE Bit(SRC, i) = 0 DO i ← i + 1; OD;
    DEST ← i;                    (* 0 ≤ i ≤ 31 *)
FI;
(* CF, PF, and SF are unchanged *)
```

**Description**

`BSF` scans the source dword from bit 0 toward bit 31 and writes the index
of the first set bit to the destination register. If the source is zero,
no set bit exists: `ZF` is set and `DEST` is left unchanged. This edition
defines the zero-source destination value rather than leaving it
unspecified.

**Flags Affected**

`ZF` only. `CF`, `PF`, `SF`, and `OF` are unchanged.

**Exceptions**

`#UD` for an illegal encoding. `#PF` if the source memory operand cannot
be read.

## BSR — Bit Scan Reverse

| Opcode | Instruction | Description |
|:---|:---|:---|
| `37` | `BSR r32, r/m32` | Find most significant set bit in source |

RX and ModR/M are mandatory.

**Operation**

```text
IF SRC = 0 THEN
    ZF ← 1;                      (* DEST is unchanged *)
ELSE
    ZF ← 0;
    i ← 31;
    WHILE Bit(SRC, i) = 0 DO i ← i − 1; OD;
    DEST ← i;                    (* 0 ≤ i ≤ 31 *)
FI;
(* CF, PF, and SF are unchanged *)
```

**Description**

`BSR` scans the source dword from bit 31 toward bit 0 and writes the index
of the first set bit to the destination register. If the source is zero,
`ZF` is set and the destination is unchanged. `BSF` and `BSR` locate the
two ends of a nonzero bit run.

**Flags Affected**

`ZF` only. `CF`, `PF`, `SF`, and `OF` are unchanged.

**Exceptions**

`#UD` for an illegal encoding. `#PF` if the source memory operand cannot
be read.

## BSWAP — Byte Swap

| Opcode | Instruction | Description |
|:---|:---|:---|
| `CA /0` | `BSWAP r32` | Reverse the four bytes of a dword register |

RX and ModR/M are mandatory. The ModR/M form must have `mod = 11`, `reg` =
`/0`, and a register `r/m`; RX.R is zero and RX.B extends `r/m`.

**Operation**

```text
temp ← DEST;
DEST[31:24] ← temp[7:0];
DEST[23:16] ← temp[15:8];
DEST[15:8]  ← temp[23:16];
DEST[7:0]   ← temp[31:24];
```

**Description**

`BSWAP` reverses the four bytes of a dword general register. It is useful
when converting between little-endian and big-endian byte order in
software. All 32 registers can be named through the RX extension. There is
no memory form; a memory-addressing ModR/M or a nonzero `reg` extension
raises `#UD`. `BSWAP` changes no flags.

**Flags Affected**

None.

**Exceptions**

`#UD` if the ModR/M form is not a `/0` register-direct operand or any RX
reserved/extension field is illegal. No data memory is accessed.

## BT — Bit Test

| Opcode | Instruction | Description |
|:---|:---|:---|
| `2C` | `BT r/m32, r32` | Copy selected bit to CF |
| `34 /0` | `BT r/m32, imm8` | Copy selected bit to CF |

RX and ModR/M are mandatory.

**Operation**

```text
base ← DEST;                      (* value, or dword at EA(DEST) *)
index ← (SRC AND 31);             (* SRC is r32 or imm8 *)
CF ← Bit(base, index);
OF ← 0;  SF ← 0;  PF ← 0;
(* ZF is unchanged; base is unchanged *)
```

**Description**

`BT` copies one bit of a dword operand to `CF` without modifying the
operand. The bit index is taken from the low five bits of the register or
immediate source. A register form tests the selected register directly. A
memory form tests the dword at the effective address; it does not index a
bit string outside that dword. Bit 0 is the least significant bit.

For `2C`, ModR/M `reg` selects the index register and `r/m` selects the
tested dword. For `34 /0`, `reg` is the fixed opcode extension and the
following byte is the index.

**Flags Affected**

`CF` receives the selected bit. `OF`, `SF`, and `PF` are cleared. `ZF` is
unchanged.

**Exceptions**

`#UD` for an illegal ModR/M extension or other reserved encoding. `#PF`
if a memory operand cannot be read.

## BTC — Bit Test and Complement

| Opcode | Instruction | Description |
|:---|:---|:---|
| `2F` | `BTC r/m32, r32` | Copy selected bit to CF, then complement it |
| `34 /3` | `BTC r/m32, imm8` | Copy selected bit to CF, then complement it |

RX and ModR/M are mandatory.

**Operation**

```text
base ← DEST;
index ← (SRC AND 31);
old ← Bit(base, index);
Bit(base, index) ← NOT old;
CF ← old;
OF ← 0;  SF ← 0;  PF ← 0;
(* ZF is unchanged; DEST receives the modified base *)
```

**Description**

`BTC` copies the old selected bit to `CF` and then complements the same
bit in the destination. The index is masked to five bits. For a memory
destination the modified value is written back as a dword at the same
effective address. No bit outside the addressed dword is changed. In
`2F`, ModR/M `reg` is the index register; in `34 /3`, `reg` is the fixed
group extension.

**Flags Affected**

`CF` receives the old bit. `OF`, `SF`, and `PF` are cleared. `ZF` is
unchanged.

**Exceptions**

`#UD` for an illegal ModR/M extension or other reserved encoding. `#PF`
if a memory operand cannot be read or written.

## BTR — Bit Test and Reset

| Opcode | Instruction | Description |
|:---|:---|:---|
| `2E` | `BTR r/m32, r32` | Copy selected bit to CF, then clear it |
| `34 /2` | `BTR r/m32, imm8` | Copy selected bit to CF, then clear it |

RX and ModR/M are mandatory.

**Operation**

```text
base ← DEST;
index ← (SRC AND 31);
old ← Bit(base, index);
Bit(base, index) ← 0;
CF ← old;
OF ← 0;  SF ← 0;  PF ← 0;
(* ZF is unchanged; DEST receives the modified base *)
```

**Description**

`BTR` copies the old selected bit to `CF` and clears that bit in the
destination. A memory destination is modified as a dword at the effective
address. The index is reduced modulo 32 by keeping only its low five bits.
In `2E`, ModR/M `reg` is the index register; in `34 /2`, `reg` is the
fixed group extension.

**Flags Affected**

`CF` receives the old bit. `OF`, `SF`, and `PF` are cleared. `ZF` is
unchanged.

**Exceptions**

`#UD` for an illegal ModR/M extension or other reserved encoding. `#PF`
if a memory operand cannot be read or written.

## BTS — Bit Test and Set

| Opcode | Instruction | Description |
|:---|:---|:---|
| `2D` | `BTS r/m32, r32` | Copy selected bit to CF, then set it |
| `34 /1` | `BTS r/m32, imm8` | Copy selected bit to CF, then set it |

RX and ModR/M are mandatory.

**Operation**

```text
base ← DEST;
index ← (SRC AND 31);
old ← Bit(base, index);
Bit(base, index) ← 1;
CF ← old;
OF ← 0;  SF ← 0;  PF ← 0;
(* ZF is unchanged; DEST receives the modified base *)
```

**Description**

`BTS` copies the old selected bit to `CF` and sets that bit to one in the
destination. A memory destination is modified as a dword at the effective
address. In `2D`, ModR/M `reg` is the index register; in `34 /1`, `reg`
is the fixed group extension.

**Flags Affected**

`CF` receives the old bit. `OF`, `SF`, and `PF` are cleared. `ZF` is
unchanged.

**Exceptions**

`#UD` for an illegal ModR/M extension or other reserved encoding. `#PF`
if a memory operand cannot be read or written.
