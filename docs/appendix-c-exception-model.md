# Appendix C — Exceptions and Faults {#appendix-c}

This appendix consolidates the synchronous exception behavior of the base
integer instructions. The numeric vectors are part of the architectural
model, but the descriptor layout and exception-delivery mechanism are
reserved for the system-programming volume.

## Base exception set

| Name | Vector | Architectural cause |
|:---|:---:|:---|
| `#DE` | 0 | Division error from `DIV` or `IDIV` |
| `#UD` | 6 | Invalid or reserved instruction encoding |
| `#PF` | 14 | Page fault on an instruction fetch or data access |

No other synchronous exception is produced by a base integer
instruction in this edition. The base ISA does not define `#BP`, `#OF`,
`#BR`, `#NM`, `#TS`, `#NP`, `#SS`, `#GP`, `#MF`, `#AC`, or alignment
exceptions for these instructions. In particular:

- There is no real-address-mode or virtual-8086 exception behavior
  because neither mode exists.
- There is no segment-limit, selector, task-state, or call-gate fault
  because no such state or transfer exists.
- There is no alignment fault; unaligned byte and dword accesses are
  architecturally defined.
- There is no floating-point or coprocessor exception in the base set.
- Debug exceptions, single-step traps, and asynchronous interrupts
  require system state not defined in this edition.

## Invalid-opcode exception

`#UD` is raised before any architectural state changes when the decoder
encounters any of the following:

- a primary opcode marked reserved in [Opcode Map](appendix-b-opcode-map.md#appendix-b);
- a reserved or nonzero ModR/M `reg` extension, including failure of a
  required `/0`;
- a register code in a bit-scan, bit-test, multiply, or divide group that
  is reserved by that group;
- `LEA` with ModR/M `mod = 11`;
- a string-group opcode with a string-control byte whose bits 7:6 are
  not zero, whose operation value is 5–7, or whose repeat mode is not
  accepted for that operation.

The decoder also treats an incomplete instruction at the end of a mapped
page as an instruction-fetch fault: fetching the missing bytes raises
`#PF` rather than inventing padding bytes. The architectural instruction
length is determined by the opcode fields; bytes following the
instruction are never consumed as an extension unless the opcode defines
them.

## Divide-error exception

`#DE` is raised by `DIV` when the source divisor is zero or when the
unsigned quotient of `EDX:EAX` by the source exceeds `FFFFFFFFH`.
`IDIV` raises `#DE` when the divisor is zero or the signed quotient of
`EDX:EAX` by the source lies outside `[−2^31, 2^31 − 1]`. The signed
overflow case includes `−2,147,483,648 / −1`.

The divide instruction must first decode and obtain its source operand.
An invalid encoding raises `#UD`; a page fault while reading a memory
divisor raises `#PF`; otherwise the arithmetic check raises `#DE`. On
`#DE`, `EAX`, `EDX`, and all flags are unchanged. No quotient or remainder
is partially written.

## Page-fault exception

`#PF` is raised when an instruction fetch or a data access cannot be
completed under the paging translation and access rules. This includes a
non-present page, an access that violates the page's permission, and a
multi-byte operand that extends past `FFFFFFFFH`. An implementation MAY
detect the fault before or during the access, but it MUST present the
architectural state described below. The format of a page-fault error
code and the registers that describe the faulting address are reserved
for the system-programming volume.

For an instruction fetch, the saved `EIP` is the address of the
unfetchable instruction. If a preceding instruction transferred control
to that address, the transfer itself has completed; the fault does not
undo the branch, call, or return.

## Fault precision

All base exceptions are synchronous and precise.

- On `#UD` or `#DE`, all architectural register state and memory state
  are unchanged. A `#UD` saved context identifies the first byte of the
  invalid instruction.
- For a non-string instruction, a `#PF` raised while performing the
  instruction leaves all architectural registers, flags, and memory
  unchanged. Some instructions access more than one memory location,
  such as the multiple accesses of `POPAD` or `PUSHAD`, or the
  memory-destination form of `XCHG`; they still present the complete
  instruction as unexecuted on such a fault.
- For a string instruction without a repeat mode, a fault in its single
  iteration leaves all architectural state unchanged.
- For a repeated string instruction, the rules in
  [String Operations](04-instruction-set-overview.md#string-operations) apply: completed iterations are
  committed, and a faulting iteration has no partial architectural
  effect. `EIP` identifies the repeated instruction, so a successful
  handler return retries from the next element using the updated `ECX`,
  indexes, flags, and memory.

This precision rule describes the architectural state presented to the
exception handler; it does not require an implementation to use any
particular pipeline, checkpoint, or rollback mechanism.

## Detection priority

For a single instruction, the architectural priority is:

1. decode and validate all opcode, ModR/M, SIB, and string-control fields;
2. perform required operand reads and all access checks, including write
   permission and address-range checks for memory destinations;
3. perform the arithmetic check and produce `#DE` when applicable;
4. commit the instruction's architectural result.

Step 1 produces `#UD` before any data access. Step 2 produces `#PF` if a
memory operand required by a valid encoding cannot be read or written.
Step 3 produces `#DE` only after a valid divisor has been obtained. All
fault checks are complete before step 4, because the commit step does
not itself raise a base synchronous exception. This ordering is
deterministic and does not depend on speculative execution.

## System-programming boundary

The handlers for these exceptions, the stack on which their context is
saved, privilege transitions, and gate descriptors are defined only by
the future system-programming volume. This appendix defines the causes
and application-visible fault guarantees of base instructions, not the
system software interface for delivering an exception.
