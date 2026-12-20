# Programming Model

This chapter defines the state and operating assumptions visible to a
program that uses the base integer instructions. It establishes the
architectural direction for paging and privilege, but does not define the
privileged system interface.

## Execution state

The base architectural state consists of:

- eight general-purpose registers: `EAX`, `ECX`, `EDX`, `EBX`, `ESP`,
  `EBP`, `ESI`, and `EDI`;
- the instruction pointer `EIP`;
- the flags register `EFLAGS`;
- the 32-bit flat virtual address space, including memory and page-mapped
  state.

There are no segment registers, descriptor caches, selector registers, or
hidden segment bases. An implementation may have additional
microarchitectural state, but that state MUST NOT change architectural
results.

The architecture is little-endian. A dword stored at address `A` has its
least significant byte at `A` and its most significant byte at `A + 3`.
Registers are not byte-addressed; bit 0 is the least significant bit and
bit 31 is the most significant bit.

## Address space and paging

NeoCISC32 defines a single, flat, 32-bit virtual address space of
4,294,967,296 bytes. Byte addresses run from `00000000H` through
`FFFFFFFFH`. There is no segmentation stage, no segment-relative offset,
and no privilege-dependent segment hidden state.

The architecture is paged. A virtual address produced by an effective
address or by `EIP` is translated through a paging mechanism before
physical memory is accessed. The page-table format, translation control,
permission checks, and address-translation instructions are part of the
system-programming interface and are reserved for a later volume. This
edition uses `#PF` (page fault) as the architectural fault for a virtual
memory access or instruction fetch that cannot be completed by that
mapping.

Effective-address arithmetic is modulo 2^32. The resulting 32-bit value is
the virtual address of the first byte of the operand. A multi-byte operand
occupies consecutive virtual addresses in increasing order. If the operand
would extend past `FFFFFFFFH`, the access raises `#PF`; it does not wrap to
address `00000000H`. Stack-pointer and index-register updates are ordinary
32-bit modulo-2^32 arithmetic and do wrap.

Unaligned byte and dword operands are architecturally supported. An
unaligned dword may cross a page boundary; every byte must be accessible
for the access to succeed, otherwise `#PF` is raised. No alignment
exception exists in this edition. Implementations MAY perform an unaligned
access in one or several physical memory operations, provided the
architectural result and fault behavior are preserved.

Instruction fetch uses the same virtual address space and paging rules as
data access. Instruction bytes have no required alignment.

## Privilege levels

The architecture provides four two-bit privilege levels, conventionally
called rings 0 through 3. The current privilege level is a two-bit
architectural value.

| Level | Conventional role | Portable use |
|:---|:---|:---|
| Ring 0 | Kernel | Kernel and privileged system software |
| Ring 1 | Supervisor-reserved | Implementation- or supervisor-defined use |
| Ring 2 | Supervisor-reserved | Implementation- or supervisor-defined use |
| Ring 3 | User | User application software |

Portable software MUST use ring 0 for kernel-mode code and ring 3 for
user-mode code. Rings 1 and 2 are reserved for supervisor software and are
not required user-visible execution environments of a compliant
implementation. A system that exposes rings 1 or 2 MUST document their
use; a portable program MUST NOT rely on them.

All base integer instructions in this edition are available at every
privilege level, subject to paging permissions on their memory operands.
The mechanisms for changing privilege level, delivering exceptions, and
executing privileged instructions belong to the system-programming
interface and are reserved for a later volume.

## Data representation

The base instruction set uses two operand widths, named *byte* and
*dword*:

| Type | Width | Range as unsigned | Range as signed |
|:---|:---:|:---|:---|
| Byte | 8 bits | 0 through 255 | −128 through 127 |
| Dword | 32 bits | 0 through 4,294,967,295 | −2,147,483,648 through 2,147,483,647 |

