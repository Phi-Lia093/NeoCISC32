# Introduction

NeoCISC32 is a 32-bit complex instruction set computer (CISC) instruction set
architecture for architectural study, teaching, and the development of
independently specified tools. This manual is the normative definition of
**Volume 1: Basic Integer Instructions, revision 1.0.0**.

The architecture provides 32 general registers, an implicit 32-bit instruction
pointer, an independent EFLAGS register, variable-length instructions, a
uniform tagged operand encoding, an optional predicate prefix, byte and dword
integer operations, and flat 32-bit virtual memory with base-index-scale and
EIP-relative addressing. Privileged programming, control registers, the MMU,
the core timer, and debug support are defined in Volume 2. Shared technical
appendices are collected separately.

This volume defines architectural behavior. Implementation timing,
microarchitectural organization, and a concrete processor design are outside
its scope.

## Normative language

The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, **SHALL
NOT**, **SHOULD**, **SHOULD NOT**, **MAY**, and **OPTIONAL** are to be
interpreted as described in RFC 2119. A statement containing one of these
words is normative. Descriptive text without one of these words explains
the normative rules and has the same force when it states a required
architectural result.

An *architectural result* is a state change or exception that software can
observe. How an implementation obtains that result is unspecified unless
this manual says otherwise. Every flag result is defined. The word *reserved*
means that an encoding, bit, or field is unavailable to software in this
revision. Software MUST NOT depend on a reserved encoding, and an
implementation MUST raise an invalid-opcode exception when it encounters one
as specified in [Exceptions and Faults](appendix-c-exception-model.md#appendix-c).

## Scope of this volume

The following architectural areas are included:

- 32 general registers `r0`–`r31`, each with a low-byte alias `r0L`–`r31L`;
- the alias `rSP` for `r2`;
- the implicit instruction pointer `EIP`;
- the independent 32-bit `EFLAGS` register and its `MOV`, `CLF`, `STF`, and
  `RVF` access instructions;
- flat, paged 32-bit virtual memory and the four privilege levels described
  in [Programming Model](02-programming-model.md#programming-model);
- a uniform tagged operand format for every explicit operand, with register,
  memory, immediate, relative-target, and special operands;
- a 16-bit address descriptor with base, index, scale, displacement, and
  EIP-relative forms;
- non-destructive three-operand arithmetic, logic, multiply, divide,
  remainder, shift, rotate, and bit-modify instructions;
- non-destructive two-operand unary operations and non-destructive moves;
- the optional 8-bit predicate prefix and all sixteen condition codes;
- at most two memory operand slots per instruction, including permitted forms
  with two memory sources and a register destination;
- the flag equations, complete primary map, exception rules, worked examples,
  and reference tables in the separate Appendix.

The following areas are outside the scope of this volume:

- privileged programming: control registers, gates, trap delivery, paging
  implementation, interrupt delivery, and system instructions, defined in
  Volume 2;
- debug programming: debug control and address registers, debug status,
  single-step, hardware breakpoints, and the `BP` instruction, defined in
  Volume 2;
- floating-point, SIMD, coprocessor, multimedia, I/O-space, cache-control,
  performance-monitoring, and virtual-machine instructions;
- strings, repeat prefixes, block register save and restore instructions,
  hardware loop instructions, and rotate-through-carry instructions;
- three or more explicit memory operands in one instruction;
- physical implementation timing and microarchitectural state.

An instruction omitted from this volume is not available. Its opcode is
reserved.

## Manual organization

[Programming Model](02-programming-model.md#programming-model) defines
architectural state and the system-level commitments of the architecture.
[Instruction Encoding](03-instruction-encoding.md#instruction-encoding)
defines the predicate prefix, operand tag, address descriptor, width rules,
operand order, and memory-operand limit.
[Instruction Set Overview](04-instruction-set-overview.md#instruction-set-overview)
groups the instructions by purpose. [Instruction Set Reference](05-instruction-reference.md#instruction-set-reference)
is the alphabetical instruction dictionary.

The separate **Volume 2: Privileged Programming** documents the
control-register file, gates, traps, `INT`/`IRET`, the MMU, the core timer,
and debug support including `BP`. The separate **Appendix** gives the flag
equations, complete primary opcode map, exception and memory-ordering model,
worked encodings, semantic test vectors, glossary, and system reference
tables.

The Markdown sources are normative. The Volume 1 PDF is generated from the
frozen Markdown of this volume.
