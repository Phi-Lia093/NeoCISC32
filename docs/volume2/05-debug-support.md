# Debug Support

NeoCISC32 provides CPL 3 debugging: single-step execution, fifteen hardware
breakpoint address registers, a debug control word, a read-only debug status
word, the `#DB` exception at vector 5, and the one-byte `BP` instruction.
Hardware debug mechanisms are active only at CPL 3 and only when the Kernel
sets `CMS.DBG_EN`.

## Master enable and privilege scope

`CMS.DBG_EN` is bit 11 of CMS. It is Kernel-only R/W. User software cannot
set it, and the processor never sets or clears it implicitly.

- When `DBG_EN=0`, single-step and all hardware breakpoint matching are
  disabled. The debug registers remain readable and writable and retain
  their values; user writes are legal and are saved.
- `DBG_EN=0` does **not** disable the `BP` instruction or software `INT 5`.
  They remain ordinary software traps governed by gate 5 and its `DPL`.
- When `DBG_EN=1`, debug events are possible only for CPL 3 operations.
  Instruction fetches, data accesses, and instructions at CPL 0–2 never
  produce a debug event from these mechanisms.
- `DBG_EN` is not cleared on `#DB` entry. A debug handler at CPL 0 is outside
  debug scope; a debug handler at CPL 3 is itself subject to enabled debug
  mechanisms.

SIMD instructions are single instructions for single-step and execute
breakpoints, and their vector memory accesses participate in data breakpoints
as ordinary data accesses. Vector registers and masks have no direct debug
read path. When `CMS.SIMD_EN=0`, any path that reaches a valid SIMD state
access raises `#VC` without exposing vector state; decoding of an invalid
vector encoding still raises `#UD`. Volume 3 defines the SIMD disabled state
and lazy-save protocol.

The debug registers are global to the processor core, not automatically
per-task. An operating system that wants per-task debug state must save and
restore the debug registers during context switches.

## Debug control registers

| Index | Name | Access |
|:---|:---|:---|
| `28H` | `DBG_CTRL` | R/W at all CPL |
| `29H`–`37H` | `DBG_ADDR0`–`DBG_ADDR14` | R/W at all CPL |
| `38H` | `DBG_STATUS` | R at all CPL; `STCR` raises `#GP` |

All 32 bits of each `DBG_ADDRn` are the breakpoint virtual address. The
registers are ordinary 32-bit control registers accessed through the normal
`LDCR`/`STCR` rules. Reserved fields read zero and ignore writes.

### `DBG_CTRL` (28H)

| Bits | Name | Meaning |
|:---:|:---|:---|
| 0 | `STEP` | Single-step enable |
| 5:1 | `X4..X0` | Execute-breakpoint enables for `DBG_ADDR10`–`DBG_ADDR14` |
| 10:6 | `W4..W0` | Write-breakpoint enables for `DBG_ADDR5`–`DBG_ADDR9` |
| 15:11 | `R4..R0` | Read-breakpoint enables for `DBG_ADDR0`–`DBG_ADDR4` |
| 31:16 | Reserved | Read zero; writes ignored |

Within each five-bit group, the lowest-numbered name is the lowest-numbered
bit: `R0` is bit 11 and `R4` is bit 15; `W0` is bit 6 and `W4` is bit 10;
`X0` is bit 1 and `X4` is bit 5. Thus the 15-bit field read from bit 15 down
to bit 1 is:

```text
15             11 10              6 5              1
 R4 R3 R2 R1 R0   W4 W3 W2 W1 W0   X4 X3 X2 X1 X0
```

`DBG_ADDR0`–`DBG_ADDR4` are read breakpoints, `DBG_ADDR5`–`DBG_ADDR9` are
write breakpoints, and `DBG_ADDR10`–`DBG_ADDR14` are execute breakpoints.
The architecture does not require an address to be aligned.

### `DBG_STATUS` (38H)

`DBG_STATUS` is read-only at every CPL. Its bit layout mirrors `DBG_CTRL`:

| Bits | Name | Meaning |
|:---:|:---|:---|
| 0 | `STEP_HIT` | The most recent `#DB` included a single-step event |
| 5:1 | `X4..X0` | Execute breakpoints that matched |
| 10:6 | `W4..W0` | Write breakpoints that matched |
| 15:11 | `R4..R0` | Read breakpoints that matched |
| 31:16 | Reserved | Always zero |

Hardware writes `DBG_STATUS` when a `#DB` event is presented:

- a debug event sets exactly the bits describing that event; multiple
  matching breakpoints set multiple bits, and a simultaneous single-step and
  data breakpoint set `STEP_HIT` and the data hit bits;
- a `BP` or software `INT 5` trap writes zero to `DBG_STATUS`;
- the register is overwritten by the next `#DB` delivery and is otherwise
  retained across `IRET`; reading it does not clear it.

`DBG_STATUS` is only a snapshot of the most recent `#DB`; it is not a pending
register. Its value is zero after architectural reset.

## Breakpoint matching

All addresses compare architectural virtual addresses before translation.

- **Execute (`X`)**: matches when the virtual address of the first byte of
  the instruction is equal to the enabled execute-breakpoint address. The
  address includes any predicate prefix. The `#DB` is raised before the
  instruction executes and `TRAP_EIP` is that instruction address.
- **Read (`R`) and write (`W`)**: match when any byte of an architectural
  data access has the breakpoint virtual address. A dword access can match a
  breakpoint at any of its four byte addresses. Instruction fetch is not a
  data read for `R`.
- Implicit stack reads and writes count as data accesses. `PUSH`, `CALL`, and
  other stack writes can match `W`; `POP`, `RET`, and other stack reads can
  match `R`. Page-table walks do not count.
