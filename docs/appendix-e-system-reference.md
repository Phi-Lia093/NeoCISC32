# Appendix E — System Programming Reference Tables {#appendix-e}

This appendix is a compact reference for the privileged interface defined
in Volume 2. It does not replace the normative chapters.

## Control-register map

| Index | Register | Access | Notes |
|:---|:---|:---|:---|
| `00H`–`1FH` | `CPUID0`–`CPUID31` | R: any CPL; W: none | Read-only, all zero in v0.4.0 |
| `20H` | `CMS` | R/W: K only | Current machine status |
| `21H` | `TRAP_EIP` | R/W: K only | Saved return EIP |
| `22H` | `TRAP_CAUSE` | R: K only | Vector in bits 7:0; error code in bits 31:8 |
| `23H` | `PF_ADDR` | R: K only | Most recent `#PF` virtual address |
| `24H` | `TIMER_COUNT` | R/W: K only | Core timer counter |
| `25H` | `TIMER_COMPARE` | R/W: K only | Core timer compare |
| `26H` | `TIMER_CTRL_STATUS` | bit access: K only | Timer control/pending |
| `27H` | `PT_BASE` | R/W: K only | 4 KB-aligned root physical base in bits 31:12 |
| `10000H + 2v` | `INT_HANDLER(v)` | R/W: K only | Handler EIP, `v=0..255` |
| `10000H + 2v + 1` | `INT_ATTR(v)` | R/W: K only | Gate attributes |
| Other | reserved | — | `#UD` on access |

`LDCR crIndex,dst`: `crIndex` is `imm32`/`reg32`, `dst` is `reg32` only.
`STCR src,crIndex`: both operands are `imm32`/`reg32` only. Other tag
classes raise `#UD`. Unassigned index `#UD`; access privilege or whole
read-only register write `#GP`.

## CMS (20H)

| Bits | Field | Access |
|:---:|:---|:---|
| 1:0 | `CPL` | RO current CPL |
| 3:2 | `RET_CPL` | saved CPL, hardware-written |
| 4 | `GIE` | global interrupt enable |
| 5 | `PE` | paging enable |
| 10 | `SAVED_GIE` | GIE saved on trap, hardware-written |
| Other | reserved | read 0, ignore writes |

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
| 5–15 | reserved hardware exceptions |
| 16–255 | software `INT`, timer, external hardware interrupt sources |

Trap entry saves `TRAP_EIP`, `RET_CPL`, `SAVED_GIE`, and clears `GIE`. It
does not save or change `rSP`, EFLAGS, or GPRs. `IRET` restores EIP, CPL,
and GIE from `TRAP_EIP`, `RET_CPL`, and `SAVED_GIE`; it does not restore
EFLAGS or `rSP`.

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
`TLBINV` or `TLBINV va`; any write to `PT_BASE` or to `CMS` (even one that
leaves `PE` unchanged) invalidates all TLB entries.

## System opcode schemas

| Opcode | Instruction | Operands |
|:---:|:---|:---|
| `30H` | `LDCR crIndex,dst` | `crIndex`: imm32/reg32; `dst`: reg32 |
| `31H` | `STCR src,crIndex` | `src`: imm32/reg32; `crIndex`: imm32/reg32 |
| `32H` | `INT vector` | any readable source; low 8 bits are vector |
| `33H` | `IRET` | none |
| `34H` | `TLBINV` | none; all entries; K only |
| `35H` | `TLBINV va` | `va`: imm32/reg32; K only |

## Reset and initialization checklist

Reset: CPL=0; `GIE=0`, `PE=0`, `SAVED_GIE=0`, `RET_CPL=0`; CPUID fields
zero; trap registers, timer, and `PT_BASE` zero; all gates disabled.

Before enabling GIE or entering user mode:

1. install gates 0–4 (and any software/hardware vectors);
2. initialize kernel entry scratch, stack pointers used by the stub, and
   supervisor mappings for entry code and scratch;
3. build page tables, write `PT_BASE`, then set `CMS.PE=1`;
4. set timer compare/control and a 16–255 timer vector if used;
5. set `CMS.GIE=1` only when a complete entry context exists.

On trap entry, GIE has been cleared and the old GIE is in `SAVED_GIE`.
Kernel entry code must switch and save `rSP`, EFLAGS, GPRs, and any trap
state it needs before enabling nested delivery. On return, restore GPRs,
EFLAGS, and `rSP`, adjust saved context fields if needed, and execute `IRET`.
