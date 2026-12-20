# Appendix E — System Programming Reference Tables {#appendix-e}

This appendix is a compact reference for the privileged interface defined
in Volume 2. It does not replace the normative chapters.

## Control-register map

| Index | Register | Access | Notes |
|:---|:---|:---|:---|
| `00H`–`1FH` | `CPUID0`–`CPUID31` | R: any CPL; W: none | Read-only zero fields |
| `20H` | `CMS` | R/W: K only | Current machine status |
| `21H` | `TRAP_EIP` | R/W: K only | Saved return EIP |
| `22H` | `TRAP_CAUSE` | R: K only | Vector in bits 7:0; error code in bits 31:8 |
| `23H` | `PF_ADDR` | R: K only | Most recent `#PF` virtual address |
| `24H` | `TIMER_COUNT` | R/W: K only | Core timer counter |
| `25H` | `TIMER_COMPARE` | R/W: K only | Core timer compare |
| `26H` | `TIMER_CTRL_STATUS` | bit access: K only | Timer control/pending |
| `27H` | `PT_BASE` | R/W: K only | 4 KB-aligned root physical base in bits 31:12 |
| `28H` | `DBG_CTRL` | R/W: all CPL | Debug control and breakpoint mask |
| `29H`–`37H` | `DBG_ADDR0`–`DBG_ADDR14` | R/W: all CPL | Breakpoint virtual addresses |
| `38H` | `DBG_STATUS` | R: all CPL | Most recent `#DB` cause; write `#GP` |
| `39H` | `VFP_CSR` | R/W: all CPL, SIMD enabled | Vector FP rounding/flags; `SIMD_EN=0` gives `#VC` |
| `3AH`–`41H` | `VMASK0_LO`–`VMASK3_HI` | R/W: all CPL, SIMD enabled | Four 64-bit mask registers; `SIMD_EN=0` gives `#VC` |
| `10000H + 2v` | `INT_HANDLER(v)` | R/W: K only | Handler EIP, `v=0..255` |
| `10000H + 2v + 1` | `INT_ATTR(v)` | R/W: K only | Gate attributes |
| Other | reserved | — | `#UD` on access |

`LDCR crIndex,dst`: `crIndex` is `imm32`/`reg32`, `dst` is `reg32` only.
`STCR src,crIndex`: both operands are `imm32`/`reg32` only. Other tag
classes raise `#UD`. Unassigned index `#UD`; access privilege or whole
read-only register write `#GP`. An actual access to `VFP_CSR` or a mask
register while `SIMD_EN=0` raises `#VC`; a false predicate suppresses it.

## CMS (20H)

| Bits | Field | Access |
|:---:|:---|:---|
| 1:0 | `CPL` | RO current CPL |
| 3:2 | `RET_CPL` | saved CPL, hardware-written |
| 4 | `GIE` | global interrupt enable |
| 5 | `PE` | paging enable |
| 10 | `SAVED_GIE` | GIE saved on trap, hardware-written |
| 11 | `DBG_EN` | Kernel-only master enable for CPL 3 debug |
| 12 | `SIMD_EN` | Kernel-only master enable for SIMD and vector state |
| Other | reserved | read 0, ignore writes |

A write to CMS invalidates the TLB only when the value of `PE` changes. A
write to `PT_BASE` always invalidates the full TLB. Volume 3 defines
`SIMD_EN`, `#VC`, and lazy vector-state saving.

## Gates and vectors

`INT_ATTR(v)`:

| Bits | Field |
|:---:|:---|
| 0 | `ENABLE` |
| 2:1 | `DPL` for software `INT` |
| 4:3 | `TARGET_CPL` |
| 31:5 | reserved |

| Vector | Event |
|:---:|:---|
| 0 | `#DE` |
| 1 | `#UD` |
| 2 | `#GP` |
| 3 | `#PF` |
| 4 | `#FP` reserved (no current producer) |
| 5 | `#DB` debug exception |
| 6 | `#VC` hardware-generated SIMD-disabled exception |
| 7–15 | reserved hardware exceptions |
| 16–255 | software `INT`, timer, external hardware interrupt sources |

