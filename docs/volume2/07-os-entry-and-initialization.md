# Initialization and Operating-System Flows

This chapter collects the required initialization order and complete
operating-system event flows. All examples are
single-core. The architecture-defined state is in the control registers;
kernel stack tops, entry scratch slots, task contexts, and scheduling data
are ordinary kernel memory managed by the operating system.

## Kernel entry state

On entry to a trap handler at `TARGET_CPL`, hardware has:

- changed `CMS.CPL` to `TARGET_CPL`;
- saved the old CPL in `CMS.RET_CPL`;
- saved the old GIE in `CMS.SAVED_GIE` and set `GIE = 0`;
- saved the return instruction pointer in `TRAP_EIP`;
- stored the vector and error code in `TRAP_CAUSE`;
- stored the faulting virtual address in `PF_ADDR` only for `#PF`;
- set `EIP` to `INT_HANDLER(vector)`.

Hardware has **not** changed `rSP`, EFLAGS, the general registers, `PE`, or
`PT_BASE`, and it has written no stack frame.

The entry stub must preserve the interrupted `rSP` before using a stack. An
absolute-address scratch sequence such as the following is sufficient on a
single-core system once the handler mapping is present:

```text
; CPL = TARGET_CPL, GIE = 0, rSP = interrupted value
MOV rSP,[K_SAVE_RSP]       ; source rSP -> memory
MOV [K_STACK_TOP],rSP      ; source memory -> rSP
MOV EFLAGS,[K_SAVE_FLAGS]
PUSH [K_SAVE_RSP]
PUSH r0 ... r31
LDCR 20H,r0
PUSH r0                  ; CMS
LDCR 21H,r0
PUSH r0                  ; TRAP_EIP
LDCR 22H,r0
PUSH r0                  ; TRAP_CAUSE
LDCR 23H,r0
PUSH r0                  ; PF_ADDR
```

With source-first `MOV src,dst`, the first instruction stores `rSP` and the
second loads `rSP` from memory. `K_SAVE_RSP`, `K_SAVE_FLAGS`, and
`K_STACK_TOP` are kernel memory locations
with supervisor access. They must be initialized before any gate can be
taken. `LDCR` writes only a GPR; `r0` is safe to reuse here because it was
already saved by the preceding `PUSH`. `PUSH`, `MOV`, and `LDCR` used here
do not modify EFLAGS, so the flags saved by `MOV EFLAGS,[K_SAVE_FLAGS]` are
the interrupted flags.

When restoring, the operating system restores the saved general registers,
EFLAGS, and `rSP` in the reverse order. Before the final `IRET`, it may write
`CMS.RET_CPL` and `CMS.SAVED_GIE` to match the context being resumed. `IRET`
then loads `EIP`, `CPL`, and `GIE` from the control registers; it does not
restore EFLAGS or `rSP`.

## Initialization order

A kernel should initialize in this order:

1. **Gates for synchronous exceptions.** Configure `INT_HANDLER(0..6)` and
   `INT_ATTR(0..6)` with `ENABLE=1`, suitable `TARGET_CPL`, and `DPL` as
   desired. A missing gate for a synchronous exception causes fatal stop.
2. **Kernel entry scratch and stacks.** Initialize the kernel mappings and
   the memory variables referenced by the entry stub. These are OS data, not
   control registers.
3. **Paging.** Allocate the 4 KB-aligned root table and lower-level tables
   or large PDEs, write `PT_BASE`, make the kernel entry/handler pages
   supervisor and executable, then set `CMS.PE=1`.
4. **Other gates.** Configure gates for software `INT` and hardware vectors.
   For a user-callable gate, set `DPL=3` and a compatible `TARGET_CPL`.
5. **Timer.** Program `TIMER_COUNT`, `TIMER_COMPARE`, and
   `TIMER_CTRL_STATUS`; make sure `VECTOR` is 16–255 before setting
   `IRQ_ENABLE`.
6. **SIMD (optional).** Leave `CMS.SIMD_EN=0` until the vector-6 `#VC` gate,
   vector save areas, and any lazy-save owner tracking are ready. Volume 3
   defines SIMD initialization, `VFP_CSR`, masks, and `SIMD_EN`.
7. **Debug support (optional).** Leave `CMS.DBG_EN=0` until a CPL 0 debug
   handler is ready. Configure gate 5 and a handler, then let the kernel set
   `CMS.DBG_EN=1` when user-mode debugging should be available.
8. **Enable interrupts.** Set `CMS.GIE=1` when the kernel is ready to accept
   maskable hardware interrupts.
9. **Enter user code.** Prepare the user GPRs, EFLAGS, and `rSP`, set
   `TRAP_EIP` to the user entry, set `CMS.RET_CPL=3`, set `CMS.SAVED_GIE` to
   the desired user-mode GIE, and execute `IRET`.

## Software interrupt flow

Suppose vector `0x80` is configured with a handler at a kernel virtual
address, `ENABLE=1`, `DPL=3`, and `TARGET_CPL=0`. User code executes:

```text
INT 0x80
```

