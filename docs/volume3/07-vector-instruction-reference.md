# Vector Instruction Reference {#vector-instruction-reference}

Every instruction in this volume is encoded as:

```text
[PRED cc] C0H VOP VEXT operand-tags...
```

The type codes, register/memory tags, mask special operands, and validation
rules are in [Vector Encoding](02-vector-encoding.md#vector-encoding). The
semantics of each group are in the preceding chapters. This reference is the
complete VOP assignment for revision 1.0.0; every other VOP value is reserved
and raises `#UD`.

Type shorthand in the table:

- `raw`: type `0`;
- `int`: types `1`–`8`;
- `sint`: signed types `1`, `3`, `5`, `7`;
- `fp`: types `9`, `10`;
- `typed`: types `1`–`10`.

The `m` operands are special mask operands `VMASK0`–`VMASK3`. A vector memory
operand is the `mem32`-tagged 64-byte block from
[Vector Memory and Data Movement](03-vector-memory-and-data-movement.md#vector-memory-and-data-movement).

## Memory and data movement (`00H`–`0FH`)

| VOP | Mnemonic | Type | Syntax |
|:---:|:---|:---|:---|
| `00H` | `VLD` | raw | `VLD [mem],vD` |
| `01H` | `VST` | raw | `VST vS,[mem]` |
| `02H` | `VLDBCST` | typed | `VLDBCST [mem],vD` |
| `03H` | `VMOV` | raw | `VMOV vS,vD` |
| `04H` | `VBCAST` | typed | `VBCAST imm8 lane,vS,vD` |
| `05H` | `VSEL` | typed | `VSEL mSelect,vTrue,vFalse,vD` |

## Comparisons and masks (`10H`–`1FH`)

| VOP | Mnemonic | Type | Syntax |
|:---:|:---|:---|:---|
| `10H` | `VEQ` | int | `VEQ vS1,vS2,mD` |
| `11H` | `VNE` | int | `VNE vS1,vS2,mD` |
| `12H` | `VLT` | int | `VLT vS1,vS2,mD` |
| `13H` | `VLE` | int | `VLE vS1,vS2,mD` |
| `14H` | `VGT` | int | `VGT vS1,vS2,mD` |
| `15H` | `VGE` | int | `VGE vS1,vS2,mD` |
| `18H` | `VFCMP` | fp | `VFCMP imm8 pred,vS1,vS2,mD` |
| `1AH` | `VMASKAND` | raw | `VMASKAND mA,mB,mD` |
| `1BH` | `VMASKOR` | raw | `VMASKOR mA,mB,mD` |
| `1CH` | `VMASKXOR` | raw | `VMASKXOR mA,mB,mD` |
| `1DH` | `VMASKNOT` | raw | `VMASKNOT mA,mD` |

## Integer arithmetic and logic (`20H`–`2BH`)

| VOP | Mnemonic | Type | Syntax |
|:---:|:---|:---|:---|
| `20H` | `VADD` | int | `VADD vS1,vS2,vD` |
| `21H` | `VSUB` | int | `VSUB vS1,vS2,vD` |
| `22H` | `VADDSAT` | int | `VADDSAT vS1,vS2,vD` |
| `23H` | `VSUBSAT` | int | `VSUBSAT vS1,vS2,vD` |
| `24H` | `VNEG` | int | `VNEG vS,vD` |
| `25H` | `VABS` | sint | `VABS vS,vD` |
| `26H` | `VMIN` | int | `VMIN vS1,vS2,vD` |
| `27H` | `VMAX` | int | `VMAX vS1,vS2,vD` |
| `28H` | `VAND` | int | `VAND vS1,vS2,vD` |
| `29H` | `VOR` | int | `VOR vS1,vS2,vD` |
| `2AH` | `VXOR` | int | `VXOR vS1,vS2,vD` |
| `2BH` | `VNOT` | int | `VNOT vS,vD` |

## Shifts, rotates, multiply, divide (`2CH`–`34H`)

`count` is either a vector register `vCount` or an `imm8` control. It never
uses a GPR.

| VOP | Mnemonic | Type | Syntax |
|:---:|:---|:---|:---|
| `2CH` | `VSHL` | int | `VSHL vValue,count,vD` |
| `2DH` | `VSHR` | int | `VSHR vValue,count,vD` |
| `2EH` | `VSAR` | sint | `VSAR vValue,count,vD` |
| `2FH` | `VROTL` | int | `VROTL vValue,count,vD` |
| `30H` | `VROTR` | int | `VROTR vValue,count,vD` |
| `31H` | `VMULLO` | int | `VMULLO vS1,vS2,vD` |
| `32H` | `VMULHI` | int | `VMULHI vS1,vS2,vD` |
| `33H` | `VDIVQ` | int | `VDIVQ vDividend,vDivisor,vDst` |
| `34H` | `VDIVR` | int | `VDIVR vDividend,vDivisor,vDst` |

## Floating-point arithmetic (`40H`–`4AH`)

| VOP | Mnemonic | Type | Syntax |
|:---:|:---|:---|:---|
| `40H` | `VFADD` | fp | `VFADD vS1,vS2,vD` |
| `41H` | `VFSUB` | fp | `VFSUB vS1,vS2,vD` |
| `42H` | `VFMUL` | fp | `VFMUL vS1,vS2,vD` |
| `43H` | `VFDIV` | fp | `VFDIV vS1,vS2,vD` |
| `44H` | `VFSQRT` | fp | `VFSQRT vS,vD` |
| `45H` | `VFMIN` | fp | `VFMIN vS1,vS2,vD` |
| `46H` | `VFMAX` | fp | `VFMAX vS1,vS2,vD` |
| `47H` | `VFABS` | fp | `VFABS vS,vD` |
| `48H` | `VFNEG` | fp | `VFNEG vS,vD` |
| `49H` | `VFCOPYSIGN` | fp | `VFCOPYSIGN vMagnitude,vSign,vD` |
| `4AH` | `VFFMA` | fp | `VFFMA vA,vB,vC,vD` |

## Conversion (`50H`)

| VOP | Mnemonic | Type | Syntax |
|:---:|:---|:---|:---|
| `50H` | `VCVT` | typed source | `VCVT imm8 ctrl,vSrc,vDst` |

## Direct constants (`60H`–`68H`)

All constant instructions accept only `fp32` and `fp64` and write only `vD`.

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

## Type and exception summary

| Group | VEXT types | `#VC` when `SIMD_EN=0` | State changed |
|:---|:---|:---|:---|
| Memory and data movement | raw or typed | Yes | Vector registers or memory |
| Integer arithmetic and logic | int or sint | Yes | Vector destination |
| Shifts and rotates | int or sint | Yes | Vector destination |
| Integer multiply | int | Yes | Vector destination |
| Integer divide/remainder | int | Yes | Vector destination or `#DE` |
| Floating-point arithmetic | fp | Yes | Vector destination, `VFP_CSR` flags |
| Floating-point comparison | fp | Yes | Mask, `VFP_CSR` flags |
| Integer comparison | int | Yes | Mask |
| Mask logic | raw | Yes | Mask |
| Conversion | typed source | Yes | Vector destination, possibly `VFP_CSR` flags |
| Constants | fp | Yes | Vector destination only |

No SIMD instruction modifies EFLAGS. No SIMD instruction raises `#FP`.
Integer SIMD operations do not modify `VFP_CSR`. The only SIMD floating-point
trap source is not defined in this revision: floating-point exceptional
behavior is recorded only in `VFP_CSR`.