Trap entry saves `TRAP_EIP`, `RET_CPL`, `SAVED_GIE`, and clears `GIE`. It
does not save or change `rSP`, EFLAGS, GPRs, vector registers, masks, or
`VFP_CSR`. `IRET` restores EIP, CPL, and GIE from `TRAP_EIP`, `RET_CPL`, and
`SAVED_GIE`; it does not restore EFLAGS, `rSP`, or `SIMD_EN`. Software `INT 6`
raises `#GP` and never produces `#VC`.

## SIMD (Volume 3)

- `v0`–`v31`: 32 × 512-bit vector registers, 2048 bytes total.
- `VFP_CSR` (`39H`): bits 1:0 `RND`; bit 3 `IE`, bit 4 `ZE`, bit 5 `OE`,
  bit 6 `UE`, bit 7 `PE`; other bits reserved. Floating-point exceptions are
  flags only; `#FP` stays reserved.
- `VMASK0`–`VMASK3`: four 64-bit masks, each a low/high pair at
  `3AH`–`41H`.
- `CMS.SIMD_EN=0`: every valid SIMD state read/write raises `#VC`, including
  `LDCR`/`STCR` access to `VFP_CSR` and masks. A false predicate is a NOP;
  invalid vector encoding still raises `#UD` first.
- SIMD memory operands are 64-byte-aligned and must not cross a page;
  otherwise `#GP` before paging. Vector memory accesses are not atomic.
- The SIMD instruction domain begins with `C0H`, followed by VOP and VEXT.
  In that domain `reg32` tags name `v` registers, `mem32` names a 64-byte
  block, and special tags `C3H`–`C6H` name the masks.
- The four logical masks are usable by compare, select, and mask-logic
  operations. General shuffles and gather/scatter are outside revision
  1.0.0.
- The nine direct constants are `VPI`, `VHALFPI`, `VQUARTERPI`, `V2PI`,
  `VLN2`, `VLOG2E`, `VLOG10E`, `VSQRT2`, and `VE` at VOPs `60H`–`68H`.
- The 59 vector VOP assignments and their semantics are in Volume 3.

## Debug support (28H–38H)

`CMS.DBG_EN` (bit 11) is Kernel-only. When zero, single-step and hardware
breakpoints are disabled but debug registers retain user-written values;
`BP` and `INT 5` remain gate-governed software traps. Debug events are
active only at CPL 3.

`DBG_CTRL`: bit 0 `STEP`; bits 15:11 = `R4..R0` for `DBG_ADDR0`–`4`
(read); bits 10:6 = `W4..W0` for `DBG_ADDR5`–`9` (write); bits 5:1 =
`X4..X0` for `DBG_ADDR10`–`14` (execute). The field from bit 15 to bit 1 is
`RRRRRWWWWWXXXXX`. `DBG_ADDRn` holds a virtual address. A data breakpoint
matches any accessed byte at that address; execute breakpoints compare the
instruction's first byte. `DBG_STATUS` has the same bit layout: bit 0
`STEP_HIT`, bit 15:1 hit map. It is read-only and is overwritten by each
`#DB`; `BP`/`INT 5` write zero.