Signed integers use two's-complement representation. Addition,
subtraction, negation, multiplication, and division interpret operand bits
according to the instruction definition; the bits themselves have no
intrinsic signedness. Addresses and effective-address components are
32-bit values.

There is no 16-bit operand type. The term *word* is avoided in this manual
when an operand width is meant, because it denotes 16 bits in the Intel
80386 tradition. Software that needs a 16-bit quantity represents it with
bytes or with a dword whose upper bits it manages explicitly. There are no
packed or unpacked decimal data formats and no binary-coded decimal
adjustment instructions.

A conditional result produced by `SETcc` is a byte containing `00H` or
`01H`. All other multi-byte integers, addresses, displacements, and
immediates in memory use the little-endian byte order.

## General-purpose registers

The general register file contains eight 32-bit registers. Each register
has a low-byte alias that accesses bits 7:0 of the same register. A write
to a low-byte alias replaces only those eight bits; bits 31:8 are
unchanged. A write to a dword register replaces all 32 bits.

| Code | Dword register | Low-byte alias |
|:---:|:---|:---|
| 0 | `EAX` | `AL` |
| 1 | `ECX` | `CL` |
| 2 | `EDX` | `DL` |
| 3 | `EBX` | `BL` |
| 4 | `ESP` | `SPL` |
| 5 | `EBP` | `BPL` |
| 6 | `ESI` | `SIL` |
| 7 | `EDI` | `DIL` |

The register code is the same in opcodes, ModR/M fields, and SIB fields
for byte and dword operations. There are no high-byte aliases analogous to
`AH`, `CH`, `DH`, or `BH`. In particular, register code 4 always selects
`ESP` or its low byte `SPL`; it never selects a high byte of another
register.

The names `SPL`, `BPL`, `SIL`, and `DIL` are ordinary low-byte aliases in
NeoCISC32. They are not conditional on a mode or prefix.

`ESP` is the architectural stack pointer and also a general-purpose
register. It may be used in any address expression or integer operation,
but `PUSH`, `POP`, `CALL`, `RET`, `PUSHAD`, `POPAD`, and `LEAVE` use it
implicitly as described in their reference entries. `EBP` has no implicit
role in addressing unlike the 80386; it is solely a general-purpose
register unless an instruction names it in `LEAVE`.

## Instruction pointer

`EIP` is a 32-bit register holding the virtual address of the current
instruction. It is not a general-purpose register and has no register
code. An instruction fetch begins at the value of `EIP`; the decoder reads
as many bytes as the instruction format requires and advances `EIP` to the
address immediately following the final byte.

Relative displacements and `LOOP`-family targets are added to the address
of the next instruction using 32-bit arithmetic and sign extension of the
displacement. Thus a displacement of −5 branches five bytes before the
next instruction. Control-transfer instructions assign a new 32-bit value
to `EIP`; all other instructions advance it sequentially. The address
computation of the next instruction wraps modulo 2^32 before the fetch is
checked against paging.

## Flags register

`EFLAGS` is a 32-bit register. Only the following bits are implemented in
this edition:

| Bit | Name | Meaning |
|:---:|:---|:---|
| 0 | `CF` | Carry flag |
| 2 | `PF` | Parity flag |
| 4 | `AF` | Auxiliary carry flag |
| 6 | `ZF` | Zero flag |
| 7 | `SF` | Sign flag |
| 10 | `DF` | Direction flag |
| 11 | `OF` | Overflow flag |

All other bits are reserved and read as zero. Writes through `POPFD`
ignore them. The flag positions are retained for continuity with the
programmer's model of the 80386; unused statuses from the 80386 are not
defined. No system control flag is implemented in this edition.

