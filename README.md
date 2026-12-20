# NeoCISC32

**A clean-sheet, 32-bit CISC instruction set architecture for research, teaching, and independent tool development.**

NeoCISC32 keeps the programmer-visible character of the classic 80386—compact general registers, variable-length encodings, memory-destination arithmetic, conditional operations, strings, and complex addressing—while removing the 16-bit legacy inheritance. The repository is an **ISA documentation project only**. It contains a normative architecture manual, not an assembler, emulator, compiler, or processor implementation.

[Read the PDF manual](NeoCISC32-ISA-Manual-v0.1.0.pdf) · [Browse the Markdown sources](docs/01-introduction.md) · [Collaborator and AI instructions](CLAUDE.md)

## Current edition

**Volume 1: Base Integer Architecture — revision 0.1.0**

Status: technical-review draft, December 2026.

This edition defines the base integer instruction set, the application programming model, instruction encoding, flags, and the base exception model. It also records the binding system-level direction: a flat, 32-bit, paged virtual address space with four privilege rings. The detailed paging format, privilege-transition mechanism, exception gates, and privileged instructions are reserved for a later volume.

The base architecture and all encodings are new. NeoCISC32 is **not binary-compatible** with the Intel 80386 or with any x86 processor.

## Architecture at a glance

| Property | Definition in revision 0.1.0 |
|:---|:---|
| Class | 32-bit, variable-length, register-memory CISC |
| Integer data widths | Byte (8 bits) and dword (32 bits); no 16-bit operand forms |
| General registers | Eight 32-bit registers: `EAX`, `ECX`, `EDX`, `EBX`, `ESP`, `EBP`, `ESI`, `EDI` |
| Byte registers | Low-byte aliases of all eight registers: `AL`, `CL`, `DL`, `BL`, `SPL`, `BPL`, `SIL`, `DIL`; no high-byte aliases |
| Address space | Flat 32-bit virtual address space, paged by architectural direction |
| Privilege | Four rings: 0 = kernel, 3 = user, 1–2 reserved for supervisor software |
| Byte order | Little-endian for instructions, addresses, displacements, immediates, and memory data |
| Instruction format | One opcode byte, optional ModR/M and SIB, displacement, immediate; no prefixes |
| Instruction length | 1–11 bytes, with no alignment requirement |
| Addressing | Base + scaled index + displacement, absolute `disp32`, and all ModR/M register-direct forms |
| Flags | Seven defined bits: `CF`, `PF`, `AF`, `ZF`, `SF`, `DF`, `OF`; every flag write is defined |
| Base faults | `#DE` (divide error), `#UD` (invalid opcode), `#PF` (page fault) |

The base instruction set contains 65 instruction families: data movement, stack operations, arithmetic, logical operations, shifts and rotates, bit operations, conditional moves and jumps, calls and returns, flag control, and repeatable string operations. The [instruction set overview](docs/04-instruction-set-overview.md) summarizes them, and the [alphabetical reference](docs/05-instruction-reference.md) is the complete dictionary.

### Deliberately absent in this revision

- Real-address mode, virtual-8086 mode, segment registers, selectors, descriptor tables, LDT, TSS, call gates, and hardware task switching.
- 16-bit operand forms, operand-size and address-size overrides, high-byte register aliases, and legacy `CX`/`DX`-style string and loop state.
- Binary-coded decimal instructions and decimal adjustment.
- Floating-point, x87, SIMD, multimedia, coprocessor, I/O-space, cache-control, debug-register, performance-monitoring, and virtual-machine instructions.
- A formal memory-ordering or atomicity model. `XCHG` defines its single-instruction data result only.

## Repository map

| Path | Purpose |
|:---|:---|
| [README.md](README.md) | Project overview for users |
| [CLAUDE.md](CLAUDE.md) | Mandatory working constraints for AI agents and collaborators |
| [LICENSE](LICENSE) | Creative Commons Attribution-ShareAlike 4.0 International legal text |
| [.gitignore](.gitignore) | Rules for local build, render, and toolchain intermediates |
| [.gitattributes](.gitattributes) | Repository-wide line-ending rules and binary marking for the PDF |
| [docs/](docs/01-introduction.md) | Markdown source of the manual: chapters and appendices |
| [NeoCISC32-ISA-Manual-v0.1.0.pdf](NeoCISC32-ISA-Manual-v0.1.0.pdf) | Distributable PDF rendered from the Markdown sources |

The [introduction](docs/01-introduction.md) states the design goals and normative scope. The [programming model](docs/02-programming-model.md) defines registers and architectural direction; [instruction encoding](docs/03-instruction-encoding.md) defines every field; and [Appendix B](docs/appendix-b-opcode-map.md) is the complete primary opcode map. Worked encodings and test vectors are in [Appendix D](docs/appendix-d-worked-encodings-and-glossary.md).

## Using and citing this edition

The Markdown chapters under `docs/` are the editable source of truth. The PDF is the reading and distribution artifact and is generated from those sources; if the two ever differ, the Markdown source governs and the PDF must be regenerated.

Suggested citation:

> NeoCISC32 Project. *NeoCISC32 Instruction Set Architecture Manual, Volume 1: Base Integer Architecture*, revision 0.1.0, 2026. Licensed under CC BY-SA 4.0.

The architecture is a technical-review draft. Changes that alter encodings, architecturally visible behavior, or scope require an explicit revision and must update the affected chapters, opcode map, PDF, and version references together.

## Contributing

Read [CLAUDE.md](CLAUDE.md) before proposing or making a change. It records the documentation-only boundary, English-language and style rules, architectural invariants, documentation synchronization requirements, and Git hygiene rules. In particular:

- Do not add implementation code, assemblers, simulators, build scripts, or generated toolchains to this repository.
- Write documentation in standard American English (`en_US`) only.
- Preserve the clean-sheet encoding and the exclusions listed above unless the maintainer explicitly approves an architectural change.

## License

Copyright © 2026 NeoCISC32 contributors.

The documentation and the distributed PDF in this repository are licensed under the [Creative Commons Attribution-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-sa/4.0/) (SPDX: `CC-BY-SA-4.0`). The full legal text is in [LICENSE](LICENSE). You may share and adapt the material for any purpose, provided you give appropriate attribution, link to the license, indicate changes, and distribute adaptations under the same license.

The Intel 80386 Programmer's Reference Manual is cited only as background and structural inspiration. It is not part of this repository and is not licensed under this project's license. NeoCISC32 is an independent architecture project and is not affiliated with or endorsed by Intel Corporation.
