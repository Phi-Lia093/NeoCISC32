# Programming Model

This chapter defines the state and operating assumptions visible to a
program that uses the base integer instructions. It establishes the
architectural direction for paging and privilege, but does not define the
privileged system interface.

## Execution state

The base architectural state consists of:

- 32 general-purpose registers, `r0` through `r31`;
- the instruction pointer `EIP`;
- the independent flags register `EFLAGS`;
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
permission checks, and address-translation instructions are defined in
Volume 2. This volume uses `#PF` for a virtual memory access or instruction
fetch that cannot be completed by that mapping.

Effective-address arithmetic is modulo 2^32. The resulting 32-bit value is
the virtual address of the first byte of the operand. A multi-byte operand
occupies consecutive virtual addresses in increasing order. If the operand
would extend past `FFFFFFFFH`, the access raises `#PF`; it does not wrap to
address `00000000H`. General-register arithmetic, including `r2/rSP`
updates, wraps modulo 2^32.

Unaligned byte and dword operands are architecturally supported for
ordinary accesses. An unaligned dword may cross a page boundary; every byte
must be accessible for the access to succeed, otherwise `#PF` is raised.
No alignment exception exists for ordinary data accesses. The locked memory
form of `CMPXCHG` is the sole alignment-restricted data access: it requires
a naturally aligned dword and raises `#GP` otherwise.

Instruction fetch uses the same virtual address space and paging rules as
data access. Instruction bytes have no required alignment. The optional
predicate prefix is part of the instruction and is fetched and validated
like every other instruction byte.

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
privilege level, subject to paging permissions and the atomic access rules
on their memory operands. The mechanisms for changing privilege level,
delivering exceptions, and executing privileged instructions are defined in
Volume 2.

## Data representation

The base instruction set uses two operand widths, named *byte* and
*dword*:

| Type | Width | Range as unsigned | Range as signed |
|:---|:---:|:---|:---|
| Byte | 8 bits | 0 through 255 | −128 through 127 |
| Dword | 32 bits | 0 through 4,294,967,295 | −2,147,483,648 through 2,147,483,647 |

Signed integers use two's-complement representation. Addition,
subtraction, negation, multiplication, division, and remainder interpret
operand bits according to the instruction definition; the bits themselves
have no intrinsic signedness. Addresses and effective-address components
are 32-bit values.

There is no 16-bit operand type. The term *word* is avoided when an operand
width is meant. Software that needs a 16-bit quantity represents it with
bytes or with a dword whose upper bits it manages explicitly. There are no
packed or unpacked decimal formats and no binary-coded decimal adjustment
instructions.

All multi-byte integers, addresses, displacements, immediates, and address
descriptors in memory use the little-endian byte order. Single-byte fields,
including the optional predicate prefix and operand tag bytes, have no byte
order.

## General-purpose registers

The general register file contains 32 32-bit registers. Each register has a
low-byte alias that accesses bits 7:0 of the same register. A write to a
low-byte alias replaces only those eight bits; bits 31:8 are unchanged. A
write to a full register replaces all 32 bits.

| Code | Register | Low-byte alias | Code | Register | Low-byte alias |
|:---:|:---|:---|:---:|:---|:---|
| 0 | `r0` | `r0L` | 16 | `r16` | `r16L` |
| 1 | `r1` | `r1L` | 17 | `r17` | `r17L` |
| 2 | `r2` / `rSP` | `r2L` | 18 | `r18` | `r18L` |
| 3 | `r3` | `r3L` | 19 | `r19` | `r19L` |
| 4 | `r4` | `r4L` | 20 | `r20` | `r20L` |
| 5 | `r5` | `r5L` | 21 | `r21` | `r21L` |
| 6 | `r6` | `r6L` | 22 | `r22` | `r22L` |
| 7 | `r7` | `r7L` | 23 | `r23` | `r23L` |
| 8 | `r8` | `r8L` | 24 | `r24` | `r24L` |
| 9 | `r9` | `r9L` | 25 | `r25` | `r25L` |
| 10 | `r10` | `r10L` | 26 | `r26` | `r26L` |
| 11 | `r11` | `r11L` | 27 | `r27` | `r27L` |
| 12 | `r12` | `r12L` | 28 | `r28` | `r28L` |
| 13 | `r13` | `r13L` | 29 | `r29` | `r29L` |
| 14 | `r14` | `r14L` | 30 | `r30` | `r30L` |
| 15 | `r15` | `r15L` | 31 | `r31` | `r31L` |

The register code is the same in register operand tags and in the base and
index fields of memory address descriptors. There are no high-byte aliases
analogous to `AH`, `CH`, `DH`, or `BH`.

`r2` and `rSP` are two assembly names for register code 2. `rSP` does not
have a separate encoding and does not change the meaning of `r2` in general
instructions. `r2` is a full general register; `PUSH`, `POP`, `CALL`, and
`RET` use it as the architectural stack pointer. `r2L` is the low-byte
alias of `r2`.

