# Traps and Interrupts

A **trap** is any transfer into a configured handler caused by a synchronous
exception, a software `INT`, or a hardware interrupt. Hardware saves only
the return `EIP` and the previous privilege (`RET_CPL`), records the vector
and optional error code, and clears `GIE` while saving the old value in
`SAVED_GIE`. It does **not** push a frame, write memory, switch `rSP`, alter
EFLAGS, or save general registers. The operating system saves and restores
those items in software.

## Vector space

| Vectors | Use |
|:---:|:---|
| 0 | `#DE`, divide/remainder error |
| 1 | `#UD`, invalid opcode or operand/control-register access |
| 2 | `#GP`, general-protection exception |
| 3 | `#PF`, page fault |
| 4 | `#FP`, reserved for a future floating-point unit; no current producer and not raised by the SIMD extension |
| 5 | `#DB`, debug exception (hardware debug events or software `INT 5`/`BP`) |
| 6 | `#VC`, hardware-generated SIMD-disabled exception |
| 7–15 | Reserved for future hardware exceptions |
| 16–255 | System use: software `INT`, timer, and external hardware interrupts |

Synchronous exceptions use vectors 0–6. The architecture has no `#FP`
producer. Hardware debug events are synchronous `#DB` exceptions at vector 5;
they are further constrained to CPL 3 and the CMS/debug enable rules in
[Debug Support](05-debug-support.md#debug-support). `#VC` at vector 6 is
raised only by a valid SIMD state access while `CMS.SIMD_EN=0`; Volume 3
defines it completely. Hardware interrupt sources—including the core timer
and external interrupt lines—MUST use vectors 16–255.

Software `INT` may use any vector 0–255 except vector 6. A software `INT 6`
raises `#GP` and never produces `#VC`, regardless of the vector-6 gate.
For vectors other than 6, a software `INT` to a vector in 0–15 is legal when
its gate permits the current CPL. This lets an operating system deliberately
route software invocations to a low-numbered vector when it configures that
gate for software use.

## Gates

For vector `v`, the two 32-bit control registers are:

```text
INT_HANDLER(v) = 00010000H + 2v
INT_ATTR(v)    = 00010000H + 2v + 1
```

`INT_ATTR(v)` fields:

| Bits | Name | Meaning |
|:---:|:---|:---|
| 0 | `ENABLE` | Gate is installed and enabled |
| 2:1 | `DPL` | Maximum CPL allowed to invoke with software `INT` |
| 4:3 | `TARGET_CPL` | Privilege level of the handler after entry |
| 31:5 | Reserved | Read zero, writes ignored |

Interrupt enable is controlled by the gate `ENABLE` bit and the global `GIE`.

### Gate availability by event

A **software `INT`** is allowed when all of the following hold:

1. the vector is not 6;
2. `ENABLE = 1`;
3. `current CPL ≤ DPL`;
4. `TARGET_CPL ≤ current CPL`.

Failure of any condition raises `#GP`; the `#GP` itself is delivered through
gate 2. `GIE` and the hardware-interrupt source restrictions do not apply to
software `INT`.

A **hardware or timer interrupt** is eligible when:

1. its vector is 16–255;
2. `GIE = 1`;
3. `ENABLE = 1`;
4. `TARGET_CPL ≤ current CPL`.

A gate whose target would be less privileged than the current CPL is not
eligible for hardware delivery at that CPL; the source remains pending or
masked until the operating system changes the gate or context. If several
maskable sources are pending and eligible, the architecture selects the
lowest vector number. The platform-level meaning of “pending” for external
sources is outside this volume.

A **synchronous exception** uses its fixed vector 0–6. It ignores `GIE`,
gate `DPL`, and interrupt-source restrictions. It requires `ENABLE = 1` and
`TARGET_CPL ≤ current CPL`. If that gate is disabled or cannot be entered,
the processor enters a fatal stopped state; software cannot handle that
exception without a valid gate. `#VC` is a synchronous exception and uses
the vector-6 gate under these rules.

## Trap entry

On delivery of any trap with vector `v` and error code `err`, hardware
performs the following atomically with respect to architectural state:

```text
CR_TRAP_EIP     ← return EIP
CMS.RET_CPL     ← current CPL
CMS.SAVED_GIE   ← current GIE
CMS.CPL         ← INT_ATTR(v).TARGET_CPL
CMS.GIE         ← 0
CR_TRAP_CAUSE   ← (err << 8) OR v
if v = 3 then
    CR_PF_ADDR ← faulting virtual address
fi
EIP             ← INT_HANDLER(v)
```

No stack is touched and no EFLAGS bit, general register, or `rSP` is
changed. `PE`, `PT_BASE`, `GIE` of the outer context, and the timer state are
not otherwise changed.

The saved `TRAP_EIP` is:

| Event | Value |
|:---|:---|
| Synchronous exception other than debug `#DB` | Address of the faulting instruction, including prefix |
| Debug `#DB`: single-step or data breakpoint | Address of the next instruction |
| Debug `#DB`: execute breakpoint | Address of the matching instruction (including any prefix) |
| `INT vector` | Address of the instruction following `INT` |
| Hardware or timer interrupt | Next instruction boundary of the interrupted context |

`TRAP_CAUSE` bits 7:0 hold the vector. Bits 31:8 hold the error code; it is
zero except for page faults and vector integer-division `#DE`. For `#PF`, the error-code bits are defined in
[Privileged Programming Model](01-privileged-programming-model.md#trap-cause-registers).
`PF_ADDR` receives the faulting virtual address for `#PF` only.

If the trap is delivered from a more privileged CPL to a less privileged
target (`TARGET_CPL > current CPL`), it is not deliverable as a normal trap:
software `INT` raises `#GP`; a hardware interrupt is not eligible; a
synchronous exception enters fatal stop.

Trap entry is a single architectural event with respect to control state:
software cannot observe a state in which `EIP` has changed but the saved
`EIP`, `RET_CPL`, `SAVED_GIE`, or `TRAP_CAUSE` has not.

## `INT` instruction

```text
INT vector
```

- `vector` uses the uniform source operand format. It may be `imm8`, `imm32`,
  `reg8`, `reg32`, `mem8`, or `mem32`; the low eight bits are the vector.
- Upper bits are ignored; the vector is always 0–255.
- A memory source is read before deciding whether the trap is taken. A fault
  on that read is an ordinary precise exception and does not partially enter
  the gate.
- `INT` is a software trap. It ignores `GIE` and does not require a vector
  to be in 16–255; gate `ENABLE`, `DPL`, and `TARGET_CPL` checks apply as
  above.
- Software `INT 6` is forbidden and raises `#GP`; it never raises `#VC`.
- On a permitted trap, saved `TRAP_EIP` is the address after the `INT`
  instruction. `TRAP_CAUSE` has vector `v` and error code zero.
- If the gate check fails, `INT` raises `#GP` with the original `INT` as the
  faulting instruction.
- A false predicate suppresses the source read, the gate check, and the
  trap; it still performs normal instruction-length decode validity.
- `INT` does not change EFLAGS.

## `IRET` instruction

```text
IRET
```

`IRET` has no operands and does not pop a stack frame. It uses the current
saved state:

1. require `CMS.RET_CPL ≥ current CPL`; otherwise raise `#GP`;
2. `EIP ← CR_TRAP_EIP`;
3. `CPL ← CMS.RET_CPL`;
4. `GIE ← CMS.SAVED_GIE`.

`IRET` does not modify `rSP`, EFLAGS, general registers, `TRAP_EIP`,
`TRAP_CAUSE`, `PF_ADDR`, `SAVED_GIE`, `PE`, `SIMD_EN`, the timer state, or
the debug registers/status. The operating system MUST restore those items as
needed before executing `IRET`.

`IRET` may be executed at any CPL only under the return-privilege condition
above. Because `CR_TRAP_EIP` and `CMS` are Kernel-only, user code cannot
forge a saved state that would raise privilege. `IRET` itself performs no
gate lookup and changes no EFLAGS bits.

### Nested traps

There is one set of trap-state registers. A nested trap overwrites
`TRAP_EIP`, `TRAP_CAUSE`, `RET_CPL`, and `SAVED_GIE`; a nested `#PF` also
overwrites `PF_ADDR`. A handler
that permits nesting MUST save those registers (and its own general,
EFLAGS, and `rSP` context) before re-enabling `GIE` or executing a software
`INT` that could overwrite them. A non-preemptive kernel may leave `GIE = 0`
until it returns to user mode.

## Operating-system entry sequence

Hardware leaves `rSP` unchanged on entry, so after a transition to a more
privileged CPL a handler may still be using the interrupted stack pointer.
The kernel entry code must switch stacks and save the interrupted state
before using the stack for its own purposes. On a single-core system, one
per-kernel scratch area is sufficient because `GIE` is cleared atomically
on entry.

An illustrative entry stub (absolute kernel scratch addresses and a
kernel-stack top are operating-system data, not architecture-defined):

```text
; Entry conditions: CPL = gate TARGET_CPL, GIE = 0, rSP = interrupted rSP.
MOV rSP,[K_SAVE_RSP]          ; source rSP -> memory
MOV [K_STACK_TOP],rSP         ; source memory -> rSP
MOV EFLAGS,[K_SAVE_FLAGS]     ; store interrupted EFLAGS directly to memory
PUSH [K_SAVE_RSP]             ; put old rSP on the handler stack
PUSH r0 ... r31               ; save general registers
LDCR 20H,r0                   ; r0 was already saved
PUSH r0                       ; save CMS
LDCR 21H,r0
PUSH r0                       ; save TRAP_EIP
LDCR 22H,r0
PUSH r0                       ; save TRAP_CAUSE
```

The sequence uses only `MOV`, `PUSH`, and `LDCR` before EFLAGS is saved;
none of those instructions changes EFLAGS. Because `MOV src,dst` is
source-first, `MOV rSP,[K_SAVE_RSP]` stores `rSP` and
`MOV [K_STACK_TOP],rSP` loads the new handler `rSP` from memory. The scratch
addresses are ordinary absolute kernel addresses in
a mapping shared by every address space; `LDCR` only writes a general
register, never memory.

On the final return path, the operating system:

1. restores its general registers and EFLAGS from its context;
2. restores `rSP` to the interrupted value;
3. writes any desired `CMS.RET_CPL`/`SAVED_GIE` or other saved state as
   required by its context and scheduling policy;
4. executes `IRET` to restore `EIP`, `CPL`, and `GIE`.

`GIE` becomes `SAVED_GIE` on `IRET`; the kernel can write `SAVED_GIE` before
return if it wants different final interrupt enable state. `IRET` does not
restore `rSP` or EFLAGS.

A page-table root is not switched by trap entry. Handler code, the entry
stub, and the per-kernel scratch must be mapped with supervisor access and
execute/read permissions in the current address space. If paging is enabled,
a handler for a user task normally relies on kernel mappings shared into
that task's page tables.

This entry model is intended for single-core systems. A future symmetric
multiprocessor extension needs a per-core scratch base or equivalent
processor identifier register, which is outside this architecture.

## Initialization rules

Before enabling `GIE`, software MUST:

- initialize `INT_HANDLER(v)` and `INT_ATTR(v)` for every synchronous exception
  0–6 that may occur (and any vectors it intends to use), including gate 5
  before enabling debug and gate 6 before using the disabled-SIMD protocol;
- initialize `K_SAVE_RSP`, `K_STACK_TOP`, `K_SAVE_FLAGS`, and the other kernel
  entry scratch values/mappings;
- initialize page tables and `PT_BASE` before setting `CMS.PE`;
- initialize the timer vector and gate before setting `TIMER_CTRL_STATUS.IRQ_ENABLE`.

Failure to install a required synchronous-exception gate causes fatal stop
when the exception occurs. Failure to install a software/hardware interrupt
gate produces `#GP` for software `INT` or suppresses hardware delivery for
the hardware source.