The status flags summarize the last result as defined in
[Flag-Setting Rules](appendix-a-flag-rules.md#flag-setting-rules):

- `CF` records an unsigned carry or borrow, or the bit rotated or shifted
  out by a rotate or shift.
- `PF` is set when the low eight bits of the result contain an even number
  of one bits.
- `AF` records carry out of, or borrow into, bit 3 of an arithmetic result.
- `ZF` is set when the result is zero.
- `SF` is a copy of the most significant bit of the result (bit 7 for a
  byte operation and bit 31 for a dword operation).
- `DF` selects the pointer update direction for string instructions:
  `DF = 0` increments, and `DF = 1` decrements.
- `OF` records signed arithmetic overflow or the defined single-bit
  shift/rotate overflow condition.

`DF` is not modified by arithmetic or logical instructions. Conversely,
`CF`, `PF`, `AF`, `ZF`, `SF`, and `OF` are not modified merely by changing
`DF`. An instruction's *Flags Affected* section is authoritative for the
flags it changes.

This edition defines every flag result. If an instruction leaves a flag
unchanged, it retains its previous value; if it clears or sets a flag,
the specified value is observable. There are no undefined flag outputs.

## Stack

The stack is a full-descending stack in the flat virtual address space.
`ESP` points to the lowest-addressed dword currently on the stack.
`PUSH` subtracts four from `ESP` and stores a dword at the new address;
`POP` reads a dword at the old `ESP` and then adds four. Stack operations
wrap `ESP` modulo 2^32 as ordinary 32-bit address arithmetic; the memory
access itself is still subject to the multi-byte boundary and paging rules
above. There is no stack segment and therefore no stack-segment limit or
stack-selector state.

Only dword stack operands exist. A byte value can be placed on the stack
by extending it in software to a dword before `PUSH`. The calling
convention that decides argument order, register preservation, and stack
alignment is software-defined and is not part of this architecture.

`CALL` pushes the 32-bit address of the following instruction; this is a
near call only. Far calls, far returns, call gates, and privilege
transitions on call are not part of the base architecture. `RET imm32`
adds an unsigned immediate to `ESP` after removing the return address, so
it can release caller-pushed dwords.

`PUSHAD`, `POPAD`, and `LEAVE` define explicit multi-register stack rules.
Their exact operation, including the saved original `ESP` slot and the
order of updates, is specified in their instruction entries.

## Exceptions and faults

The base instructions can produce three synchronous exceptions:

| Name | Vector | Cause |
|:---|:---:|:---|
| `#DE` | 0 | Division error from `DIV` or `IDIV` |
| `#UD` | 6 | Invalid or reserved opcode or encoding |
| `#PF` | 14 | Page fault on an instruction fetch or data access |

An exception caused by a base instruction is a fault: `EIP` in the saved
context identifies the instruction that raised it. If a non-string
instruction raises `#UD`, `#DE`, or `#PF` while executing, all
architectural register state, flags, and memory state remain as they were
before that instruction. For a string instruction, the restart state is
defined in [String Operations](04-instruction-set-overview.md#string-operations). A `#PF` raised on
fetching the next instruction after a completed branch, call, or return
does not undo that completed transfer; the saved `EIP` is the new target.

The saved context layout, handler lookup, gate format, and method of
returning from an exception are part of the system-programming interface.
No program can resume after an exception using only instructions in this
edition. `#DE` and `#UD` leave all flags unchanged because the faulting
instruction does not complete. A successful `DIV` or `IDIV` clears the
status flags as listed in its entry.

Asynchronous interrupts, single-step traps, debug exceptions, and
privilege violations are not produced or delivered by the base
instructions. Their definitions belong to later volumes. The absence of
an interrupt-enable flag from `EFLAGS` in this edition reflects that
boundary.

## Deterministic execution

For a given architectural state and a defined instruction encoding, the
architectural result of a base instruction is fully determined. This
includes the result when a shift or rotate count is zero or larger than
the operand width, when a bit-scan source is zero, when a bit index is
greater than 31, when `POP` names `ESP`, and when effective-address or
stack arithmetic wraps. The relevant entry defines each case.

The implementation is free to use any translation, caching, prefetching,
or execution technique that preserves these architectural results. Timing
and microarchitectural state are not specified in this volume.