All other registers are symmetric general registers. In particular:

- there is no fixed accumulator for multiplication, division, comparison-
  exchange, or any other instruction;
- there is no implicit high-half register for multiplication or division;
- there is no implicit counter register for loops or shifts;
- there is no implicit source or destination index register.

## Implicit architectural registers

After revision 0.5.0, the only implicit general-register operands are:

| Register | Instructions | Role |
|:---|:---|:---|
| `r2` / `rSP` | `PUSH`, `POP`, `CALL`, `RET` | Stack pointer; `PUSH`/`CALL` decrement it, `POP`/`RET` increment it |
| `EIP` | All instruction fetch and control transfers | Instruction pointer; not encodable as a GPR |

`EFLAGS` is updated implicitly by arithmetic and comparison instructions
and is tested implicitly by a predicate prefix. It is an independent
register and may also appear as an explicit operand of `MOV`. There are no
other implicit GPR operands.

## Instruction pointer

`EIP` is a 32-bit register holding the virtual address of the current
instruction. It is not part of the general register file and has no
register code. It remains implicit in this revision to keep the privilege
and MMU interface simple.

An instruction fetch begins at the value of `EIP`. If a predicate prefix is
present, `EIP` points to the prefix byte. The decoder reads the prefix, the
opcode, and the operand descriptors and advances `EIP` to the address
immediately following the final byte of the complete instruction. A false
predicate does not change the size of the instruction: execution continues
after the whole prefixed instruction.

Relative displacements are always computed from the address of the next
instruction after the complete instruction, including any predicate prefix.
The arithmetic wraps modulo 2^32 before the fetch is checked against
paging. Control-transfer instructions assign a new 32-bit value to `EIP`;
all other instructions advance it sequentially.

## Flags register

`EFLAGS` is an independent 32-bit register. It is not one of `r0`–`r31`
and has no low-byte alias. Only the following bits are implemented:

| Bit | Name | Meaning |
|:---:|:---|:---|
| 0 | `CF` | Carry flag |
| 1 | `PF` | Parity flag |
| 2 | `ZF` | Zero flag |
| 3 | `SF` | Sign flag |
| 4 | `OF` | Overflow flag |

All other bits are reserved and read as zero. Writes to them are ignored.
The auxiliary carry flag `AF` and direction flag `DF` of revision 0.1.0 are
removed. The defined flag mask is:

```text
DEFINED_FLAGS_MASK = 0000001FH
```

