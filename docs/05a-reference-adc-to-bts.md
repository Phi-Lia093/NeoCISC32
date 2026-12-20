## ADC — Add with Carry

| Opcode | Instruction | Description |
|:---|:---|:---|
| `00` | `ADC src1,src2,dst` | Add two operands and the old CF into dst |

`ADC` is byte-or-dword. `dst` selects the width; all non-immediate data
operands must match it. `imm8` is a short dword immediate when the width is
dword. The old `ADC dst,src` form is removed.

**Operation**

```text
a ← SRC1;  b ← SRC2;
(result, CF, PF, ZF, SF, OF) ← ADD_FLAGS(a, b, CF);
DST ← result;
```

**Description**

Adds the first source, the second source, and the old `CF` as one operation.
The carry input is implicit, not an operand. The source operands are
unchanged. If the destination is a byte register alias, only bits 7:0
change. The cross-instruction carry sequence uses `ADC` normally; no flags
other than those listed are changed.

**Flags Affected**

`CF`, `PF`, `ZF`, `SF`, and `OF` are written by `ADD_FLAGS` with the old
`CF` as carry-in. All other flags are unchanged.

**Exceptions**

`#UD` for an invalid encoding, width mismatch, or invalid operand role.
`#PF` if a required memory operand cannot be accessed.

## ADD — Add

| Opcode | Instruction | Description |
|:---|:---|:---|
| `01` | `ADD src1,src2,dst` | Add two operands into dst |

`ADD` is byte-or-dword; `dst` selects the width. All data operands match the
selected width. `imm8` is sign-extended when the operation is dword.

**Operation**

```text
(result, CF, PF, ZF, SF, OF) ← ADD_FLAGS(SRC1, SRC2, 0);
DST ← result;
```

**Description**

Adds the two source values modulo the selected operand width and writes the
result to `dst`. The sources can be registers, memory, immediates, or any
allowed combination subject to the two-memory limit. `ADD r5,r6,r5` is the
in-place form. The old two-operand forms are removed.

**Flags Affected**

`CF`, `PF`, `ZF`, `SF`, and `OF` are written by `ADD_FLAGS` with carry-in
zero. All other flags are unchanged.

**Exceptions**

`#UD` for an invalid encoding, width mismatch, or more than two memory
operand slots. `#PF` if a required memory access fails.

## AND — Logical AND

| Opcode | Instruction | Description |
|:---|:---|:---|
| `02` | `AND src1,src2,dst` | Bitwise AND of two operands into dst |

`AND` is byte-or-dword; `dst` selects the width. `imm8` is sign-extended
when the operation is dword.

**Operation**

```text
result ← SRC1 AND SRC2;
DST ← result;
CF ← 0;  OF ← 0;
SF ← SignBit(result);
ZF ← (result = 0);
PF ← EvenParity(LowByte(result));
```

**Description**

Performs a bitwise conjunction. Every source bit participates in the
corresponding result bit, and the sources are unchanged. The byte form writes
only bits 7:0 of a register destination. The old two-operand forms are
removed.

**Flags Affected**

`CF` and `OF` are cleared; `SF`, `ZF`, and `PF` are set from the result. All
other flags are unchanged.

**Exceptions**

`#UD` for an invalid encoding, width mismatch, or too many memory operands.
`#PF` if a required memory access fails.

## BSF — Bit Scan Forward

| Opcode | Instruction | Description |
|:---|:---|:---|
| `03` | `BSF src,dst` | Find the least significant set bit in a dword source |

`BSF` is dword-only: `src` must be a readable dword source and `dst` must be
`reg32` or `mem32`. A byte register or memory operand raises `#UD`.

**Operation**

```text
IF SRC = 0 THEN
    ZF ← 1;                      (* DST is not written *)
ELSE
    ZF ← 0;
    i ← 0;
    WHILE Bit(SRC, i) = 0 DO i ← i + 1; OD;
    DST ← i;                    (* 0 ≤ i ≤ 31 *)
FI;
(* CF, PF, SF, and OF are unchanged *)
```

**Description**

Scans from bit 0 toward bit 31 and writes the index of the first set bit.
If the source is zero, `ZF` is set and the destination is left unchanged. If
the destination is memory, it is not written in the zero-source case. The
source is not modified.

**Flags Affected**

`ZF` only. `CF`, `PF`, `SF`, and `OF` are unchanged.

**Exceptions**

`#UD` for a byte data operand, an invalid role/width, or a reserved encoding.
`#PF` if a required memory access fails.

## BSR — Bit Scan Reverse

| Opcode | Instruction | Description |
|:---|:---|:---|
| `04` | `BSR src,dst` | Find the most significant set bit in a dword source |

`BSR` is dword-only: `src` must be a readable dword source and `dst` must be
`reg32` or `mem32`. Byte data operands raise `#UD`.

**Operation**

```text
IF SRC = 0 THEN
    ZF ← 1;                      (* DST is not written *)
ELSE
    ZF ← 0;
    i ← 31;
    WHILE Bit(SRC, i) = 0 DO i ← i − 1; OD;
    DST ← i;                    (* 0 ≤ i ≤ 31 *)
FI;
(* CF, PF, SF, and OF are unchanged *)
```

**Description**

Scans from bit 31 toward bit 0 and writes the index of the first set bit.
If the source is zero, `ZF` is set and the destination is unchanged; a
memory destination is not written. The source is not modified.

**Flags Affected**

`ZF` only. `CF`, `PF`, `SF`, and `OF` are unchanged.

**Exceptions**

`#UD` for a byte data operand, an invalid role/width, or a reserved encoding.
`#PF` if a required memory access fails.

