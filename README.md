# NeoCISC32

**A clean-sheet, 32-bit CISC instruction set architecture for research, teaching, and independent tool development.**

NeoCISC32 keeps the useful CISC programming model—variable-length encodings, memory operands, conditional operations, and complex addressing—while removing legacy mechanisms that make an architecture difficult to specify and implement. The repository is an **ISA documentation project only**. It contains an architecture manual, not an assembler, emulator, compiler, or processor implementation.

[Browse the Markdown sources](docs/01-introduction.md) · [Collaborator and AI instructions](CLAUDE.md) · [License](LICENSE)

## Current edition

**Volume 1: Base Integer Architecture — revision 0.3.0**

Status: development snapshot, December 2026. **Markdown only while in development.** A PDF is intentionally not produced or tracked for an intermediate development revision; it will be built from the frozen Markdown at the final release.

Revision 0.3.0 is a breaking redesign of operand and instruction encoding. Every explicit operand is now a self-describing operand in one uniform tagged format. The RX, ModR/M, SIB, R3, and direction-bit mechanisms of revision 0.2.0 are gone. Ordinary data-processing instructions use non-destructive three-operand forms, and an instruction may have at most two memory operands.

Revision 0.3.0 is **not binary- or assembly-compatible** with the Intel 80386, with x86 processors, or with NeoCISC32 revision 0.1.0 or 0.2.0. The prior editions remain available through Git tags `v0.1.0` and `v0.2.0`; the v0.2.0 PDF is retained in that tag's history, not in the current development tree.

## Architecture at a glance

| Property | Definition in revision 0.3.0 |
|:---|:---|
| Class | 32-bit, variable-length, register-memory CISC |
| General registers | 32: `r0` through `r31`, each 32 bits |
| Byte registers | Low-byte aliases `r0L` through `r31L`; no high-byte aliases |
| Stack pointer | `r2`, also named `rSP`; used implicitly by `PUSH`, `POP`, `CALL`, and `RET` only |
| Integer data widths | Byte (8 bits) and dword (32 bits); no 16-bit operand forms |
| Address space | Flat 32-bit virtual address space, paged by architectural direction |
| Privilege | Four rings: 0 = kernel, 3 = user, 1–2 reserved for supervisor software |
| Byte order | Little-endian for multi-byte fields, memory data, addresses, displacements, and immediates |
| Operand format | One tagged operand stream for every explicit operand; no RX, ModR/M, SIB, R3, or direction bits |
| Operand tags | `reg8`, `reg32`, `mem8`, `mem32`, `imm8`, `imm32`, special (`EFLAGS`, `REL32`, `EA`) |
| Address descriptor | 16 bits with independent base/index presence, scale, 5-bit base, 5-bit index, displacement mode |
| Register coverage | All 32 registers usable as base and as index; no sentinel holes |
| Data-processing arity | Source-first: `src1,src2,dst`; unary/move `src,dst`; destination last |
| Predicate prefix | Optional single byte `1111cccc`; sixteen condition codes; applies to any instruction |
| Instruction length | 1–20 bytes without prefix; 1–21 bytes with prefix; no alignment requirement |
| Memory operand limit | At most two explicit memory operand slots per instruction; three are `#UD` |
| Primary opcode map | 48 schema bytes (`00H`–`2FH`), 192 reserved bytes (`30H`–`EFH`), 16 prefix bytes (`F0H`–`FFH`) |
| Flags | Independent 32-bit `EFLAGS`; defined bits `CF`, `PF`, `ZF`, `SF`, `OF` |
| Explicit flag access | `MOV` with EFLAGS, `CLF mask`, `STF mask`, `RVF mask` |
| Atomic operation | `CMPXCHG` with explicit `rExpected`, `newSrc`, and destination; memory destination always locked and naturally aligned |
| Memory ordering | Sequentially consistent ordinary data accesses and locked `CMPXCHG`; ordinary multi-memory instructions are not atomic |
| Base faults | `#DE` (division/remainder), `#UD` (invalid encoding/operand), `#GP` (misaligned locked access), `#PF` (page fault) |

The base instruction set contains **47 instruction families**. Twenty-three are non-destructive three-operand data-processing families. `CMPXCHG` is a dedicated three-operand instruction with read-write `rExpected`. Unary operations are non-destructive two-operand instructions. Conditional execution is not a set of extra families: `PRED cc instruction` is the optional prefix on any listed instruction. The [instruction set overview](docs/04-instruction-set-overview.md) summarizes the groups, and the [alphabetical reference](docs/05-instruction-reference.md) is the complete dictionary.

