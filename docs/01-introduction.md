# Introduction

NeoCISC32 is a 32-bit complex instruction set computer (CISC) instruction set
architecture for architectural study, teaching, and the development of
independently specified tools. This manual is the normative definition of
**Volume 1: Basic Integer Instructions, revision 0.5.0**.

Revision 0.5.0 is the current release of Volume 1. It keeps the uniform
tagged architecture and the v0.4.0 flag and vector layout, adds EIP-relative
addressing, and assigns vector 5 to the `#DB` debug exception. Debug control,
debug registers, and the `BP` instruction are specified in Volume 2. The base
integer instruction set, privileged programming, and the shared technical
appendices remain in separate sources and volumes.

The design starts from the programmer-visible character of the Intel 80386:
a compact register file, variable-length instructions, register-to-memory
operations, conditional execution, and a rich memory-addressing syntax.
It is not an Intel 80386 clone. Revision 0.5.0 defines its own operand
format, instruction catalog, flags interface, and predicate prefix. No binary
or assembly compatibility with the 80386 or with NeoCISC32 revision 0.1.0
or 0.2.0 is implied.

## Publication status

Revision 0.5.0 is the current base-volume release. The normative Markdown
sources remain under `docs/`; Volume 1 and Volume 2 PDFs are generated from
the frozen sources for this release, while the Appendix is Markdown-only in
this release. Privileged/debug programming is specified in Volume 2. See
[Manual organization](#manual-organization) for the division of the sources.

The base integer specification in these chapters is normative for revision
0.5.0. Implementation timing, microarchitectural organization, and a concrete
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
- the architectural direction for flat, paged 32-bit virtual memory and four
  privilege levels described in [Programming Model](02-programming-model.md#programming-model);
  their privileged implementation is defined in Volume 2;
- a uniform tagged operand format for every explicit operand, with
  register, memory, immediate, relative-target, and special operands;
- a complete 16-bit address descriptor with independent base and index
  presence bits, so all 32 registers can be a base and all 32 can be an
  index, plus the EIP-relative `dispMode=11` form;
- non-destructive three-operand arithmetic, logic, multiply, divide,
  remainder, shift, rotate, and bit-modify instructions;
- non-destructive two-operand unary operations and non-destructive moves;
- the optional 8-bit predicate prefix and all sixteen condition codes;
- at most two memory operand slots per instruction, including permitted
  forms with two memory sources and a register destination;
- the flag equations, complete primary map, base exception rules, worked
  examples, and system reference tables collected in the separate Appendix.

The following areas are reserved for later volumes or are excluded:

- privileged programming: control registers, traps and gates, paging
  implementation, interrupt delivery, and privileged system instructions.
  These are specified in Volume 2, not in this volume;
- debug programming: debug control and address registers, debug status,
  single-step and hardware breakpoints, and the `BP` instruction. These are
  specified in Volume 2; this volume defines only the `#DB` vector and the
  EIP-relative address form;
- floating-point, SIMD, coprocessor, multimedia, I/O-space, cache-control,
  performance-monitoring, and virtual-machine instructions;
- strings, repeat prefixes, block register save and restore instructions,
  hardware loop instructions, and rotate-through-carry instructions;
- three or more explicit memory operands in one instruction;
- physical implementation timing and microarchitectural state.

An instruction omitted from this edition is not implicitly available. Its
opcode remains reserved until a later revision assigns it.

## Changes in revision 0.5.0

Relative to revision 0.4.0:

- `dispMode=11` in the address descriptor is now the EIP-relative
  `disp32` form. It uses an implicit EIP base and may optionally use the
  ordinary index and scale fields; absolute `[disp32]` remains `dispMode=10`;
- exception vector 5 is assigned to `#DB`; vectors 6–15 remain reserved for
  future hardware exceptions. `#FP` remains reserved at vector 4;
- debug control, debug registers, `DBG_STATUS`, single-step, hardware
  breakpoints, and the `BP` opcode `E0H` are defined in Volume 2, not in the
  base integer instruction reference.

## Changes in revision 0.4.0

Revision 0.4.0 completed the first three-volume split. Relative to revision
0.3.0:

- the five defined EFLAGS flags now occupy bits 0–4: `CF`=0, `PF`=1, `ZF`=2,
  `SF`=3, `OF`=4. The defined mask is `0000001FH`;
- exception vectors are renumbered to `#DE`=0, `#UD`=1, `#GP`=2, `#PF`=3,
  and `#FP`=4 (reserved for a future FPU); vectors 5–15 were reserved in
  revision 0.4.0, with vector 5 reassigned to `#DB` in revision 0.5.0;
- privileged programming is moved to Volume 2, and all technical appendices
  are collected in the separate Appendix;
- the base integer instructions, operand format, predicate prefix, and
  ordinary data/address rules otherwise remain the revision 0.3.0 design.

## Changes from revision 0.2.0

Revision 0.3.0 first introduced the uniform tagged operand format. Those
changes remain in the base volume:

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

The separate **Volume 2: Privileged Programming** documents `LDCR`, `STCR`,
the control-register file, system instructions, gates, traps, `INT`/`IRET`,
the MMU, the core timer, and debug support including `BP`. The separate
**Appendix** gives the flag equations, complete primary opcode map, exception
and memory-ordering model, worked encodings, semantic test vectors, glossary,
and system reference tables.

The Markdown sources are normative. The v0.5.0 release PDFs cover Volume 1
and Volume 2; the Appendix is Markdown-only in this release.
