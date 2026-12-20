# Vector Encoding {#vector-encoding}

## Vector instruction format

A SIMD instruction begins with the vector escape byte `C0H`, followed by a
vector opcode byte and a vector extension byte:

```text
C0H    VOP    VEXT    operand tags...
```

- `C0H` is the primary opcode byte that introduces the vector instruction
  domain. It is not a complete instruction by itself.
- `VOP` is the eight-bit vector operation code. Its assignments are in
  [Vector Instruction Reference](07-vector-instruction-reference.md#vector-instruction-reference).
- `VEXT` carries the element type. The low four bits are the type code from
  [Vector Programming Model](01-vector-programming-model.md#lane-types); bits
  7:4 are reserved and MUST be zero.
- Operand tags follow the three-byte header in the schema-defined order.

An optional existing predicate prefix may precede `C0H`. The predicate applies
to the complete SIMD instruction. No other prefix may be added.

The maximum vector instruction length is 12 bytes, including a predicate
prefix. `VLD`, `VST`, and `VLDBCST` with a `disp32` operand are 11 bytes
without a prefix and 12 bytes with a prefix. No defined vector operation
exceeds that limit.

The vector escape and its instruction are decoded as one instruction. A
reserved `VOP`, a reserved `VEXT` type code, a nonzero reserved bit in `VEXT`,
or an operand tag not allowed by the vector schema raises `#UD`.

## Register and memory operands

In the vector instruction domain the ordinary operand tag bit patterns select
the following register classes:

| Tag pattern | Scalar-domain meaning | Vector-domain meaning |
|:---|:---|:---|
| `001rrrrr` (`20H`–`3FH`) | `rN` GPR32 | `vN` vector register |
| `01100000` (`60H`) | `mem32` dword memory operand | 64-byte vector memory block |
| `11000011` (`C3H`) | reserved special operand | `VMASK0` mask source/destination |
| `11000100` (`C4H`) | reserved special operand | `VMASK1` mask source/destination |
| `11000101` (`C5H`) | reserved special operand | `VMASK2` mask source/destination |
| `11000110` (`C6H`) | reserved special operand | `VMASK3` mask source/destination |

For example, `21H` names `v1` in a vector instruction and `r1` in a scalar
instruction. The opcode's domain resolves the name; no instruction interprets
the same operand as either a scalar or a vector register at run time.

Vector register operands use the existing register-tag byte layout. There are
no vector byte aliases: `reg8` tags (`00H`–`1FH`) and `mem8` tags (`40H`) are
invalid in vector instructions.

A vector memory operand uses the existing `mem32` tag followed by the existing
16-bit address descriptor and optional displacement. In the vector domain that
tag denotes the 64-byte vector block described in
[Vector Memory and Data Movement](03-vector-memory-and-data-movement.md#vector-memory-and-data-movement).
The address descriptor's `base` and `index` fields still select GPRs
`r0`–`r31`; those GPRs provide addressing control only. Scale and
displacement are descriptor values.

Special operand tags other than `C3H`–`C6H`, the `EA` and `REL32` tags, and
ordinary `EFLAGS` operands are invalid in vector instructions. `mem8` is also
invalid. The `imm8` tag may be used only where a vector operation explicitly
takes an immediate control operand. No current vector operation takes an
`imm32` operand.

## Type field

The low four bits of `VEXT` contain the type code defined in
[Vector Programming Model](01-vector-programming-model.md#lane-types):

```text
0000 raw       0001 int8    0010 uint8    0011 int16   0100 uint16
0101 int32     0110 uint32  0111 int64    1000 uint64  1001 fp32
1010 fp64      1011–1111 reserved
```

The opcode schema specifies which type codes are legal. For example, an
integer arithmetic VOP accepts only codes `1`–`8`, a floating-point arithmetic
VOP accepts only `9`–`10`, and a raw move accepts only `0`. An incorrect type
code raises `#UD`.

## Operand order and source-first rule

Most operations use source-first order and put the destination last:

```text
VADD vSrc1,vSrc2,vDst
VFADD vSrc1,vSrc2,vDst
VFFMA vA,vB,vC,vDst
```

A compare writes a mask destination encoded by a `VMASK` special tag:

```text
VEQ vSrc1,vSrc2,VMASK0
```

A select names its mask source and two vector sources first:

```text
VSEL VMASK0,vTrue,vFalse,vDst
```

The exact operand order is part of each reference entry. All source operands
are read before the destination is written. A destination may also be a
source operand; the operation then uses the old value and writes the new
value once.

## Vector control registers

The vector control registers continue the existing control-register file:

| Index | Register | Access |
|:---|:---|:---|
| `39H` | `VFP_CSR` | R/W at all CPL when SIMD is enabled |
| `3AH` | `VMASK0_LO` | R/W at all CPL when SIMD is enabled |
| `3BH` | `VMASK0_HI` | R/W at all CPL when SIMD is enabled |
| `3CH` | `VMASK1_LO` | R/W at all CPL when SIMD is enabled |
| `3DH` | `VMASK1_HI` | R/W at all CPL when SIMD is enabled |
| `3EH` | `VMASK2_LO` | R/W at all CPL when SIMD is enabled |
| `3FH` | `VMASK2_HI` | R/W at all CPL when SIMD is enabled |
| `40H` | `VMASK3_LO` | R/W at all CPL when SIMD is enabled |
| `41H` | `VMASK3_HI` | R/W at all CPL when SIMD is enabled |

These registers are accessible with the existing `LDCR`/`STCR` instructions.
When `CMS.SIMD_EN=0`, an actual `LDCR`/`STCR` access to any of these registers
raises `#VC` rather than accessing the register. A false predicate suppresses
that access and its `#VC`. Vector registers `v0`–`v31` are not control
registers and cannot be named by `LDCR`/`STCR`.

### `VFP_CSR` (39H)

`VFP_CSR` is a 32-bit read/write control/status register:

| Bits | Field | Meaning |
|:---:|:---|:---|
| 1:0 | `RND` | `00` round-to-nearest-even; `01` round-toward-zero; `10` round-toward-positive; `11` round-toward-negative |
| 2 | reserved | Read zero; writes ignored |
| 3 | `IE` | Invalid-operation flag, sticky |
| 4 | `ZE` | Division-by-zero flag, sticky |
| 5 | `OE` | Overflow flag, sticky |
| 6 | `UE` | Underflow flag, sticky |
| 7 | `PE` | Inexact-result flag, sticky |
| 31:8 | reserved | Read zero; writes ignored |

Reset value: `RND=00`, all flags zero.

The flag bits are read/write control bits. Hardware sets a flag by ORing it
into the register when an enabled floating-point operation produces that IEEE
exception. Software may clear flags by writing zero, or set/clear rounding and
flag fields together with `STCR`. The rounding mode applies to the next
floating-point operation or floating-point conversion. `VFP_CSR` has no
floating-point trap enables.

### Logical mask registers

`VMASK0`–`VMASK3` are four 64-bit logical mask registers. Each is represented
by a low and high 32-bit control register:

```text
VMASKk[31:0]  = VMASKk_LO
VMASKk[63:32] = VMASKk_HI
```

Bit `i` of `VMASKk` corresponds to lane `i`:

- for `int8`/`uint8`, bits 0–63 are used;
- for `int16`/`uint16`, bits 0–31 are used;
- for `int32`/`uint32`/`fp32`, bits 0–15 are used;
- for `int64`/`uint64`/`fp64`, bits 0–7 are used.

A comparison writes a complete 64-bit mask: result bits are the comparison
results for the active lanes and all bits above the active lane count are
cleared to zero. A mask-consuming vector instruction reads only the bits
corresponding to its active lanes. Mask-logical instructions operate on all
64 bits.

The mask registers reset to zero. They are user-accessible control state and
are saved/restored by the operating system with `LDCR`/`STCR` as part of the
vector context. When `SIMD_EN=0`, both reading and writing these registers
raise `#VC`.

## Reservation and validation

The following vector encodings are reserved and raise `#UD`:

- any `VOP` not assigned in
  [Vector Instruction Reference](07-vector-instruction-reference.md#vector-instruction-reference);
- `VEXT[7:4] != 0`;
- a type code not permitted for that `VOP`;
- a register, memory, mask, or immediate operand tag not permitted for that
  position;
- a mask tag used where the schema does not accept a mask;
- a non-mask special tag in a vector instruction;
- an immediate control value outside the range accepted by the instruction;
- an invalid vector address descriptor.

Decode validation is performed before the predicate and before the
`SIMD_EN` check. A false predicate suppresses the complete vector operation,
including `#VC` and any data-dependent exception, but does not suppress `#UD`.

## Worked vector encodings

Spaces separate bytes and are not part of the encoding.

| Assembly syntax | Encoding | Meaning |
|:---|:---|:---|
| `VADD v1,v2,v3` (int32) | `C0 20 05 21 22 23` | Opcode `20H`, type `05H` (`int32`), three vector tags |
| `VEQ v1,v2,VMASK0` (int32) | `C0 10 05 21 22 C3` | Compare produces mask 0; `C3H` is the `VMASK0` special tag |
| `VSEL VMASK0,v1,v2,v3` (int32) | `C0 05 05 C3 21 22 23` | Select lanes from `v1` when mask bit is 1, otherwise `v2` |
| `VDIVQ v1,v2,v3` (uint32) | `C0 33 06 21 22 23` | Type `06H` (`uint32`) |
| `VPI v1` (fp32) | `C0 60 09 21` | Load π into all fp32 lanes |
| `VCVT 09H,v1,v2` | `C0 50 05 80 09 21 22` | Convert source type `int32` (`05H`) to destination `fp32` (`09H`), group 0 |
| `VMASKAND VMASK0,VMASK1,VMASK2` | `C0 1A 00 C3 C4 C5` | Type `0` raw; destination mask `VMASK2` |