The gate is entered because `3 ≤ 3`, `ENABLE=1`, and `TARGET_CPL=0 ≤ 3`.
Hardware saves the address after `INT` in `TRAP_EIP`, saves CPL 3 in
`RET_CPL`, saves GIE in `SAVED_GIE`, clears GIE, sets CPL 0 and `TRAP_CAUSE`
to vector `0x80`, and transfers to the handler. The kernel entry stub saves
the user `rSP`, EFLAGS, and GPRs. The handler performs the requested service,
restores the user state, leaves `CMS.RET_CPL=3` and the desired `SAVED_GIE`,
and executes `IRET`. `IRET` returns to the instruction after `INT`, restores
CPL 3, and restores GIE from `SAVED_GIE`.

The hardware made no stack write and used no user stack before the kernel
entry stub switched `rSP`.

## Synchronous-exception flow

For `#DE`, `#UD`, `#GP`, or `#PF`, the saved `TRAP_EIP` is the faulting
instruction address. The kernel can read `TRAP_CAUSE` to obtain vector and
error information. For `#PF` it reads `PF_ADDR` as well.

- If the page fault is repairable, the handler updates the page tables,
  performs `TLBINV va`, restores its saved context, and executes `IRET`. The
  instruction is retried.
- If the exception is not recoverable, the kernel terminates the task. It
  can build another context by writing `TRAP_EIP`, `CMS.RET_CPL`,
  `CMS.SAVED_GIE`, and the general registers/EFLAGS/`rSP` before `IRET`.
- If a synchronous exception occurs while the current `CMS.CPL` is a lower
  numeric value than the gate `TARGET_CPL` (that is, the gate would enter a
  less privileged level), the gate is not deliverable and the processor
  enters fatal stop. Gate configuration must respect the privilege rule.

The kernel should save `TRAP_EIP`, `TRAP_CAUSE`, and `PF_ADDR` before
re-enabling nested delivery, because there is one set of trap-state
registers; a nested `#PF` overwrites `PF_ADDR` as well.

## Hardware and timer interrupt flow

A maskable hardware interrupt is accepted only if `GIE=1`, its vector is
16–255, the gate is enabled, and `TARGET_CPL ≤ current CPL`. If more than one
eligible source is pending, the lowest vector number is selected.

On delivery, hardware saves the next instruction boundary in `TRAP_EIP`,
saves current CPL and GIE in `RET_CPL` and `SAVED_GIE`, clears GIE, records
the vector in `TRAP_CAUSE`, and enters the handler. The kernel entry stub is
the same as for software `INT`. The interrupted `rSP`, EFLAGS, and GPRs are
saved by software.

After saving its own full context, a handler may set `CMS.GIE=1` to permit a
nested interrupt. A nested trap overwrites the hardware trap-state
registers; the outer handler must save and restore `TRAP_EIP`, `TRAP_CAUSE`,
`RET_CPL`, and `SAVED_GIE` itself, and also `PF_ADDR` if a nested `#PF` can
occur. `IRET` restores GIE from
`SAVED_GIE`, so a handler that changed `SAVED_GIE` is responsible for
restoring it from its own saved copy before the final return.

On return, the kernel restores `rSP`, EFLAGS, and GPRs, sets any context
fields it changed, and executes `IRET`. The interrupted context resumes at
`TRAP_EIP`; no stack frame was consumed by the hardware.

## Timer interrupt flow

After timer initialization, a compare match sets `TIMER_CTRL_STATUS.PENDING`.
If `IRQ_ENABLE=1`, the configured vector is 16–255, `GIE=1`, and the vector
gate is eligible, the timer interrupt enters its handler. Delivery clears
`PENDING`. One-shot mode clears `ENABLE` at the match; periodic mode resets
the count and continues.

The timer handler uses the same save/restore protocol as any hardware
interrupt. Software may also poll `TIMER_CTRL_STATUS` or clear the pending
bit by writing 1 to bit 31.

## Debug exception flow

Hardware debug events are active only at CPL 3 and only when the Kernel has
set `CMS.DBG_EN=1`. A user program may write `DBG_CTRL` and
`DBG_ADDR0`–`DBG_ADDR14` while debug is disabled; the values persist. The
Kernel may use `CMS.DBG_EN=0` to make single-step and hardware breakpoints
inactive without clearing those registers.

When an enabled debug event occurs at CPL 3, vector 5 delivers `#DB` through
the normal synchronous trap entry. `TRAP_CAUSE` is vector 5 with error code
zero, and `DBG_STATUS` records the single-step/breakpoint cause. The handler
is entered at the gate's `TARGET_CPL`. A CPL 0 handler is outside debug scope;
a CPL 3 handler remains subject to enabled debug events and must clear
`STEP` as needed. The processor does not clear `STEP` on `#DB` entry.

`BP` and software `INT 5` are not gated by `CMS.DBG_EN`; they are ordinary
software traps using gate 5's `DPL`, `ENABLE`, and `TARGET_CPL` checks. A
software vector-5 trap writes zero to `DBG_STATUS`. An OS that wants
per-task debug registers must save/restore them on context switches because
the debug registers are global to the core.

## SIMD #VC flow

When `CMS.SIMD_EN=0`, a valid SIMD state access raises `#VC` through gate 6
with `TRAP_EIP` pointing at the attempted instruction. The handler enters
without any vector, mask, or `VFP_CSR` state having been changed. It must set
`CMS.SIMD_EN=1` before executing any vector load/store or accessing a vector
control register. The complete lazy-save sequence and the list of blocked
SIMD operations are defined in Volume 3.
