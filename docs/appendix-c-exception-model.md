# Appendix C — Exceptions and Faults {#appendix-c}

This appendix consolidates the synchronous exception behavior, atomic
access rules, and base memory ordering of revision 0.2.0. The descriptor
layout and exception-delivery mechanism are reserved for the
system-programming volume.

## Base exception set

| Name | Vector | Architectural cause |
|:---|:---:|:---|
| `#DE` | 0 | Division or remainder error in `DIV`, `REM`, `IDIV`, or `IREM` |
| `#UD` | 6 | Invalid or reserved instruction encoding |
| `#GP` | 13 | Misaligned locked memory `CMPXCHG` |
| `#PF` | 14 | Page fault on an instruction fetch or data access |

No other synchronous exception is produced by a base integer instruction
in this edition. In particular, there is no alignment exception for
ordinary loads and stores, no segment-limit fault, no task-state or gate
fault, no coprocessor exception, and no string restart state.

## Invalid-opcode exception

`#UD` is raised before any architectural state changes when the decoder
encounters:

- a primary opcode marked reserved in [Opcode Map](appendix-b-opcode-map.md#appendix-b);
- a second predicate prefix or a prefix with no following complete opcode;
- a reserved or nonzero ModR/M `reg` extension, including failure of a
  required `/0`;
- a nonzero reserved RX bit, or a nonzero RX extension field for a field
  that is not a live selector;
- a nonzero R3 reserved field for `CMPXCHG`;
- `LEA` with `mod = 11`, or a `BSWAP` form that is not `/0` register-direct;
- a reserved encoding of a flag-register form or any other defined group.

The decoder also treats an incomplete instruction at the end of a mapped
page as an instruction-fetch fault: fetching the missing bytes raises
`#PF` rather than inventing padding bytes. Decode validity is checked even
when the predicate would be false, because the instruction length must be
known before it can be skipped. A valid encoding with a false predicate
does not raise a data-dependent exception.

## Divide and remainder errors

`#DE` is raised as follows:

- `DIV`: divisor is zero; the unsigned 32-bit quotient always fits;
- `REM`: divisor is zero;
- `IDIV`: divisor is zero or the signed quotient is outside
  `[−2^31, 2^31−1]` (the overflow case is `−2,147,483,648 / −1`);
- `IREM`: divisor is zero only; `INT_MIN IREM −1` returns zero without
  raising `#DE`.

The divide or remainder instruction first decodes and obtains its source
operand. An invalid encoding raises `#UD`; an ineligible or unavailable
memory operand raises `#PF`; otherwise the arithmetic check raises `#DE`.
On `#DE`, the destination, the divisor, and all flags are unchanged. No
quotient or remainder is partially written. A false predicate suppresses
the zero-divisor and overflow checks along with the result.

## General-protection exception

`#GP` is raised only when `CMPXCHG` has a memory destination whose effective
address is not a multiple of four. The locked dword must be naturally
aligned. The fault occurs before any memory write, before the destination
or expected register is updated, and before a successful atomic completion.
The fault is deterministic: alignment is checked on the 32-bit effective
address before the memory access. Alignment is checked before paging, so a
misaligned address raises `#GP` even if its page is also unmapped or
otherwise inaccessible.

## Page-fault exception

`#PF` is raised when an instruction fetch or a required data access cannot
be completed under the paging translation and access rules. This includes
a non-present page, an access that violates the page's permission, and a
multi-byte operand that extends past `FFFFFFFFH`. An implementation MAY
detect the fault before or during the access, but it MUST present the
architectural state below. The format of a page-fault error code and the
registers describing the faulting address are reserved for the
system-programming volume.

For an instruction fetch, the saved `EIP` is the address of the unfetchable
instruction or prefix. If a preceding instruction transferred control to
that address, the transfer itself has completed; the fault does not undo
the branch, call, or return.

For a true-predicate memory-destination `CMPXCHG`, the dword must permit a
write regardless of whether the comparison succeeds. A read-only or
otherwise non-writable page raises `#PF` even when the old destination
would not equal `rExpected`. An alignment failure on that address raises
`#GP` first, as described above.

## Fault precision

All base exceptions are synchronous and precise.

- On `#UD`, all architectural register state and memory state are unchanged.
  The saved context identifies the first byte of the invalid instruction or
  prefix.
- On `#DE` or `#GP`, all architectural register state, flags, and memory
  state are unchanged.
- For a non-control instruction, a `#PF` raised while performing a true
  predicate's instruction leaves all architectural registers, flags, and
  memory unchanged. Some instructions perform multiple memory accesses or a
  read-modify-write, such as `PUSH` or the memory-destination form of
  `CMPXCHG`; they still present the complete instruction as unexecuted on
  such a fault.
- A false predicate suppresses data reads, writes, stack-pointer updates,
  lock acquisition, data page faults, `#GP`, and `#DE` from the skipped
  instruction. It does not suppress `#UD` from invalid encoding or `#PF`
  from fetching the instruction bytes themselves.
- A fault on fetching the target instruction after a completed `JMP`,
  `CALL`, or `RET` does not undo that completed transfer. The saved `EIP`
  is the target address.

This precision rule describes the architectural state presented to the
exception handler; it does not require an implementation to use any
particular pipeline, checkpoint, or rollback mechanism.

## Detection priority

For a single instruction, the architectural priority is:

1. fetch and decode the optional prefix, opcode, RX, R3, ModR/M, SIB, and
   immediate fields; validate all reserved and extension rules;
2. evaluate the predicate, if present, from the current EFLAGS;
3. if the predicate is false, advance `EIP` past the complete valid
   encoding and perform no other architectural action;
4. for a true predicate, perform required operand reads, alignment checks,
   and effective-address checks; perform the arithmetic check and produce
   `#DE` when applicable;
5. commit the instruction's architectural result.

Step 1 produces `#UD` before any data access and before a predicate can
skip an invalid target. Step 4 produces `#GP` for a misaligned locked
`CMPXCHG` before its memory access, `#PF` for an unavailable required
memory access (including the write-permission check on either `CMPXCHG`
outcome), and `#DE` only after a valid divisor has been obtained. Alignment
is checked before paging. The commit step does not raise a base synchronous
exception. This ordering is deterministic and does not depend on
speculative execution.

## Atomicity and memory ordering

The base data-memory model is sequentially consistent. Every completed
ordinary dword or byte read, ordinary write, and locked memory `CMPXCHG`
appears in one total order consistent with each execution context's
program order. For `CMPXCHG`, the comparison, conditional destination
update, expected-register update, and flag update correspond to one atomic
read-modify-write event from the point of view of memory. No other observer
can see a state in which the memory destination changed but the atomic
event did not complete.

A register-destination `CMPXCHG` has no shared-memory effect and is not
locked. There is no unlocked memory form, no standalone `LOCK` prefix, and
no weaker load-linked/store-conditional facility in this revision.

## System-programming boundary

The handlers for these exceptions, the stack on which their context is
saved, privilege transitions, and gate descriptors are defined only by the
future system-programming volume. This appendix defines causes and
fault guarantees of base instructions, not the system software interface
for delivering an exception.
