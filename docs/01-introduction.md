# Introduction

NeoCISC32 is a 32-bit complex instruction set computer (CISC) instruction set
architecture. It is intended for architectural study, teaching, and the
development of independently specified tools. This manual is the normative
definition of the architecture described as **Volume 1: Base Integer
Architecture, revision 0.1.0**.

The design starts from the programmer-visible character of the Intel 80386:
a compact register set, variable-length instructions, register-to-memory
operations, conditional execution, string operations, and a rich memory
addressing syntax. It is not an Intel 80386 clone. Every encoding in this
manual is new, and no binary compatibility with the Intel 80386 or with any
other NeoCISC32 edition is implied.

## Purpose and status

This revision specifies the architectural state, instruction encoding,
addressing modes, integer instruction behavior, flag behavior, and
application-visible exception causes of the base integer architecture.
Implementation timing, microarchitectural organization, and a concrete
processor design are deliberately outside its scope.

Revision 0.1.0 is a technical-review draft. Its base integer instructions
and encodings are normative for this revision. The system-programming
interface announced in [Programming Model](02-programming-model.md#programming-model) is a binding
architectural direction, but its detailed formats and system instructions
are reserved for a later volume.

## Design goals

The architecture follows five goals.

1. **Keep the useful CISC programming model.** Arithmetic and logical
   instructions can read a register and a memory operand and can write back
   to memory. Effective addresses combine a base register, a scaled index,
   and a displacement. Common integer operations have compact encodings.
2. **Remove the 16-bit inheritance.** There is no real-address mode,
   virtual-8086 mode, segment register, selector, descriptor table, local
   descriptor table, task state segment, call gate, 16-bit interrupt gate,
   binary-coded decimal arithmetic, or 16-bit operand form. The base
   operand sizes are byte (8 bits) and dword (32 bits).
3. **Make decoding regular.** Every instruction starts with one opcode
   byte. There are no prefixes, operand-size overrides, address-size
   overrides, or segment overrides. Operand width is determined by the
   opcode. Control transfer displacements have one width.
4. **Give flags one meaning.** Every flag write in this edition is defined.
   There are no architecturally undefined flag results. Software can rely
   on every flag not explicitly left unchanged.
5. **Separate the base from the system.** The base integer instruction
   set is complete enough to express integer programs and operating-system
   primitives. Privileged state, paging formats, and interrupt delivery are
   specified separately so that they do not encumber this instruction
   reference.

The result is neither a reduced instruction set nor a translation of an
existing modern architecture. It is a compact, 32-bit CISC architecture
whose rules are intended to be small enough to specify, implement, and
test exhaustively.

## Relationship to other architectures

The Intel 80386 Programmer's Reference Manual, 1986, is the principal
structural model for this manual. In particular, this manual follows its
practice of describing a programming model first, explaining instruction
encoding separately, and then giving one standardized reference entry for
each instruction. The entry sequence `Operation`, `Description`, `Flags
Affected`, and `Exceptions` is retained. Cycle counts, real-address-mode
exceptions, and virtual-8086 exceptions are intentionally omitted.

Modern instruction sets informed particular choices: uniform 32-bit
relative branches, low-byte aliases for all general registers, deterministic
flag behavior, and the absence of implicit high-byte register operands.
NeoCISC32 does not adopt a fixed-width encoding or a load/store-only
execution model from those architectures.

The following references are background only. They do not override this
manual.

- Intel Corporation, *INTEL 80386 PROGRAMMER'S REFERENCE MANUAL 1986*,
  order number 230985-001. The private reference copy used during drafting
  is not part of this repository.
- Advanced RISC Machines Ltd., *ARM Architecture Reference Manual*.
- RISC-V International, *The RISC-V Instruction Set Manual, Volume I:
  Unprivileged Architecture*.

## Normative language

The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, **SHALL
NOT**, **SHOULD**, **SHOULD NOT**, **MAY**, and **OPTIONAL** are to be
interpreted as described in RFC 2119. A statement containing one of these
words is normative. Descriptive text without one of these words explains
the normative rules and has the same force when it states a required
architectural result.

An *architectural result* is a state change or exception that software can
observe. How an implementation obtains that result is unspecified unless
this manual says otherwise. Except where a flag is explicitly listed as
unchanged by an instruction, every flag result is defined. The word
*reserved* means that the encoding or bit is unavailable to software in
this revision. Software MUST NOT depend on a reserved encoding; an
implementation MUST raise an invalid-opcode exception when it encounters
one as specified in [Exceptions and Faults](02-programming-model.md#exceptions-and-faults).

## Scope of this edition

The following architectural areas are included.

- Eight 32-bit general-purpose registers, with low-byte aliases for all
  eight registers.
- The instruction pointer `EIP` and the base flags register `EFLAGS`.
- The flat 32-bit virtual-address model and its paged system direction.
- Byte and dword integer data, little-endian memory ordering, and the
  complete ModR/M and SIB effective-address mechanism.
- Data movement, stack, arithmetic, logical, shift and rotate, bit-test,
  bit-scan, conditional, control-transfer, flag-control, and string
  instructions listed in [Instruction Set Overview](04-instruction-set-overview.md#instruction-set-overview).
- The flag rules in [Flag-Setting Rules](appendix-a-flag-rules.md#flag-setting-rules).
- The three synchronous exception causes produced by base instructions:
  `#DE`, `#UD`, and `#PF`.

The following areas are reserved for later volumes or are excluded.

- Privilege-transition mechanisms, the page-table format, control
  registers, interrupt and trap gates, interrupt delivery, and all
  privileged system instructions.
- Floating-point, decimal arithmetic, SIMD, coprocessor, and multimedia
  instructions.
- Debug registers, hardware breakpoints, tracing, performance monitoring,
  and virtual-machine extensions.
- I/O-space instructions, cache-control instructions, atomic read-modify-
  write guarantees beyond ordinary instruction behavior, and a formal
  interprocessor memory-ordering model.
- Absolute implementation timing. This manual specifies behavior, not
  latency or throughput.

An instruction omitted from this edition is not implicitly available. Its
opcode remains reserved until a later revision assigns it.

## Manual organization

[Programming Model](02-programming-model.md#programming-model) defines architectural state and
the system-level commitments of the architecture.
[Instruction Encoding](03-instruction-encoding.md#instruction-encoding) defines every encoded field
and addressing form. [Instruction Set Overview](04-instruction-set-overview.md#instruction-set-overview)
groups the instructions by purpose. [Instruction Set Reference](05-instruction-reference.md#instruction-set-reference)
is the alphabetical instruction dictionary.

Appendix A gives the complete flag equations. Appendix B gives the primary
opcode map and its group extensions. Appendix C defines the base exception
model. Appendix D supplies worked encodings and a short glossary.

Files named `README.md`, `CLAUDE.md`, and the legal license are repository
metadata rather than chapters of the architecture. The Markdown chapters
under `docs/` are the source of truth; the distributed PDF is generated
from them.
