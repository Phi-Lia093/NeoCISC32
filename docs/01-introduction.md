# Introduction

NeoCISC32 is a 32-bit complex instruction set computer (CISC) instruction set
architecture for architectural study, teaching, and the development of
independently specified tools. This manual is the normative definition of
**Volume 1: Base Integer Architecture, revision 0.2.0**.

The design starts from the programmer-visible character of the Intel 80386:
a compact register file, variable-length instructions, register-to-memory
operations, conditional execution, and a rich memory addressing syntax.
It is not an Intel 80386 clone. Revision 0.2.0 introduces its own register
organization, operand rules, instruction encoding, and predicate prefix.
No binary compatibility with the 80386 or with NeoCISC32 revision 0.1.0 is
implied.

## Purpose and status

Revision 0.2.0 is a **breaking architectural revision**. It replaces the
eight-register model of revision 0.1.0 with 32 general registers, removes
instructions that rely on hidden register pairs or multi-operation
sequencing, gives EFLAGS an independent programming interface, and replaces
the condition-suffixed instruction families with a single predicate prefix.

The base integer instructions and encodings in this manual are normative for
revision 0.2.0. Implementation timing, microarchitectural organization, and a
concrete processor design remain outside the scope of this volume.

## Design goals

1. **Retain the useful CISC programming model.** Register-memory arithmetic,
   memory destinations, base-index-scale addressing, and mixed instruction
   lengths remain. The instruction set is deliberately not a load/store or
   fixed-width architecture.
2. **Remove the 16-bit inheritance.** There is no real-address mode,
   virtual-8086 mode, segment register, selector, descriptor table, local
   descriptor table, task state segment, call gate, 16-bit interrupt gate,
   binary-coded decimal arithmetic, or 16-bit operand form.
3. **Provide register capacity without hidden operands.** The 32 registers
   `r0`–`r31` remove implicit accumulators, implicit high-half registers,
   implicit counters, and implicit string indexes. Each register has a
   low-byte alias `r0L`–`r31L`. The sole remaining implicit general register
   is `r2`, also named `rSP`, for the stack and call instructions.
4. **Make execution uniform and explicit.** Shift counts are ordinary
   operands, multiplication and division name their operands explicitly,
   and `CMPXCHG` names the expected value and replacement instead of using
   an implicit accumulator.
5. **Use one general predicate mechanism.** Every instruction can carry an
   optional 8-bit predicate prefix. The prefix encodes one of the sixteen
   ordinary condition codes. There are no separate `Jcc`, `SETcc`, or
   `CMOVcc` opcode families: a predicated `JMP` is a conditional branch, a
   predicated `MOV` is a conditional move, and any other instruction can be
   predicated in the same way.
6. **Give flags one defined meaning.** Every automatic flag result is
   defined. EFLAGS is an independent register whose only explicit access
   instructions are `MOV`, `CLF`, `STF`, and `RVF`. The auxiliary carry flag
   `AF` and direction flag `DF` are removed.
7. **Keep the base integer architecture small.** String instructions,
   rotate-through-carry instructions, block register-save instructions,
   hardware loop instructions, and other microcode-oriented legacy
   operations are absent. Repetitive work is expressed with ordinary loads,
   stores, arithmetic, and predicated control flow.

## Relationship to other architectures

The Intel 80386 Programmer's Reference Manual, 1986, is the principal
structural model for the organization of this manual. It explains a
programming model, an encoding format, an instruction overview, an
alphabetical instruction dictionary, and appendices. This manual retains
the per-instruction sequence `Operation`, `Description`, `Flags Affected`,
and `Exceptions`. Cycle counts, real-address-mode exceptions, and
virtual-8086-mode exceptions are not present.

Modern instruction sets informed several choices: a larger register file,
low-byte aliases for every general register, a uniform predicate mechanism,
explicit multiply/divide operands, and well-defined flag behavior. NeoCISC32
does not adopt a fixed instruction width or a load/store-only execution
model from those architectures.