### Removed or excluded in this revision

- Every RX, ModR/M, SIB, R3, direction-bit, and old v0.2 opcode encoding.
- Real-address mode, virtual-8086 mode, segment registers, selectors, descriptor tables, LDT, TSS, call gates, and hardware task switching.
- 16-bit operand forms, operand-size and address-size overrides, high-byte register aliases, and legacy `CX`/`DX`-style string or loop state.
- Binary-coded decimal instructions, the auxiliary carry flag `AF`, and the direction flag `DF`.
- `CLC`, `STC`, `CMC`, `CLD`, `STD`, `PUSHAD`, `POPAD`, `PUSHFD`, `POPFD`, `LEAVE`, `CDQ`, `RCL`, `RCR`, `LOOP`, `LOOPE`, `LOOPNE`, `JECXZ`, and `XCHG`.
- `CMOVcc`, `Jcc`, and `SETcc` opcode families; all conditional execution uses the predicate prefix.
- `MOVS`, `STOS`, `LODS`, `SCAS`, `CMPS`, and all repeat-prefix/string-control forms.
- Two-operand forms of the 23 three-operand families and single-operand in-place forms of the unary operations.
- Three or more explicit memory operands in one instruction.
- Floating-point, x87, SIMD, multimedia, coprocessor, I/O-space, cache-control, debug-register, performance-monitoring, and virtual-machine instructions.
- Unlocked memory exchange and any weaker or stronger atomic primitive; only the always-locked memory form of `CMPXCHG` is defined.

## Repository map

| Path | Purpose |
|:---|:---|
| [README.md](README.md) | Project overview for users |
| [CLAUDE.md](CLAUDE.md) | Mandatory working constraints for AI agents and collaborators |
| [LICENSE](LICENSE) | Creative Commons Attribution-ShareAlike 4.0 International legal text |
| [.gitignore](.gitignore) | Rules for local build, render, PDF, and toolchain intermediates |
| [.gitattributes](.gitattributes) | Repository-wide line-ending rules; binary marking for a future release PDF |
| [docs/](docs/01-introduction.md) | Markdown source of the manual: chapters and appendices |

The [introduction](docs/01-introduction.md) states the design goals, revision changes, and normative scope. The [programming model](docs/02-programming-model.md) defines registers, EFLAGS, memory ordering, and the system-level direction. [Instruction encoding](docs/03-instruction-encoding.md) defines the predicate prefix, operand tags, address descriptor, width rules, and memory limit. [Appendix B](docs/appendix-b-opcode-map.md) is the complete primary opcode map. Worked encodings and test vectors are in [Appendix D](docs/appendix-d-worked-encodings-and-glossary.md).

## Development and release policy

The Markdown chapters under `docs/` are the source of truth. During development, **no PDF is generated or committed**; this applies to revision 0.3.0 and later development revisions unless the maintainer explicitly asks for a release build. At final release, the PDF is generated once from frozen Markdown, validated, and added to the repository; see [CLAUDE.md](CLAUDE.md).

## Contributing

Read [CLAUDE.md](CLAUDE.md) before proposing or making a change. It records the documentation-only boundary, English-language and style rules, architectural invariants, documentation synchronization requirements, and Git hygiene rules. In particular:

- Do not add implementation code, assemblers, simulators, build scripts, or generated toolchains to this repository.
- Write documentation in standard American English (`en_US`) only.
- During development, write Markdown only; do not build or commit PDFs until the release freeze.
- Preserve the revision 0.3.0 operand, encoding, arity, width, memory-limit, flag, and exception rules unless a new revision is explicitly approved.

## License

Copyright © 2026 NeoCISC32 contributors.

The documentation and any distributed PDF in this repository are licensed under the [Creative Commons Attribution-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-sa/4.0/) (SPDX: `CC-BY-SA-4.0`). The full legal text is in [LICENSE](LICENSE). You may share and adapt the material for any purpose, provided you give appropriate attribution, link to the license, indicate changes, and distribute adaptations under the same license.

The Intel 80386 Programmer's Reference Manual is cited only as background and structural inspiration. It is not part of this repository and is not licensed under this project's license. NeoCISC32 is an independent architecture project and is not affiliated with or endorsed by Intel Corporation.
