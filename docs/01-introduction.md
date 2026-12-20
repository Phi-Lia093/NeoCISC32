# Introduction

NeoCISC32 is a 32-bit complex instruction set computer (CISC) instruction set
architecture for architectural study, teaching, and the development of
independently specified tools. This manual is the normative definition of
**Volume 1: Base Integer Architecture, revision 0.3.0**.

Revision 0.3.0 is a breaking redesign of the operand and instruction
encoding. It keeps the 32 general registers, independent `EFLAGS`, predicate
prefix, stack rules, and base exception model of revision 0.2.0, but removes
the RX, ModR/M, SIB, R3, and other packed selector fields of revision 0.2.0.
Every explicit operand is now a self-describing operand in one
uniform format. The ordinary data-processing instructions use non-destructive
three-operand forms.

The design starts from the programmer-visible character of the Intel 80386:
a compact register file, variable-length instructions, register-to-memory
operations, conditional execution, and a rich memory-addressing syntax.
It is not an Intel 80386 clone. Revision 0.3.0 defines its own operand
format, instruction catalog, flags interface, and predicate prefix. No binary
or assembly compatibility with the 80386 or with NeoCISC32 revision 0.1.0
or 0.2.0 is implied.

## Development status

Revision 0.3.0 is a **development snapshot**. During development, the
repository carries Markdown source only. A PDF is intentionally not produced
or tracked for an intermediate development revision; the final PDF is built
only at the release point, from the frozen Markdown. The Markdown files under
`docs/` are the current source of truth.

The base integer specification in these chapters is normative for revision
0.3.0. Implementation timing, microarchitectural organization, and a concrete
processor design remain outside the scope of this volume.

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
   `r0`–`r31` have low-byte aliases `r0L`–`r31L`. The only implicit general
   register is `r2`, also named `rSP`, for the stack and call instructions.
