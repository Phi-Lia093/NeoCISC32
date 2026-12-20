# Vector Floating-Point Operations {#vector-floating-point-operations}

Silicon floating-point is SIMD-only. `fp32` and `fp64` implement IEEE 754-2019
binary32 and binary64. All lanes of one instruction use the same format. There
is no scalar floating-point register or scalar floating-point instruction.

Floating-point arithmetic uses `VFP_CSR.RND`. Floating-point exceptions never
trap: they OR their flags into `VFP_CSR.IE`, `ZE`, `OE`, `UE`, and `PE`.
Vector 4 `#FP` remains reserved and is not raised by this extension.

Subnormal inputs and results are supported. FTZ and DAZ are not part of the
architecture. Signed zero, infinities, quiet NaNs, and signaling NaNs follow
IEEE 754-2019.

## Floating-point arithmetic

| VOP | Mnemonic | Syntax | Operation |
|:---:|:---|:---|:---|
| `40H` | `VFADD` | `VFADD vS1,vS2,vD` | IEEE addition |
| `41H` | `VFSUB` | `VFSUB vS1,vS2,vD` | IEEE subtraction |
| `42H` | `VFMUL` | `VFMUL vS1,vS2,vD` | IEEE multiplication |
| `43H` | `VFDIV` | `VFDIV vS1,vS2,vD` | IEEE division |
| `44H` | `VFSQRT` | `VFSQRT vS,vD` | IEEE square root |
| `45H` | `VFMIN` | `VFMIN vS1,vS2,vD` | IEEE minimumNumber per lane |
| `46H` | `VFMAX` | `VFMAX vS1,vS2,vD` | IEEE maximumNumber per lane |
| `47H` | `VFABS` | `VFABS vS,vD` | clear sign bit |
| `48H` | `VFNEG` | `VFNEG vS,vD` | toggle sign bit |
| `49H` | `VFCOPYSIGN` | `VFCOPYSIGN vMagnitude,vSign,vD` | magnitude from first source, sign from second |
| `4AH` | `VFFMA` | `VFFMA vA,vB,vC,vD` | fused `A*B + C` with one rounding |

All eleven operations accept only `VEXT=9` (`fp32`) or `VEXT=10` (`fp64`).

`VFFMA` computes the exact product `A*B`, adds `C`, and rounds once to the
destination format. It does not first round the product. Its flags reflect the
single fused operation.

`VFMIN` and `VFMAX` implement IEEE 754-2019 `minimumNumber` and `maximumNumber`
semantics: a single NaN operand does not suppress a numeric operand; two NaN
operands produce a NaN; `−0` is ordered below `+0`; a signaling NaN raises
`IE`.

`VFABS`, `VFNEG`, and `VFCOPYSIGN` are bit-level sign operations. They do not
raise floating-point exceptions and preserve the operand payload bits other
than the sign bit.

If an arithmetic operation produces a NaN because of an invalid operation or a
NaN input, the result is the canonical quiet NaN for its format:

```text
fp32 canonical qNaN = 7FC00000H
fp64 canonical qNaN = 7FF8000000000000H
```

A signaling NaN input raises `IE` and produces the canonical quiet NaN.
Rounding of finite results sets `PE` when the rounded value differs from the
exact result, and sets `OE`, `UE`, or `PE` as required by IEEE 754-2019.

## Floating-point comparisons

`VFCMP` writes a mask rather than a vector register:

| VOP | Mnemonic | Syntax |
|:---:|:---|:---|
| `18H` | `VFCMP` | `VFCMP imm8 pred,vS1,vS2,mD` |

The `VEXT` type must be `fp32` or `fp64`. `mD` is one of the four `VMASK`
special operands. The immediate predicate uses bits 2:0; bits 7:3 must be
zero. Other predicate values are reserved and raise `#UD`.

These are quiet comparisons. A signaling NaN operand sets `IE`; a quiet NaN
operand does not.

| `pred` | Name | Condition for result bit `mD[i] = 1` |
|:---:|:---|:---|
| `0` | `EQ` | ordered and equal |
| `1` | `NEU` | unordered or not equal |
| `2` | `LT` | ordered and less than |
| `3` | `LE` | ordered and less than or equal |
| `4` | `GT` | ordered and greater than |
| `5` | `GE` | ordered and greater than or equal |
| `6` | `UNORD` | either operand is NaN |
| `7` | `ORD` | neither operand is NaN |

Bits above the active lane count are cleared in `mD`. `+0` and `−0` compare
equal. `VFCMP` does not modify EFLAGS and does not modify any vector register.

