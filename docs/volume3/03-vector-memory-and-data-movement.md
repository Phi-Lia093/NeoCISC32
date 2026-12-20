# Vector Memory and Data Movement {#vector-memory-and-data-movement}

## Memory-access rules

A vector memory operand is encoded as the ordinary `mem32` tag (`60H`) and a
16-bit address descriptor. It denotes one 64-byte vector block:

```text
baseTerm = Bpresent ? baseRegister : (dispMode=11 ? EIP_next : 0)
EA = baseTerm + (Ipresent ? indexRegister*scale : 0) + displacement
     (mod 2^32)
```

The address descriptor has the ordinary scalar fields, including EIP-relative
`dispMode=11`. `scale` and `displacement` are encoded descriptor fields. Its
base and index registers are GPRs. Those GPRs supply address control only and
are not vector data operands.

Every SIMD memory access MUST satisfy both:

1. `EA` is a multiple of 64 (bits 5:0 are zero);
2. the 64-byte block `[EA, EA+63]` lies entirely within one page.

The address is checked after address arithmetic wraps modulo 2^32. Failure of
either rule raises `#GP` before any page-table translation. With the
architecture's 4 KB and 4 MB page sizes, a 64-byte-aligned 64-byte block
cannot cross a 4 KB page boundary; the page containment rule is nevertheless
normative for all page sizes and all vector memory forms.

If paging is enabled and the aligned address is not accessible, `#PF` is
reported. The exception is precise: on `#GP`, `#PF`, or `#VC` the complete
instruction has no vector, mask, GPR, EFLAGS, or data-memory effect. Page-walk
A/D metadata may already have been updated before a `#PF`, as in the base
architecture.

A SIMD memory access is an ordinary data access for paging permissions. It is
not an atomic 64-byte transaction. For a defined concurrency behavior, the
block access has byte-component granularity:

- `VLD` reads the 64 bytes as 64 independent byte reads in ascending address
  order;
- `VST` writes the 64 bytes as 64 independent byte writes in ascending
  address order;
- `VLDBCST` reads the bytes of its selected element in ascending address
  order and does not read the other bytes of the block.

Each byte component participates in the architecture's sequentially consistent
total order of ordinary byte accesses. Consequently, concurrent accesses may
observe a mixture of old and new bytes within one block. There is no 64-byte
atomicity guarantee. Paging and permission checks cover the complete block
before any component is accessed; the precision rules above apply to a fault.
There are no masked vector loads/stores, gather/scatter operations, or vector
memory destinations for arithmetic instructions in revision 1.0.0.

## Vector loads and stores

### `VLD` — Load 512-bit Vector

| VOP | Type | Syntax |
|:---:|:---|:---|
| `00H` | raw (`0`) | `VLD [mem],vD` |

The `mem32` operand is a vector memory block. On success all 64 bytes are
loaded into `vD` in little-endian lane order. `VLD` does not change EFLAGS,
`VFP_CSR`, or any mask.

On `#GP`, `#PF`, or `#VC`, `vD` is unchanged.

### `VST` — Store 512-bit Vector

| VOP | Type | Syntax |
|:---:|:---|:---|
| `01H` | raw (`0`) | `VST vS,[mem]` |

Writes all 512 bits of `vS` to the aligned vector memory block. It does not
change EFLAGS, `VFP_CSR`, or any mask. On `#GP`, `#PF`, or `#VC`, the
instruction has no vector, mask, GPR, EFLAGS, or data-memory effect.

### `VLDBCST` — Broadcast Element Load

| VOP | Type | Syntax |
|:---:|:---|:---|
| `02H` | integer or FP (`1`–`10`) | `VLDBCST [mem],vD` |

Reads one element of the `VEXT` type at the effective address and copies that
element to every lane of `vD`. Only the element at `EA` is read. The
64-byte-alignment and page-containment rules still apply to the vector block.

For example, `VEXT=5` (`int32`) reads a 32-bit value at `EA` and writes it to
all 16 lanes. The instruction does not change EFLAGS, `VFP_CSR`, or any mask.

## Vector data movement

### `VMOV` — Vector Move

| VOP | Type | Syntax |
|:---:|:---|:---|
| `03H` | raw (`0`) | `VMOV vS,vD` |

Copies all 512 bits from `vS` to `vD`. There is no byte/word subregister move
and no scalar-register form.

### `VBCAST` — Broadcast Lane

| VOP | Type | Syntax |
|:---:|:---|:---|
| `04H` | integer or FP (`1`–`10`) | `VBCAST imm8 lane,vS,vD` |

Copies lane number `lane` of `vS` to every lane of `vD`. The immediate is
encoded with the ordinary `imm8` tag and must satisfy:

```text
0 ≤ lane < laneCount(VEXT)
```

An out-of-range lane number raises `#UD`. All lane reads precede the writes to
`vD`.

### `VSEL` — Select Lanes with a Mask

| VOP | Type | Syntax |
|:---:|:---|:---|
| `05H` | integer or FP (`1`–`10`) | `VSEL mSelect,vTrue,vFalse,vD` |

`mSelect` is a `VMASK0`–`VMASK3` special operand. For every active lane `i`:

```text
if VMASK[mSelect][i] = 1 then vD[i] ← vTrue[i]
else                          vD[i] ← vFalse[i]
```

Bits of the mask above the active lane count are ignored. The source vectors
and destination may alias.

## Mask logical operations

`VMASK0`–`VMASK3` are control registers; the following vector-domain
operations operate on all 64 mask bits. They accept only `VEXT=0` (raw) and
special mask operands. They do not modify any vector register.

| VOP | Syntax | Effect |
|:---:|:---|:---|
| `1AH` | `VMASKAND mA,mB,mD` | `mD ← mA AND mB` |
| `1BH` | `VMASKOR mA,mB,mD` | `mD ← mA OR mB` |
| `1CH` | `VMASKXOR mA,mB,mD` | `mD ← mA XOR mB` |
| `1DH` | `VMASKNOT mA,mD` | `mD ← NOT mA` |

All mask operands are encoded as `C3H`–`C6H`. The same mask may be destination
and source. These operations read and write mask state and are therefore
gated by `CMS.SIMD_EN`; when disabled they raise `#VC`.

## Lane manipulation outside this revision

General cross-lane shuffles and arbitrary permutation networks are not part
of revision 1.0.0. The defined lane-changing operations are `VBCAST` (broadcast
one lane), `VSEL` (lane selection by a mask), and `VCVT` (type conversion and
group selection). Their remaining VOP values are reserved.
