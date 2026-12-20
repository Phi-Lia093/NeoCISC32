# Vector Integer Operations

Integer vector instructions operate independently on every active lane of one
or two source vectors and write the resulting lanes to one vector destination.
They do not modify EFLAGS or `VFP_CSR`. The `VEXT` type codes `1`–`8` select the
lane width and signedness:

```text
1 int8     2 uint8    3 int16    4 uint16
5 int32    6 uint32   7 int64    8 uint64
```

## Integer arithmetic and logic

| VOP | Mnemonic | Legal types | Syntax | Operation |
|:---:|:---|:---|:---|:---|
| `20H` | `VADD` | integer | `VADD vS1,vS2,vD` | `D[i] ← S1[i] + S2[i]` modulo lane width |
| `21H` | `VSUB` | integer | `VSUB vS1,vS2,vD` | `D[i] ← S1[i] − S2[i]` modulo lane width |
| `22H` | `VADDSAT` | integer | `VADDSAT vS1,vS2,vD` | signed or unsigned saturating addition |
| `23H` | `VSUBSAT` | integer | `VSUBSAT vS1,vS2,vD` | signed or unsigned saturating subtraction |
| `24H` | `VNEG` | integer | `VNEG vS,vD` | two's-complement negation modulo lane width |
| `25H` | `VABS` | signed integer | `VABS vS,vD` | absolute value; `abs(MIN_INT)=MIN_INT` |
| `26H` | `VMIN` | integer | `VMIN vS1,vS2,vD` | signed or unsigned minimum per lane |
| `27H` | `VMAX` | integer | `VMAX vS1,vS2,vD` | signed or unsigned maximum per lane |
| `28H` | `VAND` | integer | `VAND vS1,vS2,vD` | bitwise AND |
| `29H` | `VOR` | integer | `VOR vS1,vS2,vD` | bitwise OR |
| `2AH` | `VXOR` | integer | `VXOR vS1,vS2,vD` | bitwise exclusive OR |
| `2BH` | `VNOT` | integer | `VNOT vS,vD` | bitwise complement |

For `VADDSAT` and `VSUBSAT`, signed types saturate to
`[−2^(W−1), 2^(W−1)−1]`; unsigned types saturate to `[0, 2^W−1]`. Saturation
does not set any flag and does not raise an exception.

`VNEG` uses the same lane-width bits for signed and unsigned types. `VABS` is
defined only for signed type codes; an unsigned type code raises `#UD`.
Integer bitwise operations accept all integer type codes; their signedness
field does not affect the bit operation.

## Integer shifts and rotates

Shift and rotate instructions have this source order:

```text
VSHL vValue,count,vD
VSHR vValue,count,vD
VSAR vValue,count,vD
VROTL vValue,count,vD
VROTR vValue,count,vD
```

`count` may be:

- a vector register `vCount`, supplying one count per lane; or
- an `imm8` operand, supplying one count broadcast to all lanes.

For lane width `W`, only the low `log2(W)` count bits are used:

| `W` | Count mask |
|:---:|:---|
| 8 | `0…7` |
| 16 | `0…15` |
| 32 | `0…31` |
| 64 | `0…63` |

A count whose low bits are zero leaves the destination equal to the value
source. Count bits above `log2(W)` are ignored. Counts come from an `imm8`
control or a vector register; they never come from a GPR.

| VOP | Mnemonic | Legal types | Operation |
|:---:|:---|:---|:---|
| `2CH` | `VSHL` | integer | shift left, zero-fill; `D = value << count` modulo `W` |
| `2DH` | `VSHR` | integer | logical right shift, zero-fill |
| `2EH` | `VSAR` | signed integer only | arithmetic right shift, sign-fill |
| `2FH` | `VROTL` | integer | rotate left by count modulo `W` |
| `30H` | `VROTR` | integer | rotate right by count modulo `W` |

`VSHR` is always logical, including for signed type codes. `VSAR` requires a
signed integer type code and raises `#UD` for unsigned type codes. `VSHL`,
`VSHR`, `VROTL`, and `VROTR` accept both signed and unsigned integer types;
the signedness field does not change the bit operation.

