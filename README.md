# NeoCISC32

**A clean-sheet, 32-bit CISC instruction set architecture for research, teaching, and independent tool development.**

NeoCISC32 keeps the useful CISC programming model—variable-length encodings, memory-destination arithmetic, conditional operations, and complex addressing—while removing legacy mechanisms that make an architecture difficult to specify and implement. The repository is an **ISA documentation project only**. It contains a normative architecture manual, not an assembler, emulator, compiler, or processor implementation.

[Read the PDF manual](NeoCISC32-ISA-Manual-v0.2.0.pdf) · [Browse the Markdown sources](docs/01-introduction.md) · [Collaborator and AI instructions](CLAUDE.md)

## Current edition

**Volume 1: Base Integer Architecture — revision 0.2.0**

Status: technical-review draft, December 2026.

Revision 0.2.0 is a breaking architectural revision. It replaces the eight-register model with 32 general registers, makes all register operands encodable through the RX register-extension byte, replaces all condition-suffixed instruction families with one optional predicate prefix, simplifies flag access and arithmetic, removes legacy string and loop operations, and adds an explicitly operated, always-locked compare-and-exchange instruction.

The base architecture and all encodings are new. NeoCISC32 is **not binary-compatible** with the Intel 80386, with x86 processors, or with NeoCISC32 revision 0.1.0. Revision 0.1.0 is retained in Git history under the annotated tag `v0.1.0`.

## Architecture at a glance

| Property | Definition in revision 0.2.0 |
|:---|:---|
| Class | 32-bit, variable-length, register-memory CISC |
| General registers | 32: `r0` through `r31`, each 32 bits |
| Byte registers | Low-byte aliases `r0L` through `r31L`; no high-byte aliases |
| Stack pointer | `r2`, also named `rSP`; used implicitly by `PUSH`, `POP`, `CALL`, and `RET` only |
| Integer data widths | Byte (8 bits) and dword (32 bits); no 16-bit operand forms |
| Address space | Flat 32-bit virtual address space, paged by architectural direction |
| Privilege | Four rings: 0 = kernel, 3 = user, 1–2 reserved for supervisor software |
| Byte order | Little-endian for fields, memory data, addresses, displacements, and immediates |
| Register encoding | Five-bit register codes: low three bits in ModR/M or SIB, high two bits in a mandatory RX byte |
| Predicate prefix | Optional single byte `1111cccc`; sixteen condition codes; applies to any instruction |
| Instruction format | Optional predicate prefix, one-byte opcode, RX, optional R3/ModR/M/SIB, displacement, immediate |
| Instruction length | 1–13 bytes, with no alignment requirement |
| Flags | Independent 32-bit `EFLAGS`; defined bits `CF`, `PF`, `ZF`, `SF`, `OF` |
| Explicit flag access | `MOV` with EFLAGS, `CLF mask`, `STF mask`, `RVF mask` |
| Atomic operation | `CMPXCHG` with explicit expected and replacement registers; memory forms always locked, naturally aligned, and write-permitted regardless of comparison result |
| Memory ordering | Sequentially consistent ordinary data accesses and locked `CMPXCHG` |
| Base faults | `#DE` (division/remainder), `#UD` (invalid encoding), `#GP` (misaligned locked access), `#PF` (page fault) |

The base instruction set contains **47 instruction families**: data movement, stack operations, arithmetic, multiplication, division and remainder, logical operations, shifts and rotates, bit operations, unconditional control transfer, atomic compare-and-exchange, flag access, and a no-operation instruction. Conditional execution is not a set of extra families: `PRED cc instruction` is the optional prefix on any listed instruction. The [instruction set overview](docs/04-instruction-set-overview.md) summarizes the groups, and the [alphabetical reference](docs/05-instruction-reference.md) is the complete dictionary.

### Removed or excluded in this revision