The status flags summarize the last result as defined in
[Flag-Setting Rules](appendix-a-flag-rules.md#flag-setting-rules):

- `CF` records an unsigned carry or borrow, or the bit rotated or shifted
  out.
- `PF` is set when the low eight bits of the result contain an even number
  of one bits.
- `ZF` is set when the result is zero.
- `SF` is a copy of the most significant bit of the result (bit 7 for a
  byte operation and bit 31 for a dword operation).
- `OF` records signed arithmetic overflow or the defined single-bit
  shift/rotate overflow condition.

### Explicit access to EFLAGS

EFLAGS is accessed explicitly only through these instructions. The general
instruction form is source-first: `src` is written before `dst`.

| Instruction | Effect |
|:---|:---|
| `CLF mask` | Clear each defined flag whose mask bit is one |
| `STF mask` | Set each defined flag whose mask bit is one |
| `RVF mask` | Reverse each defined flag whose mask bit is one |
| `MOV EFLAGS, dst` where `dst` is a dword register or memory | Copy the defined flags into the destination |
| `MOV src, EFLAGS` where `src` is a dword source | Load defined flags from the source |

The mask of `CLF`, `STF`, and `RVF` may be a dword register, memory dword,
or immediate. A sign-extended `imm8` is a short scalar immediate. Only bits
selected by `mask AND 0000001FH` take part in the operation. For example:

```text
CLF 1          ; clear CF
STF 10H        ; set OF
RVF 1          ; complement CF
```

The `MOV` forms do not calculate flags as a side effect of moving data.
Ordinary `MOV` forms whose destination is not EFLAGS leave EFLAGS unchanged;
`MOV EFLAGS, dst` reads the flags without changing them. In `MOV src, EFLAGS`,
EFLAGS receives the defined bits of the source value and the operation does
not compute or overwrite any other flags. `CLF`, `STF`, and `RVF` change only
the flags selected by their mask; they do not perform ordinary arithmetic
flag updates.

The ordinary arithmetic, comparison, bit, shift, multiply, divide, and
exchange instructions continue to update the relevant condition flags
automatically. `ADC` and `SBB` continue to use `CF` as a carry or borrow
input, and the optional predicate prefix and other conditional behaviors
test the current EFLAGS value. These automatic effects are part of the
semantics of those instructions, not additional explicit flag instructions.

## Stack

The stack is a full-descending stack in the flat virtual address space.
`r2/rSP` points to the lowest-addressed dword currently on the stack.
`PUSH` subtracts four from `r2` and stores a dword at the new address;
`POP` reads a dword at the old `r2` and then adds four. Stack operations
wrap `r2` modulo 2^32 as ordinary 32-bit address arithmetic; the memory
access itself is still subject to the multi-byte boundary, alignment, and
paging rules above.

Only dword stack operands exist. A byte value can be placed on the stack by
extending it in software to a dword before `PUSH`. The calling convention
that decides argument order, register preservation, and stack alignment is
software-defined and is not part of this architecture.

`CALL` pushes the 32-bit address of the following instruction; this is a
near call only. `RET` removes the return address, and `RET imm32` adds an
unsigned 32-bit immediate to `r2` after the pop. There are no far calls,
far returns, call gates, segment selectors, or hardware stack-switch
facilities. There is no `PUSHAD`, `POPAD`, `PUSHFD`, `POPFD`, `LEAVE`, or
`ENTER` instruction. Use ordinary `MOV`, `PUSH`, and `POP` sequences for
multi-register or flag save/restore operations.

## Predicate execution

Every instruction can be preceded by at most one predicate prefix. The
prefix supplies a condition code from the table in
[Instruction Encoding](03-instruction-encoding.md#condition-codes). The
instruction executes normally when the condition is true. When it is false,
the whole instruction is architecturally a no-op: no register, flag, or
memory content changes, no stack pointer is updated, and no data-dependent
exception is raised.

The predicate depends on the EFLAGS value before the instruction. The
instruction's own flag result, a new value loaded into EFLAGS, or a stack
pointer update is visible only after the predicate has been evaluated. The
prefix applies to exactly one following instruction. It is not a separate
instruction and has no mnemonic of its own.

## Memory ordering and atomic operations

The base architecture is sequentially consistent for ordinary data reads,
ordinary data writes, and the locked memory form of `CMPXCHG`. All observed
data accesses MUST be consistent with a single total order that respects
the program order of each execution context.

An instruction may name at most two memory operand slots. When a true
predicate executes such an instruction, its memory accesses are ordered by
the rules in [Exceptions and Faults](appendix-c-exception-model.md#appendix-c):
memory source reads occur in operand order, and a memory destination is
written after all source reads. A repeated address is a separate access
slot. Ordinary multi-memory instructions are not atomic; another execution
context may interleave between their individual reads and writes. A
memory-destination `CMPXCHG` is one atomic read-modify-write event in the
total order.

The memory destination of `CMPXCHG` MUST be a naturally aligned dword; a
misaligned locked access raises `#GP`. A register destination has no shared
memory effect and no alignment restriction. The complete operation is
all-or-nothing with respect to faults: a page fault, alignment fault,
invalid encoding, or false predicate cannot leave a partially completed
locked access.

No instruction in this revision provides weaker or stronger alternatives
to the locked memory `CMPXCHG`: there is no unlocked memory form, no
`LOCK` prefix, and no separate fence or load-linked/store-conditional
primitive. The ordering rules above are the complete base memory-ordering
commitment.

## Exceptions and faults

The base instructions can produce four synchronous exceptions. Vector 4 is
reserved for the future `#FP` floating-point exception and vector 5 is the
`#DB` debug exception defined in Volume 2; base instructions do not produce
either. Vectors 6–15 are reserved for future hardware exceptions.

| Name | Vector | Cause |
|:---|:---:|:---|
| `#DE` | 0 | Division or remainder error |
| `#UD` | 1 | Invalid operand tag, invalid width, three memory operands, or another reserved encoding |
| `#GP` | 2 | Misaligned locked memory `CMPXCHG`, or a privileged/gate access violation defined in Volume 2 |
| `#PF` | 3 | Page fault on an instruction fetch or data access |
| `#FP` | 4 | Reserved for a future floating-point unit; no current producer |
| `#DB` | 5 | Debug exception delivered for CPL 3 debug events or a software vector-5 trap; defined in Volume 2 |

An exception caused by an executing base instruction is a fault: `EIP` in
the saved context identifies the instruction or prefix that raised it. If
a non-control instruction faults, all architectural register state, flags,
and data-memory state remain as they were before that instruction.
Page-table A/D metadata is defined in Volume 2 and is not data memory. For a
predicated instruction whose predicate is false, a would-be data exception
from the skipped instruction does not occur; invalid encoding and
instruction-fetch faults still take precedence.

The saved context layout, handler lookup, gate format, and method of
returning from an exception are defined in Volume 2. Asynchronous interrupts,
debug exceptions, and privilege violations are not produced by base
instructions in this edition.

## Deterministic execution

For a given architectural state and a defined instruction encoding, the
architectural result of a base instruction is fully determined. This
includes the result when a shift or rotate count is zero or larger than
the operand width, when a bit-scan source is zero, when a bit index is
greater than 31, when `POP` names `r2`, when a source and destination
alias, and when effective-address or stack arithmetic wraps. The relevant
entry defines each case.

The implementation is free to use any translation, caching, prefetching,
or execution technique that preserves these architectural results. Timing
and microarchitectural state are not specified in this volume.
