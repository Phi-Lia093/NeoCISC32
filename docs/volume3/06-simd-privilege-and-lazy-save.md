# SIMD Privilege and Lazy Save {#simd-privilege-and-lazy-save}

## `CMS.SIMD_EN`

CMS bit 12 is the SIMD enable:

| Bits | Field | Access | Reset |
|:---:|:---|:---|:---:|
| 12 | `SIMD_EN` | Kernel-only R/W | 0 |
| 31:13 | reserved | Read zero, ignore writes | 0 |

`SIMD_EN` is ordinary CMS state. Apart from architectural reset, only an
explicit kernel `STCR` to CMS changes it. It is not changed automatically by
a SIMD instruction, a trap, `#VC`, or `IRET`.

`CMS` invalidates all TLB entries only when the value of the `PE` bit changes.
Writes that leave `PE` unchanged, including writes that only change `SIMD_EN`
or `DBG_EN`, do not invalidate the TLB. Any write to `PT_BASE` invalidates all
TLB entries. This rule lets a lazy-save handler toggle `SIMD_EN` without
flushing the translation cache.

When `SIMD_EN=0`, SIMD and all its control state are disabled. When
`SIMD_EN=1`, vector instructions are available at CPL 0–3 subject to ordinary
paging and control-register access rules. No vector instruction is itself
privileged. The kernel uses the same vector instructions as user code.

## `#VC` (vector 6)

The architecture adds vector 6, `#VC`:

| Vector | Exception | Source |
|:---:|:---|:---|
| 4 | `#FP` | Reserved; not raised by Volume 3 |
| 5 | `#DB` | Existing debug exception |
| 6 | `#VC` | Hardware-generated SIMD-disabled exception |
| 7–15 | reserved | Future hardware exceptions |

`#VC` has exactly one hardware source:

> a valid, predicate-true SIMD state access attempted while `CMS.SIMD_EN=0`.

`#VC` is not a general-purpose software interrupt. Software `INT 6` raises
`#GP`; it never raises `#VC`. External interrupt sources remain restricted to
vectors 16–255. The vector-6 gate is used for the hardware `#VC`; if its
`ENABLE` bit or target is unusable, the synchronous exception is fatal under
the ordinary gate rules.

The error code of `#VC` is zero. `#VC` preserves the normal synchronous
exception state:

- `TRAP_EIP` is the address of the instruction that attempted the SIMD state
  access, whether that was a vector instruction or a control-register access;
- `RET_CPL` and `SAVED_GIE` are saved by the existing trap sequence;
- `CMS.GIE` is cleared and `TRAP_CAUSE[7:0]` is 6;
- the instruction attempting that access has not executed;
- no vector register, mask, `VFP_CSR`, or memory is changed.

After a handler returns with `SIMD_EN=1`, `IRET` returns to the unchanged
`TRAP_EIP`, so the instruction retries.

## What is blocked when `SIMD_EN=0`

`SIMD_EN=0` blocks every read and every write of SIMD state. This includes:

- all SIMD arithmetic, logic, comparison, conversion, shift, rotate, and
  constant-load instructions;
- all vector loads and stores, including `VLDBCST`;
- all lane selection and mask operations, including `VSEL` and `VMASKAND`,
  `VMASKOR`, `VMASKXOR`, `VMASKNOT`;
- any `LDCR` read of `VFP_CSR` or `VMASK0`–`VMASK3`;
- any `STCR` write of `VFP_CSR` or `VMASK0`–`VMASK3`.

Reading or writing a saved vector state area in ordinary memory with scalar
loads/stores is not SIMD state access and is not blocked by `SIMD_EN`. A
vector load/store of that area is blocked and raises `#VC`.

### Priority of the disabled check

For an instruction, the order is:

1. fetch and complete decode; invalid `VOP`, invalid `VEXT`, or invalid
   operands raise `#UD`;
2. evaluate the predicate prefix; a false predicate makes the whole SIMD
   instruction a NOP and produces neither `#VC` nor a data-dependent
   exception;
3. for an actual SIMD state access with `SIMD_EN=0`, raise `#VC`;
4. with `SIMD_EN=1`, check SIMD address alignment/page containment; failure
   raises `#GP`;
5. translate pages; failure raises `#PF`;
6. perform the operation and update destination state.

Consequently:

- an invalid vector encoding raises `#UD` even when SIMD is disabled;
- a false-predicated vector instruction does not raise `#VC`;
- `#VC` has priority over SIMD alignment `#GP` and SIMD memory `#PF`.