## BSWAP — Byte Swap

| Opcode | Instruction | Description |
|:---|:---|:---|
| `05` | `BSWAP src,dst` | Reverse the four bytes of a dword source |

`BSWAP` is dword-only and non-destructive. `src` may be any readable dword
source and `dst` must be `reg32` or `mem32`. Byte data operands raise `#UD`. The
old single-operand in-place form is removed.

**Operation**

```text
temp ← SRC;
DST[31:24] ← temp[7:0];
DST[23:16] ← temp[15:8];
DST[15:8]  ← temp[23:16];
DST[7:0]   ← temp[31:24];
```

**Description**

Reverses the four bytes of the dword source and writes the result to the
destination. `BSWAP r17,r18` does not alter `r17`; `BSWAP r17,r17` is the
explicit in-place form. There is no byte or memory-swap special case beyond
the general memory source/destination rules.

**Flags Affected**

None.

**Exceptions**

`#UD` for a byte data operand, an invalid encoding, or more than two memory
operands. `#PF` if a required memory access fails.

## BT — Bit Test

| Opcode | Instruction | Description |
|:---|:---|:---|
| `06` | `BT bitBase,bitIndex` | Copy the selected bit of a dword to CF |

`BT` is dword-only and produces only flags. `bitBase` is a readable dword
source; `bitIndex` is a width-neutral control value whose low five bits are
used. There is no result destination.

**Operation**

```text
base ← SRC1;
index ← SRC2 AND 31;
CF ← Bit(base, index);
OF ← 0;  SF ← 0;  PF ← 0;
(* ZF is unchanged; the base is unchanged *)
```

**Description**

Copies one selected bit of the dword base to `CF`. It does not modify the
base. `bitIndex` may be a register, memory, or immediate of any legal value
width; only its low five bits select the bit. A memory base is read once; an
index in memory is a separate memory operand and counts toward the two-slot
limit.

**Flags Affected**

`CF` receives the selected bit; `OF`, `SF`, and `PF` are cleared; `ZF` is
unchanged.

**Exceptions**

`#UD` for a byte base, invalid width/role, or more than two memory operands.
`#PF` if a required memory access fails.

## BTC — Bit Test and Complement

| Opcode | Instruction | Description |
|:---|:---|:---|
| `07` | `BTC bitBase,bitIndex,dst` | Test a bit, complement it, and store the modified dword |

`BTC` is dword-only and non-destructive. `bitBase` is a readable dword,
`bitIndex` is a width-neutral control value, and `dst` is `reg32` or `mem32`.
The old two-operand in-place form is removed.

**Operation**

```text
base ← SRC1;
index ← SRC2 AND 31;
old ← Bit(base, index);
modified ← base XOR (1 << index);
DST ← modified;
CF ← old;
OF ← 0;  SF ← 0;  PF ← 0;
(* ZF is unchanged *)
```

**Description**

Copies the old selected bit to `CF`, complements that bit, and writes the
modified dword to `dst`. `BTC r5,r6,r5` is the explicit in-place form. Byte
base/destination tags raise `#UD`.

**Flags Affected**

`CF` receives the old bit; `OF`, `SF`, and `PF` are cleared; `ZF` is
unchanged.

**Exceptions**

`#UD` for a byte data operand, invalid width/role, or more than two memory
operands. `#PF` if a required memory access fails.

## BTR — Bit Test and Reset

| Opcode | Instruction | Description |
|:---|:---|:---|
| `08` | `BTR bitBase,bitIndex,dst` | Test a bit, clear it, and store the modified dword |

`BTR` is dword-only and non-destructive. `bitBase` is readable dword,
`bitIndex` is a width-neutral control value, and `dst` is `reg32` or
`mem32`.

**Operation**

```text
base ← SRC1;
index ← SRC2 AND 31;
old ← Bit(base, index);
modified ← base AND NOT (1 << index);
DST ← modified;
CF ← old;
OF ← 0;  SF ← 0;  PF ← 0;
(* ZF is unchanged *)
```

**Description**

Copies the old bit to `CF`, clears that bit in the dword result, and writes
the result to `dst`. The source base is unchanged; `BTR r5,r6,r5` is the
in-place form.

**Flags Affected**

`CF` receives the old bit; `OF`, `SF`, and `PF` are cleared; `ZF` is
unchanged.

**Exceptions**

`#UD` for a byte data operand, invalid width/role, or more than two memory
operands. `#PF` if a required memory access fails.

## BTS — Bit Test and Set

| Opcode | Instruction | Description |
|:---|:---|:---|
| `09` | `BTS bitBase,bitIndex,dst` | Test a bit, set it, and store the modified dword |

`BTS` is dword-only and non-destructive. `bitBase` is readable dword,
`bitIndex` is a width-neutral control value, and `dst` is `reg32` or
`mem32`.

**Operation**

```text
base ← SRC1;
index ← SRC2 AND 31;
old ← Bit(base, index);
modified ← base OR (1 << index);
DST ← modified;
CF ← old;
OF ← 0;  SF ← 0;  PF ← 0;
(* ZF is unchanged *)
```

**Description**

Copies the old bit to `CF`, sets that bit in the dword result, and writes
the result to `dst`. The source base is unchanged; `BTS r5,r6,r5` is the
in-place form.

**Flags Affected**

`CF` receives the old bit; `OF`, `SF`, and `PF` are cleared; `ZF` is
unchanged.

**Exceptions**

`#UD` for a byte data operand, invalid width/role, or more than two memory
operands. `#PF` if a required memory access fails.