## Integer/floating-point conversion

`VCVT` is common to integer and floating-point types:

| VOP | Mnemonic | Syntax |
|:---:|:---|:---|
| `50H` | `VCVT` | `VCVT imm8 ctrl,vSrc,vDst` |

`VEXT[3:0]` gives the source type (codes `1`–`10`). The immediate `ctrl` is:

| Bits | Field | Meaning |
|:---:|:---|:---|
| 3:0 | `DSTTYPE` | destination type code `1`–`10` |
| 6:4 | `GROUP` | destination or source group number, `0`–`7` |
| 7 | reserved | Must be zero |

The source and destination widths determine how many lanes participate. Let:

```text
Ns = 512 / sourceWidth
Nd = 512 / destinationWidth
G  = max(Ns, Nd) / min(Ns, Nd)
```

Because all widths are powers of two, `G` is 1, 2, 4, or 8. The value of
`GROUP` must be less than `G`; otherwise the instruction raises `#UD`.

Lane mapping:

- If `Ns = Nd`, `GROUP` must be zero and destination lane `i` is produced
  from source lane `i`.
- If `Ns > Nd` (widening destination: fewer, wider lanes), destination lane
  `i` is produced from source lane `GROUP*Nd + i`.
- If `Ns < Nd` (narrowing destination: more, narrower lanes), destination
  lane `GROUP*Ns + i` receives the conversion of source lane `i`. All other
  destination lanes are zero.

This rule allows a wide or narrow conversion to select one of the groups of
lanes that fit in the source or destination register. Lanes not written by the
mapping are cleared to zero. Only the selected source lanes take part in the
conversion; unselected source lanes cannot set `VFP_CSR` flags, even when
they contain signaling NaNs.

Conversion semantics:

- integer to integer: when widening, sign-extend if the source type is signed
  and zero-extend if the source type is unsigned; destination signedness does
  not choose the extension. When narrowing, truncate to the low destination
  bits. Equal-width signed/unsigned conversion preserves the bit pattern;
- integer to floating-point: the exact integer value is rounded with
  `VFP_CSR.RND`; IEEE overflow and inexact conditions set `OE`/`PE`;
- floating-point to integer: round the value according to `VFP_CSR.RND`, then
  convert. A NaN, infinity, or a rounded value outside the destination
  integer range sets `IE` and produces zero in that destination lane. A
  representable result that is not exact sets `PE`;
- floating-point to floating-point: `fp32` and `fp64` conversions use
  `VFP_CSR.RND` and set IEEE flags.

`VCVT` raises no floating-point trap. Invalid destination type or `GROUP`
values raise `#UD`, and an access while `SIMD_EN=0` raises `#VC`.
Integer-to-integer conversions do not change `VFP_CSR`. Conversions involving
`fp32` or `fp64` update its flags. Source and destination may alias; all
source lanes are read before any destination lane is written.

## Direct constant loads

Nine instructions load mathematical constants without a memory access. Each
fills every lane of a vector register with the correctly rounded
round-to-nearest-even value for the selected format. They do not depend on
`VFP_CSR.RND`, do not set `VFP_CSR` flags, and do not access EFLAGS or memory.

The only legal `VEXT` types are `9` (`fp32`) and `10` (`fp64`). The only
operand is the destination vector register.

| VOP | Mnemonic | Constant | fp32 bits | fp64 bits |
|:---:|:---|:---|:---|:---|
| `60H` | `VPI` | π | `40490FDB` | `400921FB54442D18` |
| `61H` | `VHALFPI` | π/2 | `3FC90FDB` | `3FF921FB54442D18` |
| `62H` | `VQUARTERPI` | π/4 | `3F490FDB` | `3FE921FB54442D18` |
| `63H` | `V2PI` | 2π | `40C90FDB` | `401921FB54442D18` |
| `64H` | `VLN2` | ln 2 | `3F317218` | `3FE62E42FEFA39EF` |
| `65H` | `VLOG2E` | log2 e | `3FB8AA3B` | `3FF71547652B82FE` |
| `66H` | `VLOG10E` | log10 e | `3EDE5BD9` | `3FDBCB7B1526E50E` |
| `67H` | `VSQRT2` | √2 | `3FB504F3` | `3FF6A09E667F3BCD` |
| `68H` | `VE` | e | `402DF854` | `4005BF0A8B145769` |

These encodings are literals in the instruction, not values loaded from a
memory table. A vector constant is loaded directly into all lanes of `vD`.
