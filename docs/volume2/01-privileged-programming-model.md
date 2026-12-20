# Privileged Programming Model

Volume 2 defines the privileged programming interface of NeoCISC32. It
specifies control registers, traps and gates, paging, a core-local timer,
and CPL 3 debug support. The operand format, EFLAGS layout, and
architecturally visible registers are those of Volume 1; the shared
technical appendices are in the separate Appendix. Volume 3 extends this
interface with SIMD state, vector control registers, and `#VC`.

## Privilege levels

NeoCISC32 has four privilege levels:

| CPL | Name | Role |
|:---:|:---|:---|
| 0 | Kernel | Operating-system kernel and privileged control |
| 1 | Supervisor | Reserved for supervisor software |
| 2 | Supervisor | Reserved for supervisor software |
| 3 | User | User applications |

A larger CPL number means less privilege. A transition to a smaller CPL is a
transition to a more privileged level.

- Base integer instructions are available at every CPL, subject to page
  permissions and the checks on privileged system instructions.
- Rings 1 and 2 are supervisor levels. They may run gates configured with
  `TARGET_CPL` 1 or 2 and may access supervisor-only (`U=0`) pages.
- **System configuration and trap control registers are Kernel-only
  (CPL 0).** CPL 1–3 cannot access them except for the read-only CPUID
  fields and the user-accessible control registers described below. The
  debug control, breakpoint-address, and status registers are the
  user-accessible exception defined in [Debug Support](05-debug-support.md#debug-support).
  `VFP_CSR` and the vector mask registers are user-accessible when
  `CMS.SIMD_EN=1`; Volume 3 defines their access and `#VC` behavior.
- Hardware debug mechanisms (single-step and hardware breakpoints) are
  active only at CPL 3. CPL 0–2 never generate a debug event from them.
- Some system instructions are themselves allowed at any CPL but consult gate
  permissions or the saved privilege state. `INT` and `IRET` are the normal
  privilege-transition instructions.
- Paging uses a single `U` bit per entry. CPL 0–2 are supervisor accesses;
  CPL 3 is a user access and requires `U=1` at every present level.

Future system software may choose not to use rings 1 and 2. They remain
part of the privilege model and may be used as gate targets by an
implementation or supervisor-defined environment.

## Machine state

In addition to the Volume 1 state, the privileged state includes:

- the current privilege level (`CPL`);
- the global interrupt enable (`GIE`);
- the saved privilege level for a trap (`RET_CPL`);
- the saved old GIE (`SAVED_GIE`);
- the paging enable (`PE`);
- the control-register file described below.

`EIP`, `r2/rSP`, EFLAGS, and the 32 general registers are the same registers
defined in Volume 1. Trap entry does not save or modify `rSP`, EFLAGS, or
the general registers; the operating system saves and restores them.

## Control-register file

The control-register file is an implicit array of 32-bit registers, separate
from the general registers, EFLAGS, and memory. A control-register index is
a full 32-bit value. The indices listed in this chapter and in Volume 3 are
assigned; all other indices are reserved.

Control registers are accessed with `LDCR` and `STCR`. The control-register
index and data operands use the uniform operand tag format, but their legal
tag classes are restricted:

| Instruction | Operand | Legal operands |
|:---|:---|:---|
| `LDCR crIndex,dst` | `crIndex` | `imm32` or `reg32` |
|  | `dst` | `reg32` only |
| `STCR src,crIndex` | `src` | `imm32` or `reg32` |
|  | `crIndex` | `imm32` or `reg32` |

- `LDCR` never writes memory; `STCR` never reads memory.
- `imm8`, `reg8`, `mem8`, `mem32`, `EA`, and other tag classes raise
  `#UD` in these positions. The short `imm8` convention is not available for
  a control-register index or a `STCR` source.
- Both instructions are source-first: `LDCR crIndex,dst` reads the selected
  control register into `dst`; `STCR src,crIndex` writes `src` to the selected
  control register.
- If an index register and the data register are the same register, the
  index/source values are read before any destination is written.
- These instructions do not modify EFLAGS.
- `LDCR` and `STCR` are not privileged opcodes. Access permission is a
  property of the selected control register, so a user-mode `LDCR` of a
  CPUID field is legal while a user-mode `LDCR` of `CMS` raises `#GP`.
- A predicate prefix is allowed. A false predicate suppresses the control
  register access and any register-sourced index or permission error. An
  invalid operand tag, or an unassigned index encoded as `imm32`, is a decode
  error and still raises `#UD`.

Access rules:

| Condition | Result |
|:---|:---|
| Operand tag not permitted for the position | `#UD` |
| Index is not an assigned control register | `#UD` |
| Assigned register, CPL below its required privilege | `#GP` |
| Actual access to `VFP_CSR` or a vector mask register while `SIMD_EN=0` | `#VC` |
| Writing a read-only register or a read-only whole register | `#GP` |
| Reserved bits inside a writable register | read zero; writes ignored unless stated otherwise |

An index supplied as `imm32` is checked during decode: its unassigned value
always raises `#UD`, even under a false predicate. An index supplied as
`reg32` is examined only when the instruction executes; under a false
predicate that access, its unassigned-index `#UD`, and its privilege `#GP`
are suppressed.

## Control-register index map

| Index | Name | Access | Purpose |
|:---|:---|:---|:---|
| `00000000H`–`0000001FH` | `CPUID0`–`CPUID31` | R: all CPL; W: none | 32 read-only identification fields; currently all zero |
| `00000020H` | `CMS` | R/W: K only | Current machine status |
| `00000021H` | `TRAP_EIP` | R/W: K only | Saved return EIP for the current trap |
| `00000022H` | `TRAP_CAUSE` | R: K only | Current vector and exception error code |
| `00000023H` | `PF_ADDR` | R: K only | Most recent page-fault virtual address |
| `00000024H` | `TIMER_COUNT` | R/W: K only | Core timer counter |
| `00000025H` | `TIMER_COMPARE` | R/W: K only | Core timer compare value |
| `00000026H` | `TIMER_CTRL_STATUS` | bitwise access; K only | Timer control and pending status |
| `00000027H` | `PT_BASE` | R/W: K only | Page-table root physical base |
| `00000028H` | `DBG_CTRL` | R/W: all CPL | Debug control and breakpoint enable mask |
| `00000029H`–`00000037H` | `DBG_ADDR0`–`DBG_ADDR14` | R/W: all CPL | Hardware breakpoint virtual addresses |
| `00000038H` | `DBG_STATUS` | R: all CPL | Debug-event status for the most recent `#DB` |
| `00000039H` | `VFP_CSR` | R/W: all CPL when SIMD enabled | Vector floating-point control and status |
| `0000003AH`–`00000041H` | `VMASK0_LO`–`VMASK3_HI` | R/W: all CPL when SIMD enabled | Four 64-bit vector mask registers |
| `00010000H + 2v` | `INT_HANDLER(v)` | R/W: K only | Handler EIP for vector `v` |
| `00010000H + 2v + 1` | `INT_ATTR(v)` | R/W: K only | Attribute word for vector `v` |
| Other values | reserved | — | `#UD` on access |

`v` ranges from 0 through 255. The 512 vector-gate registers occupy
`00010000H`–`000101FFH`.

`CPUID0`–`CPUID31` are read-only zero fields. They are reserved for
identification and feature reporting; software MUST NOT infer a feature that
is not normatively defined by this manual. A write to any CPUID field raises
`#GP`.

## Current machine status

`CMS` is the Kernel-only control word at index `20H`.

| Bits | Name | Access | Meaning |
|:---:|:---|:---|:---|
| 1:0 | `CPL` | RO | Current privilege level |
| 3:2 | `RET_CPL` | RW | Previous CPL saved by trap entry; usable for context construction |
| 4 | `GIE` | RW | Global maskable-interrupt enable |
| 5 | `PE` | RW | Paging enable |
| 9:6 | Reserved | — | Read zero; writes ignored |
| 10 | `SAVED_GIE` | RW | Old GIE saved by trap entry |
| 11 | `DBG_EN` | RW: K only | Debug master enable for CPL 3 single-step and hardware breakpoints |
| 12 | `SIMD_EN` | RW: K only | SIMD master enable; zero selects the `#VC` behavior in Volume 3 |
| 31:13 | Reserved | — | Read zero; writes ignored |

`RET_CPL` and `SAVED_GIE` are loaded by hardware on every trap entry and
restored by `IRET`. Kernel software may read or write them to construct or
alter a saved context. Writing `CPL` has no effect; it is read-only. A write
to `CMS` invalidates all TLB entries only when the value of `PE` changes.
Writes that leave `PE` unchanged, including writes to `SIMD_EN` or
`DBG_EN`, do not invalidate the TLB. Any write to `PT_BASE` causes a full TLB
invalidation.

`DBG_EN` is writable only by the kernel. When it is zero, CPL 3 single-step
and hardware breakpoints are disabled, but the user-accessible debug
registers remain readable/writable and retain their values. `BP` and software
`INT 5` are not disabled by `DBG_EN`; they remain ordinary gate-governed
software traps. See [Debug Support](05-debug-support.md#debug-support).

`SIMD_EN` is writable only by the kernel. When it is zero, every valid SIMD
state access raises `#VC` (vector 6), including `LDCR`/`STCR` access to
`VFP_CSR` and the vector mask registers. Volume 3 defines the complete
disabled-SIMD behavior and the lazy-save protocol. `SIMD_EN` is not changed
automatically by traps or `IRET`.

The global maskable-interrupt control is `GIE`; per-vector control is the
gate `ENABLE` bit defined in
[Traps and Interrupts](02-traps-and-interrupts.md#traps-and-interrupts).

## Trap-cause registers

### `TRAP_EIP` (21H)

`TRAP_EIP` is the saved return instruction pointer written by hardware on
trap entry. Kernel software may read or write it. Its value depends on the
event:

| Event | Saved `TRAP_EIP` |
|:---|:---|
| Synchronous exception other than debug `#DB` | Address of the faulting instruction, including a predicate prefix |
| Debug `#DB`: single-step or data breakpoint | Address of the next instruction |
| Debug `#DB`: execute breakpoint | Address of the matching instruction (including any prefix) |
| `INT vector` | Address of the instruction following `INT` |
| Hardware or timer interrupt | Next instruction boundary of the interrupted context |

### `TRAP_CAUSE` (22H)

`TRAP_CAUSE` is read-only.

- bits 7:0: the current vector number;
- bits 31:8: the error code of the current exception, or zero when no error
  code is defined.

For `#PF`, the error bits are:

| `TRAP_CAUSE` bit | Name | Meaning |
|:---:|:---|:---|
| 8 | P | 0 = non-present/invalid entry; 1 = protection violation |
| 9 | W | 1 = write access; 0 = read or fetch |
| 10 | U | 1 = access initiated at CPL 3 |
| 11 | X | 1 = instruction-fetch access; 0 = data access |
| 12 | RSVD | 1 = reserved-bit, invalid-format, or large-page-alignment violation |

Bits 31:13 are zero for `#PF`. All interrupts and exceptions other than the
defined error-code forms report error code zero. A vector integer division
`#DE` may use the high 24 bits as defined in Volume 3. `TRAP_CAUSE` is
overwritten by every delivered trap; a handler that needs to survive a
nested trap must save it first.

### `PF_ADDR` (23H)

`PF_ADDR` holds the faulting virtual address of the most recent `#PF`. It
is updated only by `#PF`; other traps do not modify it. It is read-only to
software and is distinct from `TRAP_EIP`, which holds the faulting
instruction address.

## Timer control registers

`24H`–`26H` are defined in [Core Timer](04-core-timer.md#core-timer):

- `TIMER_COUNT` (24H): current 32-bit counter;
- `TIMER_COMPARE` (25H): compare value;
- `TIMER_CTRL_STATUS` (26H): bitwise control and pending status.

## Paging base

`PT_BASE` (27H) contains the physical base address of the first-level page
table in bits 31:12. Bits 11:0 are reserved, read zero, and ignore writes.
The root and every lower-level table are 4 KB aligned. Any `STCR` to
`PT_BASE`, or a write to `CMS` that changes the value of `PE`, invalidates
the entire TLB. A write to `CMS` that leaves `PE` unchanged does not
invalidate the TLB. Paging details are in
[Memory Management](03-memory-management.md#memory-management).

## Vector gates

Each vector `v` has two consecutive 32-bit control registers:

```text
INT_HANDLER(v) = 00010000H + 2v
INT_ATTR(v)    = 00010000H + 2v + 1
```

`INT_HANDLER(v)` is the handler instruction pointer. `INT_ATTR(v)` is:

| Bits | Name | Meaning |
|:---:|:---|:---|
| 0 | `ENABLE` | Gate may be used |
| 2:1 | `DPL` | Maximum CPL allowed to invoke with software `INT` |
| 4:3 | `TARGET_CPL` | Privilege level of the handler after entry |
| 31:5 | Reserved | Read zero; writes ignored |

Each gate has its own `ENABLE` attribute. A disabled gate cannot deliver a
software `INT` or a hardware interrupt. Details of the
checks are in [Traps and Interrupts](02-traps-and-interrupts.md#traps-and-interrupts).

## Reset state

At architectural reset, the current CPL is 0 and the following initial
values apply:

- `CMS.GIE = 0`, `CMS.PE = 0`, `CMS.SAVED_GIE = 0`, `CMS.RET_CPL = 0`,
  `CMS.DBG_EN = 0`, `CMS.SIMD_EN = 0`;
- all CPUID fields are zero;
- `TRAP_EIP`, `TRAP_CAUSE`, `PF_ADDR`, and `PT_BASE` are zero;
- `DBG_CTRL`, `DBG_ADDR0`–`DBG_ADDR14`, and `DBG_STATUS` are zero;
- timer count, compare, control, and pending state are zero;
- `v0`–`v31`, `VMASK0`–`VMASK3`, and the `VFP_CSR` flags are zero;
- `VFP_CSR.RND` selects round-to-nearest-even;
- all vector gates are disabled (`ENABLE = 0`).

Before enabling GIE or executing a user task, Kernel software must configure
the gates for all exceptions it intends to handle, the handler code, the
kernel scratch state, and (if desired) paging. A disabled or invalid gate
for a synchronous exception results in a fatal processor state as described
in Volume 2.