`#VC` also applies when CPL 0 attempts a SIMD state access while
`SIMD_EN=0`. There is no kernel bypass. The handler must not read or write
vector, mask, or `VFP_CSR` state until it explicitly enables SIMD.

## Lazy save

The architectural vector state is persistent hardware state. The architecture
does not record which task owns it and does not provide an automatic
save/restore operation. The operating system records the owner in software.

A typical lazy-save protocol is:

1. The scheduler leaves `SIMD_EN=0` and records that the hardware vector state
   may belong to a previous task, for example task A.
2. Task B executes a valid, predicate-true SIMD state access: either a vector
   instruction or an `LDCR`/`STCR` access to a vector control register.
3. The hardware raises `#VC` with `TRAP_EIP` at that instruction. No SIMD
   state or memory has been changed.
4. The CPL 0 handler executes no SIMD state access yet. It uses the scalar
   control-register instructions to set `CMS.SIMD_EN=1`.
5. The handler saves the current hardware vector state, `VMASK0`–`VMASK3`, and
   `VFP_CSR` to task A's save area. It may use vector stores now because SIMD
   is enabled; this does not change the vector registers being saved.
6. The handler loads task B's vector registers, masks, and `VFP_CSR` from
   task B's save area.
7. The handler records task B as the owner. It leaves `SIMD_EN=1` and returns
   with the original `TRAP_EIP`, so the faulting instruction retries.

The handler MUST set `SIMD_EN=1` before its first SIMD read. The hardware does
not provide a hidden kernel read path. Enabling SIMD neither saves nor clears
the vector registers; it only makes them accessible. If the handler touches
vector state before enabling, it receives another `#VC`.

When the operating system next switches away, it may either save the vector
state eagerly or leave `SIMD_EN=0` and defer saving until the next task first
uses SIMD. If a task never uses SIMD, its vector state need not be restored.
Every task that does use SIMD must receive a complete restore of vector
registers, `VMASK0`–`VMASK3`, and `VFP_CSR` before its first SIMD instruction
executes.

The `#VC` gate should target CPL 0 for a lazy-save kernel handler; a handler at
CPL 3 cannot change the kernel-only CMS bit and therefore cannot perform the
enable step itself.

## Operating-system context switching

The vector state to save and restore per SIMD-using task is:

- `v0`–`v31`: 32 × 64 = 2048 bytes;
- `VMASK0`–`VMASK3`: 4 × 64 bits = 32 bytes, via four low/high control-register
  pairs;
- `VFP_CSR`: one 32-bit control register, including rounding mode and sticky
  flags.

Vector registers cannot be read through `LDCR` or a debug interface. The OS
saves and restores them with `VST` and `VLD` through a 64-byte-aligned,
page-contained save area. `VMASK` and `VFP_CSR` are read/written with
`LDCR`/`STCR`. All of these accesses require `SIMD_EN=1`.

There is no hardware automatic vector-state save, no dirty bit, and no
hardware owner tag. The OS may maintain an owner tag and a dirty tag in
ordinary memory. `SIMD_EN` itself is global to the current execution context
and is not saved/restored by `IRET`; the kernel controls it explicitly on
context switches.

## TLB interaction

Because a write to CMS that leaves `PE` unchanged does not invalidate the
TLB, the lazy-save handler's `STCR` that sets `SIMD_EN` does not flush the
translation cache. A context switch that also changes `PE` or writes
`PT_BASE` still performs the required full TLB invalidation.

## Debug and exception interaction

- A SIMD instruction is one instruction for single-step debug purposes.
- Execute breakpoints match its first byte, including any predicate prefix.
- Data read/write breakpoints can match bytes of its vector memory access.
- Debug state has no direct vector-register read path; a debugger must use a
  vector store, which is gated by `SIMD_EN`.
- When SIMD is disabled, any path that reaches a valid SIMD state access
  raises `#VC`; decoding an invalid vector encoding still raises `#UD` first.
- `#VC` does not modify `DBG_STATUS`; `#DB` semantics are unchanged.
- `#DB`, `#PF`, `#DE`, and `#VC` do not save vector registers automatically.
- `#FP` remains reserved; floating-point exceptional behavior is reported only
  through `VFP_CSR` flags and never traps.

## Reset and initialization

At reset `SIMD_EN=0`, `v0`–`v31` are zero, `VMASK0`–`VMASK3` are zero, and
`VFP_CSR` selects round-to-nearest-even with all flags clear. The operating
system must install a valid vector-6 gate before clearing `SIMD_EN` if it
intends to use lazy save. It must initialize saved vector memory before
loading a task context.