- A read breakpoint matches an actual read performed by the instruction; a
  write breakpoint matches an actual write. For `CMPXCHG`, a failed compare
  still reads the destination but does not write it; a successful compare
  performs both.
- A data-breakpoint event is a trap after the instruction: the access has
  completed, `TRAP_EIP` is the next instruction, and memory retains the
  completed write. If the instruction raises an architectural exception or
  another trap before successful completion, that event takes priority and
  no data-breakpoint `#DB` is delivered for that instruction.

## Execute and data event priority

For an instruction executed at CPL 3 with `DBG_EN=1`:

1. Instruction fetch and decode exceptions (`#PF`, `#UD`) take priority.
2. After successful fetch/decode, an enabled execute breakpoint raises `#DB`
   at the instruction address before execution. An execute breakpoint is a
   break on the instruction's address and is not suppressed by a false
   predicate.
3. If no execute breakpoint fires, the instruction executes. If it raises
   `#DE`, `#GP`, `#PF`, `#UD`, another architectural exception, or a software
   trap such as `BP` or `INT`, that event is delivered; the same instruction
   does not also raise a data-breakpoint or single-step `#DB`.
4. If an instruction completes normally at CPL 3 without changing CPL,
   hardware evaluates enabled data breakpoints and single-step.
   If either is pending, one `#DB` trap is raised after the instruction with
   `TRAP_EIP` pointing to the next instruction. `DBG_STATUS` records all
   causes of that event.

A false-predicated instruction performs no data access, so it cannot produce
a data-breakpoint event. It still completes as an instruction and can produce
a single-step event. A false-predicated `BP` or `INT` instruction does not
trap; if single-step is enabled, normal single-step behavior applies.

A synchronous `#DB` generated at an instruction boundary is delivered before
a pending maskable hardware interrupt at that boundary. Hardware interrupt
sources still use vectors 16–255 and their existing gate rules.

## Single-step

Single-step is evaluated only for an instruction that begins and completes at
CPL 3 without raising an exception or trap. When `DBG_EN=1` and `STEP=1` at
instruction completion, hardware raises `#DB` after that instruction with
`TRAP_EIP` equal to the next instruction. Instructions that change CPL,
including `INT` into a kernel gate, do not single-step; the kernel debug
handler itself is not single-stepped because debug is CPL 3-only.

`STEP` is evaluated using its value at instruction completion:

- a `STCR` that sets `STEP=1` is itself followed by `#DB` when it completes
  at CPL 3;
- a `STCR` that clears `STEP` before its completion does not produce a
  subsequent single-step `#DB`.

The processor does **not** clear `STEP` on entry to `#DB`. If the debug
handler runs at CPL 0, debug is outside its scope and it is not single-stepped.
If gate 5 targets CPL 3, the handler is still at CPL 3 with debug active; it
MUST clear `STEP` (and avoid matching its own execute/data accesses) as its
first instruction after entry, or it will be single-stepped again. A debugger
that runs at CPL 0 can program `DBG_CTRL` and return to a user context
without incurring CPL 3 debug events in the kernel.

A CPL 3 handler that re-arms `STEP=1` before returning with `IRET` does not
resume single-step at the target: the `IRET` itself begins and completes at
CPL 3 and, with `STEP=1` at completion, raises `#DB` with `TRAP_EIP` at the
target before the target executes. Sustained single-step debugging therefore
normally uses a gate 5 handler at CPL 0–2. A CPL 3 handler can clear `STEP`
for its own execution, but cannot transparently return with `STEP=1` to step
the resumed user instruction.

`BP` and `INT 5` callers can coexist with single-step. An instruction that
raises a non-debug exception or trap is not additionally single-stepped; a
software vector-5 trap writes zero to `DBG_STATUS`.

## `#DB` delivery

Hardware debug events and `BP`/`INT 5` use vector 5. `#DB` is a synchronous
exception: it uses gate 5 and the normal trap-entry state, saves `TRAP_EIP`,
`RET_CPL`, and `SAVED_GIE`, clears `GIE`, and records vector 5 with error
code zero in `TRAP_CAUSE`. It does not save `rSP`, EFLAGS, or general
registers.

A hardware debug `#DB` requires gate 5 to be enabled (`ENABLE=1`) and its
`TARGET_CPL` to be no greater than current CPL; gate DPL and `GIE` are ignored
for synchronous exceptions. A disabled or unusable gate 5 for a debug event
causes fatal stop. Software `BP`/`INT 5` instead uses the ordinary software
`INT` gate checks, including DPL, and raises `#GP` when they fail.

`BP` uses opcode `E0H` with no operands. A true-predicated `BP` is exactly the
short form of `INT 5`; a false-predicated `BP` performs no trap. `BP` is not
controlled by `CMS.DBG_EN`.

## Operating-system use

A minimal debugger setup is:

1. install gate 5 and, for sustained single-step debugging, a handler at
   CPL 0–2. A CPL 3 handler must clear `STEP` as its first instruction and
   cannot transparently return with `STEP=1` (see Single-step);
2. set `CMS.DBG_EN=1`;
3. let the user program `DBG_CTRL` and `DBG_ADDR0`–`14`;
4. on `#DB`, save the ordinary trap state and general context, read
   `DBG_STATUS`, and handle the reported cause;
5. clear or restore `STEP` and breakpoint enables as appropriate before
   `IRET`.

Because the debug registers are global user-writable control registers, an OS
that wants per-task debug state must save/restore them on context switches.
The kernel may clear `CMS.DBG_EN` to disable single-step and hardware
breakpoints globally; user writes to the debug registers remain legal and
persist, and `BP`/`INT 5` remain software traps subject to gate 5.