- Real-address mode, virtual-8086 mode, segment registers, selectors, descriptor tables, LDT, TSS, call gates, and hardware task switching.
- 16-bit operand forms, operand-size and address-size overrides, high-byte register aliases, and legacy `CX`/`DX`-style string or loop state.
- Binary-coded decimal instructions, the auxiliary carry flag `AF`, and the direction flag `DF`.
- `CLC`, `STC`, `CMC`, `CLD`, `STD`, `PUSHAD`, `POPAD`, `PUSHFD`, `POPFD`, `LEAVE`, `CDQ`, `RCL`, `RCR`, `LOOP`, `LOOPE`, `LOOPNE`, `JECXZ`, and `XCHG`.
- `CMOVcc`, `Jcc`, and `SETcc` opcode families; all conditional execution uses the predicate prefix.
- `MOVS`, `STOS`, `LODS`, `SCAS`, `CMPS`, and all repeat-prefix/string-control forms.
- Floating-point, x87, SIMD, multimedia, coprocessor, I/O-space, cache-control, debug-register, performance-monitoring, and virtual-machine instructions.
- Unlocked memory exchange and any weaker or stronger atomic primitive; only the always-locked memory form of `CMPXCHG` is defined.

## Repository map

| Path | Purpose |
|:---|:---|
| [README.md](README.md) | Project overview for users |
| [CLAUDE.md](CLAUDE.md) | Mandatory working constraints for AI agents and collaborators |
| [LICENSE](LICENSE) | Creative Commons Attribution-ShareAlike 4.0 International legal text |
| [.gitignore](.gitignore) | Rules for local build, render, and toolchain intermediates |
| [.gitattributes](.gitattributes) | Repository-wide line-ending rules and binary marking for the PDF |
| [docs/](docs/01-introduction.md) | Markdown source of the manual: chapters and appendices |
| [NeoCISC32-ISA-Manual-v0.2.0.pdf](NeoCISC32-ISA-Manual-v0.2.0.pdf) | Distributable PDF rendered from the Markdown sources |

The [introduction](docs/01-introduction.md) states the design goals, revision changes, and normative scope. The [programming model](docs/02-programming-model.md) defines registers, EFLAGS, memory ordering, and the system-level direction. [Instruction encoding](docs/03-instruction-encoding.md) defines the predicate prefix, RX and R3, ModR/M, SIB, and immediates. [Appendix B](docs/appendix-b-opcode-map.md) is the complete primary opcode map. Worked encodings and test vectors are in [Appendix D](docs/appendix-d-worked-encodings-and-glossary.md).

## Using and citing this edition

The Markdown chapters under `docs/` are the editable source of truth. The PDF is the reading and distribution artifact and is generated from those sources; if the two ever differ, the Markdown source governs and the PDF must be regenerated.

Suggested citation:

> NeoCISC32 Project. *NeoCISC32 Instruction Set Architecture Manual, Volume 1: Base Integer Architecture*, revision 0.2.0, 2026. Licensed under CC BY-SA 4.0.

The architecture is a technical-review draft. Changes that alter encodings, architecturally visible behavior, memory ordering, or scope require an explicit revision and must update the affected chapters, opcode map, PDF, and version references together.

## Contributing

Read [CLAUDE.md](CLAUDE.md) before proposing or making a change. It records the documentation-only boundary, English-language and style rules, architectural invariants, documentation synchronization requirements, and Git hygiene rules. In particular:

- Do not add implementation code, assemblers, simulators, build scripts, or generated toolchains to this repository.
- Write documentation in standard American English (`en_US`) only.
- Preserve the revision 0.2.0 register, predicate, flag, arithmetic, and memory-model rules unless the maintainer explicitly approves a new revision.

## License

Copyright © 2026 NeoCISC32 contributors.

The documentation and the distributed PDF in this repository are licensed under the [Creative Commons Attribution-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-sa/4.0/) (SPDX: `CC-BY-SA-4.0`). The full legal text is in [LICENSE](LICENSE). You may share and adapt the material for any purpose, provided you give appropriate attribution, link to the license, indicate changes, and distribute adaptations under the same license.

The Intel 80386 Programmer's Reference Manual is cited only as background and structural inspiration. It is not part of this repository and is not licensed under this project's license. NeoCISC32 is an independent architecture project and is not affiliated with or endorsed by Intel Corporation.
