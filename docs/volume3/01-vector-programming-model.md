# Vector Programming Model

Volume 3 defines the SIMD extension of NeoCISC32. It adds 32 vector
registers, integer and floating-point lane operations, vector masks, vector
control state, and the privileged support needed to save vector state lazily.
Volume 1 remains the base integer architecture and Volume 2 remains the
privileged environment; this volume extends both where noted.

## Vector register state

NeoCISC32 has 32 vector registers, `v0` through `v31`. Each register is 512
bits wide.

| Property | Value |
|:---|:---|
| Vector registers | `v0`–`v31` |
| Width of each register | 512 bits (64 bytes) |
| Vector data state | 2048 bytes |
| Vector subregisters | None |
| Implicit vector registers | None |

Every SIMD operation acts on complete 512-bit vectors. There are no
128-bit or 256-bit execution modes, no vector length register, and no
vector subregister aliases such as `v0L`.

The register index is a five-bit value. In the vector instruction domain the
same register-number bits that name `r0`–`r31` in the scalar domain name
`v0`–`v31`. The opcode determines the register file; a SIMD instruction never
takes a general-purpose register as a data operand.

## Lane types

A SIMD instruction has one element type. All lanes of the instruction use
that type. The lane count is fixed by the element width.

| Type | Code | Width | Lanes per 512-bit vector |
|:---|:---:|:---:|:---:|
| raw | `0` | 512-bit block | — |
| `int8` | `1` | 8 bits | 64 |
| `uint8` | `2` | 8 bits | 64 |
| `int16` | `3` | 16 bits | 32 |
| `uint16` | `4` | 16 bits | 32 |
| `int32` | `5` | 32 bits | 16 |
| `uint32` | `6` | 32 bits | 16 |
| `int64` | `7` | 64 bits | 8 |
| `uint64` | `8` | 64 bits | 8 |
| `fp32` | `9` | 32 bits | 16 |
| `fp64` | `10` | 64 bits | 8 |

Codes `11`–`15` are reserved.

`raw` is used by operations that move or manipulate a complete 512-bit block
without an element interpretation, such as a full-width vector load, store, or
move. Other operations specify the legal type codes in their entries.

Signed integers use two's-complement representation. Integer operations
that depend on signedness use the signed or unsigned type encoded by the
instruction. Bitwise operations and wrap-around arithmetic use the same
lane-width bits for both signedness classes.

Lane 0 occupies the least significant bits of a vector register: bits `0`–`7`
for `int8`/`uint8`, bits `0`–`31` for `int32`/`uint32`/`fp32`, and so on.
A full-width vector store writes lane bytes in little-endian order, starting
with lane 0 at the lowest memory address.

## No scalar floating-point unit

The architecture has no scalar floating-point unit:

- there are no scalar FP data registers;
- there are no scalar FP arithmetic instructions;
- there is no scalar FP status independent of `VFP_CSR`.

`fp32` and `fp64` operations exist only as SIMD lane operations. A
single-element floating-point calculation is a SIMD operation whose lanes are
converted or extracted through memory after the vector instruction.

## Register isolation and memory-only exchange

Vector data and scalar register data are separate.

### Permitted interactions

- GPRs may provide the base and index of a SIMD memory operand through the
  ordinary address descriptor. The scale and displacement are encoded
  descriptor fields, not GPR values.
- The existing `PRED cc` prefix may condition a complete SIMD instruction on
  EFLAGS. The predicate is evaluated before the SIMD instruction accesses any
  SIMD state.
- Immediate operands may provide lane numbers, comparison predicates,
  conversion controls, and shift counts.
- Kernel or user software may access `VFP_CSR` and `VMASK0`–`VMASK3` through
  `LDCR` and `STCR`. These are control registers, not vector data registers.
  Such accesses are subject to the `SIMD_EN` rule in [SIMD Privilege and Lazy
  Save](06-simd-privilege-and-lazy-save.md#simd-privilege-and-lazy-save).

### Forbidden interactions

- A GPR cannot be a data source or destination of a SIMD instruction.
- A GPR cannot provide a SIMD shift count.
- GPR data cannot be moved directly into a vector register, and vector data
  cannot be moved directly into a GPR.
- Vector data cannot be moved directly into EFLAGS, and EFLAGS cannot
  provide vector data.
- `LDCR`/`STCR` cannot address `v0`–`v31`.

Scalar and vector data exchange only through memory:

```text
scalar GPR ──store──▶ memory ──VLD──▶ vector register
vector register ──VST──▶ memory ──load──▶ scalar GPR
```

A scalar value can be placed in every lane of a vector by storing one element
in a 64-byte-aligned memory block and executing `VLDBCST`. A vector element
can be read by storing the complete vector, then issuing a scalar load from
the relevant lane address.

## VFP control and mask state

Vector floating-point control and status live in the user-accessible
`VFP_CSR` control register. Vector comparison results and mask selections live
in four 64-bit control registers, `VMASK0`–`VMASK3`. Their layouts and access
rules are defined in [Vector Encoding](02-vector-encoding.md#vector-encoding).
Their accesses are blocked when SIMD is disabled.

## State reset

At architectural reset:

- `v0`–`v31` are all zero;
- `CMS.SIMD_EN` is zero;
- `VFP_CSR` has round-to-nearest-even selected and all exception flags clear;
- `VMASK0`–`VMASK3` are zero.

The operating system is responsible for initializing saved vector memory and
for tracking ownership of the architectural vector state when it uses lazy
saving.

## Feature scope

Revision 1.0.0 defines:

- full-512-bit vector loads and stores with 64-byte alignment and no page
  crossing;
- broadcast loads from memory and in-register lane broadcast;
- integer arithmetic, logic, shifts, rotates, saturating arithmetic, low and
  high multiply, signed/unsigned divide and remainder, and lane comparisons;
- `fp32`/`fp64` add, subtract, multiply, divide, square root, FMA, min/max,
  sign operations, floating-point comparison, and conversions;
- integer/floating-point conversions with explicit destination type and
  half/group selection;
- four logical 64-bit mask registers, compare-to-mask operations, mask
  selection, mask logic, and lane selection;
- direct constant-load instructions for the nine constants listed in
  [Vector Floating-Point Operations](05-vector-floating-point-operations.md#vector-floating-point-operations);
- `CMS.SIMD_EN` and the hardware-only `#VC` exception for lazy state
  management.

General lane permutation, reductions, gather/scatter, masked vector loads and
stores, and vector integer multiply-accumulate are outside revision 1.0.0.
Their VOP values remain reserved.
