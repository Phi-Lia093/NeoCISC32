# Appendix C — Exceptions and Faults {#appendix-c}

This appendix consolidates synchronous exception behavior, multi-memory
access ordering, and memory ordering. The control-register/gate layout and
trap-delivery procedure are defined in Volume 2 and summarized in Appendix E.
Volume 3 defines the SIMD exception behavior and the hardware-only `#VC`.

## Base exception set

| Name | Vector | Architectural cause |
|:---|:---:|:---|
| `#DE` | 0 | Division or remainder error in scalar `DIV`/`REM`/`IDIV`/`IREM` or vector `VDIVQ`/`VDIVR` |
| `#UD` | 1 | Invalid or reserved opcode, operand encoding, width, or memory count |
| `#GP` | 2 | Misaligned locked memory `CMPXCHG`, or a privileged/gate access violation defined in Volume 2 |
| `#PF` | 3 | Page fault on an instruction fetch or data access |
| `#FP` | 4 | Reserved for a future floating-point unit; no current instruction produces it, including SIMD floating-point |
| `#DB` | 5 | Debug exception from a CPL 3 debug event, or a software vector-5 trap (`BP`/`INT 5`); defined in Volume 2 |
| `#VC` | 6 | Hardware-generated SIMD state access while `CMS.SIMD_EN=0`; defined in Volume 3 |

No other synchronous exception is produced by the base integer or SIMD
instruction sets. There is no alignment exception for ordinary scalar loads
and stores, no segment-limit fault, no task-state or gate fault, and no string
restart state. `#DB` is produced only by the debug mechanism and software
vector 5. `#VC` is produced only by the SIMD-disabled condition described in
Volume 3. Software `INT 6` raises `#GP`.

## Invalid-opcode exception

`#UD` is raised before any architectural state changes when validation finds:

- a primary opcode marked reserved in [Opcode Map](appendix-b-opcode-map.md#appendix-b),
  or a prefix byte used as an opcode;
- a second predicate prefix or a prefix with no following complete
  instruction;
- a reserved operand tag kind, a reserved special-register selector, or a
  nonzero reserved payload in a memory or immediate tag;
- an invalid address descriptor: a reserved displacement mode, a nonzero
  base field when no base is present, or a nonzero index/scale when no
  index is present;
- a width mismatch, an `imm32` in a byte operation, or a `reg8`/`mem8`
  data operand on a dword-only schema;
- a byte target for `JMP` or `CALL`, an `imm8` stack adjustment for `RET`,
  or an `rExpected` that is not `reg32` in `CMPXCHG`;
- an invalid operand role, such as an immediate destination or an `EA`
  operand outside `LEA`;
- a third explicit memory operand;
- for a vector instruction, a reserved VOP, reserved or nonmatching VEXT type,
  nonzero reserved VEXT bits, an invalid vector operand tag, or a mask tag in
  an invalid position (Volume 3);
- for system instructions, an unsupported operand tag or an unassigned
  control-register index (Volume 2).

For `LDCR`/`STCR`, an unassigned `imm32` index is a decode error and raises
`#UD` even under a false predicate. An unassigned index supplied in a
`reg32` is an execution-time check and is suppressed by a false predicate.

Decoders MUST validate the complete instruction, including a false-predicate
instruction, because its length must be known before it can be skipped.
A valid encoding with a false predicate does not raise a data-dependent
exception. An incomplete instruction at the end of a mapped page produces an
instruction-fetch `#PF`, not padding.

## SIMD exceptions

SIMD instructions add the following architectural cases. They are precise and
save no vector register, mask, or `VFP_CSR` state automatically.

- `#UD`: invalid vector encoding, type, operand role, or immediate control.
  Validation occurs before the predicate and before the `SIMD_EN` check.
- `#VC` (vector 6): a valid, predicate-true SIMD state access of any kind
  while `CMS.SIMD_EN=0`. The list includes vector loads/stores, mask and
  comparison operations, and `LDCR`/`STCR` access to `VFP_CSR` or `VMASK`.
  `#VC` has error code zero and is not software-invocable.
- `#GP`: a SIMD vector memory operand that is not 64-byte aligned or whose
  64-byte block crosses a page boundary. The alignment/page-containment check
  occurs before paging.
- `#PF`: an aligned SIMD memory operand whose page is not accessible.
- `#DE`: a vector integer divide/remainder lane has a zero divisor, or a
  `VDIVQ` lane has signed quotient overflow (`VDIVR` of `MIN_INT ÷ −1` returns
  zero without overflow). The destination vector is unchanged and the lowest
  failing lane and reason are encoded in `TRAP_CAUSE[31:8]`.
- `#FP` is not raised by SIMD floating-point. IEEE exceptional behavior is
  recorded only in the sticky flags of `VFP_CSR`.

The priority for a SIMD instruction is: complete decode `#UD`; evaluate the
predicate; false predicate is a NOP; then `#VC` for disabled SIMD; then the
`#GP` alignment/page-containment check; then `#PF`; then execution and
integer `#DE` if applicable. Full semantics are in Volume 3.

## Debug exception

Vector 5 is `#DB`. It has no error code. `#DB` is delivered as a synchronous
exception through gate 5 and uses the normal hardware trap-entry state
defined in Volume 2. Its sources are:

- a CPL 3 debug event while `CMS.DBG_EN=1`: single-step, read/write data
  breakpoint, or execute breakpoint;
- software `BP` (opcode `E0H`) or `INT 5`, which are ordinary software traps
  governed by gate 5's DPL and are not disabled by `CMS.DBG_EN`.

For a debug event, `TRAP_EIP` is the next instruction after a single-step or
data-breakpoint trap, or the instruction address for an execute breakpoint.
Hardware sets `DBG_STATUS` to the event causes. A `BP`/`INT 5` trap writes
zero to `DBG_STATUS` and saves the next instruction in `TRAP_EIP`. Debug
events occur only at CPL 3 and are defined in [Debug Support](volume2/05-debug-support.md#debug-support).

## Divide and remainder errors

`#DE` is raised as follows:

- `DIV`: divisor is zero; the unsigned 32-bit quotient always fits;
- `REM`: divisor is zero;
- `IDIV`: divisor is zero or the signed quotient is outside
  `[−2^31, 2^31−1]` (overflow case `−2,147,483,648 / −1`);
- `IREM`: divisor is zero only; `INT_MIN IREM −1` returns zero.

A dword divide/remainder instruction first decodes and obtains its sources.
Invalid encoding or width raises `#UD`; an unavailable memory source raises
`#PF`; otherwise the arithmetic check raises `#DE`. On `#DE`, destination,
sources, and all flags are unchanged; no quotient or remainder is partially
written. A false predicate suppresses zero-divisor and overflow checks.

## General-protection exception

For the base integer instruction set, `#GP` is raised when `CMPXCHG` has a
memory destination whose effective
address is not a multiple of four. The locked dword must be naturally
aligned. The fault occurs before any memory write, before the destination or
expected register is updated, and before a successful atomic completion.

Alignment of the locked destination is checked before paging, so a
misaligned destination raises `#GP` even if its page is also unmapped or
otherwise inaccessible. It is also checked before reading a memory `newSrc`,
so the destination's alignment rule has priority over a possible `#PF` on
that second memory source.

In the complete architecture, `#GP` is also the exception for insufficient
privilege, a write to a read-only control register, an invalid or disabled
gate that cannot satisfy a software `INT`, and an `IRET` that would raise
privilege. Those causes are defined in Volume 2.

## Page-fault exception

`#PF` is raised when an instruction fetch or a required data access cannot
be completed under the paging translation and access rules. This includes a
non-present page, a permission violation, and a multi-byte operand extending
past `FFFFFFFFH`. An implementation MAY detect the fault before or during
the access, but it MUST present the architectural state below. Volume 2
defines the page-fault error code in `TRAP_CAUSE` and the faulting address
in `PF_ADDR`.

For an instruction fetch, saved `EIP` is the address of the unfetchable
instruction or prefix. If a preceding instruction transferred control to that
address, the transfer has completed; the fault does not undo the branch,
call, or return.

For a true-predicate memory-destination `CMPXCHG`, the dword must permit a
write regardless of whether the comparison succeeds. A read-only or
otherwise non-writable destination raises `#PF` even when the old destination
would not equal `rExpected`. A misaligned destination raises `#GP` first.

## Multi-memory access order

An instruction may have at most two explicit memory operand slots. For an
ordinary non-`CMPXCHG` instruction executing with a true predicate:

1. memory sources are read in their source order (`src1`, then `src2`);
2. all source reads complete before the result is written;
3. a memory destination is written after all source reads and result
   calculation, except that a shift or rotate with a zero masked count
   leaves its destination and flags unchanged and performs no destination
   write (its sources are still read);
4. if the destination address is also a source address, it is still a
   separate source read and a separate later destination write;
5. a fault on any required read or write leaves all general registers,
   flags, and data memory unchanged. Page-walk A/D updates are metadata and
   may already have been made; see Volume 2.

The access order is architectural; implementations may forward or coalesce
internal work only when the observable results and fault behavior are
identical. A `PUSH` memory source is read before the implicit stack write;
a `POP` destination address is computed after the stack-pointer increment as
stated in its entry; `CALL` reads a memory target before pushing the return
address. These stack accesses retain their precise-fault results.

For `CMPXCHG`, the locked destination is handled as a single atomic
read-modify-write. Operand evaluation order is:

1. validate encoding, width, and operand roles and check that there are at
   most two memory slots;
2. evaluate the predicate;
3. if the destination is memory, check its natural alignment (`#GP`) before
   any paging check;
4. read a memory `newSrc` if present, in its source position, before the
   locked destination event;
5. perform the locked destination read-compare-conditional-write, which
   requires destination write permission on both outcomes (`#PF` if
   unavailable).

If `newSrc` is memory and `dst` is memory, those are the two allowed memory
slots. The `newSrc` read is not part of the locked destination event; a
concurrent change between it and the locked destination is possible. The
locked destination remains the only atomic operation.

## Fault precision

All base exceptions are synchronous and precise. The faulting instruction
does not partially complete; trap delivery additionally records the cause and
saves the minimal return state in the control registers defined in Volume 2.
Hardware A/D updates performed during page translation are not data-memory
writes and are not rolled back by a later fault. A faulting instruction may
therefore leave leaf `A` and/or `D` set in entries it translated before the
fault; its general-register, EFLAGS, and data-memory effects are still
suppressed.

- On `#UD`, general-register, EFLAGS, and data-memory state are unchanged;
  page-walk A/D metadata may have been updated during instruction fetch.
  `TRAP_EIP` identifies the first byte of the invalid instruction or prefix.
- On `#DE` or `#GP`, general-register, EFLAGS, and data-memory state are
  unchanged. Page-table A/D bits may already have been set by translations
  performed before the fault.
- For a non-control instruction, a `#PF` raised while performing a true
  predicate's instruction leaves general registers, flags, and data memory
  unchanged, apart from page-walk A/D metadata. This includes instructions
  with two memory operands.
- A false predicate suppresses source reads, destination writes, stack
  updates, lock acquisition, data page faults, `#GP`, and `#DE` from the
  skipped instruction, and for system instructions it suppresses an
  unassigned-index `#UD` whose index comes from a register. It does not
  suppress `#UD` from invalid encoding, width, or memory count, or `#PF`
  from fetching instruction bytes.
- A fault on fetching the target instruction after a completed `JMP`, `CALL`,
  or `RET` does not undo that completed transfer. `TRAP_EIP` is the target.

This precision rule describes architectural state presented to the handler;
it does not require any particular pipeline, checkpoint, or rollback
mechanism.

## Detection priority

For a single instruction, architectural priority is:

1. fetch and decode the optional prefix, opcode, every operand tag, every
   address descriptor, displacement, and immediate; validate all reserved
   fields, widths, operand roles, and the memory-slot limit;
2. evaluate the predicate, if present, from current EFLAGS;
3. if the predicate is false, advance `EIP` past the complete valid encoding
   and perform no other architectural action;
4. for a true predicate, perform required operand reads in the order above,
   including destination alignment checks for memory `CMPXCHG`; calculate
   the result and raise `#DE` when applicable;
5. commit the architectural result.

Step 1 produces `#UD` before a predicate can skip an invalid target. Step 4
produces `#GP` for a misaligned locked destination, `#PF` for an unavailable
required memory access (including destination write permission on either
`CMPXCHG` outcome), and `#DE` only after a valid divisor is available. The
commit step does not raise a base synchronous exception. This ordering is
deterministic and does not depend on speculative execution.

## Atomicity and memory ordering

The base data-memory model is sequentially consistent. Every completed
ordinary byte or dword read, ordinary write, and locked memory `CMPXCHG`
appears in one total order consistent with each execution context's program
order. For `CMPXCHG`, comparison, destination update, expected-register
update, and flag update correspond to one atomic memory event. No other
observer can see a destination changed while the atomic event is incomplete.

A register-destination `CMPXCHG` has no shared-memory effect and is not
locked. A normal instruction with two memory operands, including repeated
same-address `ADD [EA],rS,[EA]`, is not automatically atomic. There is no
unlocked memory variant of `CMPXCHG`, no standalone `LOCK` prefix, and no
load-linked/store-conditional primitive in this revision.

Vector block accesses are non-atomic and follow the byte-component ordering
defined in Volume 3: a 64-byte vector load or store is an ordered sequence of
independent byte accesses in ascending address order, each in the ordinary
sequential-consistency order. The `VLDBCST` element read follows the same
byte-component rule for its selected element.

## Trap delivery

Each exception is delivered through a vector gate defined in Volume 2.
Hardware saves only the return EIP, the old CPL, and the old GIE in
`TRAP_EIP`, `CMS.RET_CPL`, and `CMS.SAVED_GIE`; it records the vector and
error code in `TRAP_CAUSE`, and changes `EIP`, `CPL`, and `GIE` according
to the gate. It does not push a stack frame and does not save `rSP`, EFLAGS,
or general registers. The operating-system handler is responsible for those
items. A disabled or invalid gate for a synchronous exception results in a
fatal processor state.