4. **Make every operand explicit and uniform.** No instruction has an implicit
   accumulator, high-half register, fixed counter, or fixed string index.
   Every operand is encoded with the tagged format defined in
   [Instruction Encoding](03-instruction-encoding.md#instruction-encoding).
   There are no RX, ModR/M, SIB, or R3 bytes and no direction bits.
5. **Use non-destructive three-operand data processing.** Ordinary binary
   operations compute `src1 OP src2 → dst` without destroying either source.
   Unary operations use non-destructive `src → dst` forms. A destination may
   be repeated as a source when the program wants in-place behavior.
6. **Use one general predicate mechanism.** Every instruction can carry one
   optional 8-bit predicate prefix encoding one of sixteen condition codes.
   There are no separate `Jcc`, `SETcc`, or `CMOVcc` families.
7. **Bound the operand complexity.** An instruction may name at most two
   memory operands. Two memory sources, for example
   `ADD [memA],[memB],rD`, are permitted; three memory operands are not.
   Every operand, including register, memory, immediate, and special
   operands, uses the same tag stream.
8. **Give flags one defined meaning.** Every automatic flag result is
   defined. `EFLAGS` is an independent register accessed explicitly through
   `MOV`, `CLF`, `STF`, and `RVF`; `AF` and `DF` do not exist.

## Relationship to other architectures

The Intel 80386 Programmer's Reference Manual, 1986, is the principal
structural model for this manual. It explains a programming model, an
encoding format, an instruction overview, an alphabetical instruction
dictionary, and appendices. This manual retains the per-instruction sequence
`Operation`, `Description`, `Flags Affected`, and `Exceptions`. Cycle counts,
real-address-mode exceptions, and virtual-8086-mode exceptions are not
present.

Modern instruction sets informed several choices: a larger register file,
low-byte aliases for every general register, a uniform predicate mechanism,
explicit multiply/divide operands, non-destructive three-operand data
processing, and complete dword register addressing for base and index.
NeoCISC32 does not adopt a fixed instruction width or a load/store-only
execution model from those architectures.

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
- the implicit instruction pointer `EIP`;
- the independent 32-bit `EFLAGS` register and its `MOV`, `CLF`, `STF`, and
  `RVF` access instructions;
- flat, paged 32-bit virtual memory and the privilege direction described
  in [Programming Model](02-programming-model.md#programming-model);
- a uniform tagged operand format for every explicit operand, with
  register, memory, immediate, relative-target, and special operands;
- a complete 16-bit address descriptor with independent base and index
  presence bits, so all 32 registers can be a base and all 32 can be an
  index;
- non-destructive three-operand arithmetic, logic, multiply, divide,
  remainder, shift, rotate, and bit-modify instructions;
- non-destructive two-operand unary operations and non-destructive moves;
- the optional 8-bit predicate prefix and all sixteen condition codes;
- at most two memory operand slots per instruction, including permitted
  forms with two memory sources and a register destination;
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
- three or more explicit memory operands in one instruction;
- physical implementation timing and microarchitectural state.

An instruction omitted from this edition is not implicitly available. Its
opcode remains reserved until a later revision assigns it.

## Changes from revision 0.2.0

Revision 0.3.0 is not source-, binary-, or assembly-compatible with revision
0.2.0.

- RX, ModR/M, SIB, R3, and direction bits are removed. Every operand is now
  encoded by the uniform operand tag and, for memory, the 16-bit address
  descriptor of [Instruction Encoding](03-instruction-encoding.md#instruction-encoding).
- All 32 registers are usable as base and index registers. The old `r4`
  index hole and the old no-displacement restrictions on `r5` are gone.
- `ADD`, `ADC`, `SUB`, `SBB`, `AND`, `OR`, `XOR`, `MUL`, `IMUL`, `MULH`,
  `IMULH`, `DIV`, `REM`, `IDIV`, `IREM`, `SHL`/`SAL`, `SHR`, `SAR`, `ROL`,
  `ROR`, `BTS`, `BTR`, and `BTC` use non-destructive three-operand forms.
  Their old two-operand forms are removed.
- `BSWAP`, `INC`, `DEC`, `NEG`, and `NOT` use non-destructive two-operand
  forms `OP src,dst`. Their old single-operand in-place forms are removed.
- `CMPXCHG` keeps its dedicated semantics, uses the uniform operand format,
  and is written `CMPXCHG rExpected,newSrc,dst`. `rExpected` must be GPR32;
  `newSrc` may be any readable dword source, including memory or an
  immediate. A memory destination remains always locked and naturally
  aligned.
- `JMP` and `CALL` targets use the same tag format. Relative `rel32`,
  absolute `imm32`, GPR32, and mem32 targets are defined; byte targets raise
  `#UD`.
- The source-first order `src1,src2,dst` is used for every three-operand
  instruction; `MOV` and unary operations use `src,dst`. The old direction
  bit and destination-first ordering are gone.
- An instruction may use at most two memory operand slots. Three memory
  operands raise `#UD`. Two memory operands, including two memory sources
  and memory-source plus memory-destination forms, are defined.
- The right for any instruction to appear under a predicate prefix is
  unchanged. The prefix remains one byte `1111cccc`; the prefix is included
  in the instruction length and in relative-target calculations.
- Revision 0.3.0 is developed as Markdown only. A PDF is deferred until the
  final release freeze and is not part of this development snapshot.

The following revision 0.2.0 removals remain in force: `CLC`, `STC`, `CMC`,
`CLD`, `STD`, `PUSHAD`, `POPAD`, `PUSHFD`, `POPFD`, `LEAVE`, `CDQ`, `RCL`,
`RCR`, `LOOP`, `LOOPE`, `LOOPNE`, `JECXZ`, `XCHG`, `CMOVcc`, `Jcc`,
`SETcc`, `MOVS`, `STOS`, `LODS`, `SCAS`, `CMPS`, repeat prefixes, AF, DF,
and all string-control state are absent.

## Manual organization

[Programming Model](02-programming-model.md#programming-model) defines
architectural state and the system-level commitments of the architecture.
[Instruction Encoding](03-instruction-encoding.md#instruction-encoding)
defines the predicate prefix, the operand tag, the address descriptor,
width rules, operand order, and the memory-operand limit.
[Instruction Set Overview](04-instruction-set-overview.md#instruction-set-overview)
groups the remaining instructions by purpose. [Instruction Set Reference](05-instruction-reference.md#instruction-set-reference)
is the alphabetical instruction dictionary.

Appendix A gives the flag equations and explicit flag access rules.
Appendix B gives the complete primary opcode map, tag layout, address
descriptor, and operand-role restrictions. Appendix C defines the base
exception, atomic, and ordering model. Appendix D supplies worked encodings,
semantic test vectors, and a glossary.

The Markdown chapters under `docs/` are the source of truth during this
development revision. A generated PDF is not maintained until release.