`#DB` uses vector 5 and error code 0. Hardware debug events do not clear
`STEP`. `DBG_CTRL`, `DBG_ADDRn`, and `DBG_STATUS` are documented in Volume 2,
[Debug Support](volume2/05-debug-support.md#debug-support).

## TRAP_CAUSE (22H)

- bits 7:0: vector;
- bits 31:8: error code, zero unless listed below.

| `TRAP_CAUSE` bit | `#PF` error |
|:---:|:---|
| 8 | P: 0 not-present/invalid, 1 protection |
| 9 | W: write access |
| 10 | U: CPL3 access |
| 11 | X: instruction fetch |
| 12 | RSVD: reserved/invalid entry format |
| 31:13 | zero |

For a SIMD integer division `#DE`, `TRAP_CAUSE[31:8]` instead carries:
bit 31 = 1; bits 15:10 = lowest failing lane; bits 9:8 = reason (`00`
divide-by-zero, `01` signed quotient overflow); other bits zero. Scalar
`#DE` and all other ordinary exceptions report zero unless separately
defined.

## Core timer (24H–26H)

`TIMER_CTRL_STATUS`:

| Bit | Field | Access |
|:---:|:---|:---|
| 0 | `ENABLE` | RW |
| 1 | `PERIODIC` | RW |
| 2 | `IRQ_ENABLE` | RW |
| 15:8 | `VECTOR` | RW; must be 16–255 when IRQ_ENABLE=1 |
| 31 | `PENDING` | RO / write-1-to-clear |

On a compare match: set PENDING; one-shot clears ENABLE; periodic resets
COUNT. Delivery clears PENDING. Hardware interrupt delivery requires GIE,
gate ENABLE, and TargetCPL ≤ current CPL; pending eligible sources choose the
lowest vector.

## Paging entries

`PT_BASE` bits 31:12 root physical base. Virtual address bits:
`10-bit PDE index | 10-bit PTE index | 12-bit offset`.

| Bit | Name | Meaning |
|:---:|:---|:---|
| 0 | V | valid |
| 1 | R | readable |
| 2 | W | writable |
| 3 | X | executable |
| 4 | U | CPL3 accessible when 1 |
| 5 | A | accessed, hardware set |
| 6 | D | dirty, hardware set on writes |
| 7 | PS | PDE only: 4 MB large page |
| 11:8 | software | hardware ignored |
| 31:12 | physical | next table/page base; large page uses 31:22 |

For 4 KB pages, effective R/W/X/U is AND of PDE and PTE. For 4 MB pages,
only the PDE applies. Lacking R/W/X/U for the access type/CPL causes `#PF`.
Reserved/misaligned entries also cause `#PF`. Update page tables then execute
`TLBINV` or `TLBINV va`; any write to `PT_BASE` or a CMS write that changes
`PE` invalidates all TLB entries. A CMS write that leaves `PE` unchanged
does not invalidate the TLB.

## System opcode schemas

| Opcode | Instruction | Operands |
|:---:|:---|:---|
| `30H` | `LDCR crIndex,dst` | `crIndex`: imm32/reg32; `dst`: reg32 |
| `31H` | `STCR src,crIndex` | `src`: imm32/reg32; `crIndex`: imm32/reg32 |
| `32H` | `INT vector` | any readable source; low 8 bits are vector; vector 6 raises `#GP` |
| `33H` | `IRET` | none |
| `34H` | `TLBINV` | none; all entries; K only |
| `35H` | `TLBINV va` | `va`: imm32/reg32; K only |
| `E0H` | `BP` | none; software vector 5; not gated by `CMS.DBG_EN` |

## Reset and initialization checklist

Reset: CPL=0; `GIE=0`, `PE=0`, `SAVED_GIE=0`, `RET_CPL=0`, `DBG_EN=0`,
`SIMD_EN=0`; CPUID fields zero; trap registers, timer, `PT_BASE`, `DBG_CTRL`,
`DBG_ADDR0`–`DBG_ADDR14`, and `DBG_STATUS` zero; `v0`–`v31`, mask registers,
and `VFP_CSR` flags zero, with `VFP_CSR.RND` round-to-nearest-even; all gates
disabled.

Before enabling GIE or entering user mode:

1. install gates 0–6 (and any software/hardware vectors), including gate 5
   before enabling debug and gate 6 before enabling SIMD or clearing
   `CMS.SIMD_EN`;
2. initialize kernel entry scratch, stack pointers used by the stub, and
   supervisor mappings for entry code and scratch;
3. build page tables, write `PT_BASE`, then set `CMS.PE=1`;
4. initialize any vector save areas and lazy-save owner tracking if SIMD is
   used;
5. set timer compare/control and a 16–255 timer vector if used;
6. configure `CMS.DBG_EN=1` only after gate 5 and a handler are ready;
7. enable SIMD only after gate 6 and the vector state protocol are ready;
8. set `CMS.GIE=1` only when a complete entry context exists.

On trap entry, GIE has been cleared and the old GIE is in `SAVED_GIE`.
Kernel entry code must switch and save `rSP`, EFLAGS, GPRs, and any trap
state it needs before enabling nested delivery. On return, restore GPRs,
EFLAGS, and `rSP`, adjust saved context fields if needed, and execute `IRET`.