The following works are background only and do not override this manual:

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
this manual says otherwise. Every flag result is defined; there are no
architecturally undefined flag outputs. The word *reserved* means that an
encoding, bit, or field is unavailable to software in this revision.
Software MUST NOT depend on a reserved encoding, and an implementation MUST
raise an invalid-opcode exception when it encounters one as specified in
[Exceptions and Faults](appendix-c-exception-model.md#appendix-c).

## Scope of this edition

The following architectural areas are included:

- 32 general registers `r0`–`r31`, each with a low-byte alias `r0L`–`r31L`;
- the alias `rSP` for `r2`;
- the implicit instruction pointer `EIP`, retained as a single implicit
  architectural register for the privilege and MMU design;
- the independent 32-bit `EFLAGS` register and its `MOV`, `CLF`, `STF`, and
  `RVF` access instructions;
- flat, paged 32-bit virtual memory and the privilege direction described
  in [Programming Model](02-programming-model.md#programming-model);
- byte and dword integer data, little-endian memory, and the complete
  ModR/M and SIB addressing mechanism extended to 32 registers;
- the optional 8-bit predicate prefix and all sixteen condition codes;
- data movement, stack operations, arithmetic, logic, shifts and rotates,
  bit operations, control transfer, and the atomic `CMPXCHG` instruction;
- the flag rules in [Appendix A](appendix-a-flag-rules.md#flag-setting-rules),
  the complete primary map in [Appendix B](appendix-b-opcode-map.md#appendix-b),
  and the base exception and memory-ordering rules in
  [Appendix C](appendix-c-exception-model.md#appendix-c).

The following areas are reserved for later volumes or are excluded:

- privilege-transition mechanisms, page-table formats, control registers,
  interrupt and trap gates, interrupt delivery, and privileged system
  instructions;
- floating-point, SIMD, coprocessor, multimedia, I/O-space, cache-control,
  debug, performance-monitoring, and virtual-machine instructions;
- strings, repeat prefixes, block register save and restore instructions,
  hardware loop instructions, and rotate-through-carry instructions;
- physical implementation timing and microarchitectural state.

An instruction omitted from this edition is not implicitly available. Its
opcode remains reserved until a later revision assigns it.

## Changes from revision 0.1.0

Revision 0.2.0 is not source-, binary-, or assembly-compatible with
revision 0.1.0.

- The eight-register model is replaced by `r0`–`r31` with low-byte aliases.
  `r2` is also named `rSP`; the old names `EAX`–`EDI` and `AL`–`DIL` are
  removed. Five-bit register fields use the RX extension byte defined in
  [Instruction Encoding](03-instruction-encoding.md#instruction-encoding).
- `CLC`, `STC`, `CMC`, `CLD`, `STD`, `PUSHAD`, `POPAD`, `PUSHFD`, `POPFD`,
  `LEAVE`, `CDQ`, `RCL`, `RCR`, `LOOP`, `LOOPE`, `LOOPNE`, `JECXZ`, and
  `XCHG` are removed.
- All string instructions (`MOVS`, `STOS`, `LODS`, `SCAS`, `CMPS`) and all
  repeat modes are removed.
- `AF` and `DF` are removed from EFLAGS. Explicit flag access uses the
  independent EFLAGS register through `MOV`, `CLF`, `STF`, and `RVF`.
- `CMOVcc`, `Jcc`, and `SETcc` are removed. A single optional predicate
  prefix `1111cccc` conditions any instruction on one of the sixteen
  condition codes.
- Shift and rotate counts are ordinary register or immediate operands.
  `RCL` and `RCR` do not exist.
- Multiplication and division use explicit operands. `MULH`, `IMULH`,
  `REM`, and `IREM` are added. There are no implicit accumulator or
  high-half register pairs.
- `XCHG` is replaced by `CMPXCHG` with explicit expected and replacement
  registers. Its memory form is always a naturally aligned, locked dword
  operation.
- The base data memory model is sequentially consistent, and misaligned
  locked `CMPXCHG` raises `#GP`.

## Manual organization

[Programming Model](02-programming-model.md#programming-model) defines
architectural state and the system-level commitments of the architecture.
[Instruction Encoding](03-instruction-encoding.md#instruction-encoding)
defines the predicate prefix, the RX register extension, every encoded
field, and the addressing forms. [Instruction Set Overview](04-instruction-set-overview.md#instruction-set-overview)
groups the remaining instructions by purpose. [Instruction Set Reference](05-instruction-reference.md#instruction-set-reference)
is the alphabetical instruction dictionary.

Appendix A gives the complete flag equations and explicit flag access
rules. Appendix B gives the complete primary opcode map, RX layout, prefix
table, and group extensions. Appendix C defines the base exception, atomic,
and ordering model. Appendix D supplies worked encodings, semantic test
vectors, and a glossary.

The Markdown chapters under `docs/` are the source of truth; the distributed
PDF is generated from them. Repository metadata files are not chapters of
the architecture.