## Integer comparisons

Each comparison writes a complete 64-bit mask to the destination mask
operand:

| VOP | Mnemonic | Syntax | Result bit `mD[i]` |
|:---:|:---|:---|:---|
| `10H` | `VEQ` | `VEQ vS1,vS2,mD` | `S1[i] = S2[i]` |
| `11H` | `VNE` | `VNE vS1,vS2,mD` | `S1[i] != S2[i]` |
| `12H` | `VLT` | `VLT vS1,vS2,mD` | signed/unsigned `S1[i] < S2[i]` |
| `13H` | `VLE` | `VLE vS1,vS2,mD` | signed/unsigned `S1[i] <= S2[i]` |
| `14H` | `VGT` | `VGT vS1,vS2,mD` | signed/unsigned `S1[i] > S2[i]` |
| `15H` | `VGE` | `VGE vS1,vS2,mD` | signed/unsigned `S1[i] >= S2[i]` |

The legal `VEXT` types are `1`–`8`. `VLT`, `VLE`, `VGT`, and `VGE` interpret
lanes according to their signed or unsigned type. `VEQ` and `VNE` compare
the lane bit patterns and accept either signedness for the same width.

`mD` is `VMASK0`–`VMASK3`. Bits for active lanes are set to 1 when the
condition is true and 0 when false. Bits above the active lane count are
cleared. Integer comparisons do not modify EFLAGS or `VFP_CSR`.

## Integer multiplication

| VOP | Mnemonic | Legal types | Syntax |
|:---:|:---|:---|:---|
| `31H` | `VMULLO` | integer | `VMULLO vS1,vS2,vD` |
| `32H` | `VMULHI` | integer | `VMULHI vS1,vS2,vD` |

For each lane, the instruction forms the full 2W-bit product of the two
sources. `VMULLO` writes the low W bits; `VMULHI` writes the high W bits.
Signed type codes perform signed multiplication; unsigned type codes perform
unsigned multiplication. A 64×64 product is formed at 128-bit precision for
the high-half extraction.

Neither instruction raises `#DE` or updates EFLAGS/`VFP_CSR`. There are no
integer multiply-accumulate instructions in revision 1.0.0.

## Integer division and remainder

| VOP | Mnemonic | Legal types | Syntax |
|:---:|:---|:---|:---|
| `33H` | `VDIVQ` | integer | `VDIVQ vDividend,vDivisor,vDst` |
| `34H` | `VDIVR` | integer | `VDIVR vDividend,vDivisor,vDst` |

The two instructions are separate operations:

- `VDIVQ` writes the quotient;
- `VDIVR` writes the remainder.

For every active lane of signed types, the quotient truncates toward zero and
the remainder has the sign of the dividend. For unsigned types, ordinary
unsigned division and remainder are used.

### Divide errors

A vector division error exists when:

- any lane has divisor zero (`reason=0`); or
- a signed `VDIVQ` lane is `MIN_INT / −1` (`reason=1`).

For signed `VDIVR`, `MIN_INT` divided by `−1` has remainder zero and is not
an error.

If one or more lanes have an error:

- the instruction raises `#DE` (vector 0);
- the complete destination vector is unchanged;
- no lane result is committed;
- if several lanes fail, the lowest-numbered failing lane is reported.

For a SIMD `#DE`, the high 24 bits of `TRAP_CAUSE` are:

```text
error = 0x800000 | (laneIndex << 2) | reason
TRAP_CAUSE = (error << 8) | 0
```

Thus `TRAP_CAUSE` bit 31 is 1, bits 15:10 hold the six-bit lane index, bits
9:8 hold the reason (`0` divide-by-zero, `1` signed quotient overflow), and
the remaining error bits are zero. Scalar `#DE` continues to use error code
zero. `VDIVR` never reports signed-overflow; it reports divide-by-zero only.
Vector division does not modify EFLAGS or `VFP_CSR`.

Conversion between integer widths and between integer and floating-point
types is defined in [Vector Floating-Point Operations](05-vector-floating-point-operations.md#vector-floating-point-operations).
