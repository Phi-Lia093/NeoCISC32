# NeoCISC32

**A clean-sheet, 32-bit CISC instruction set architecture for research, teaching, and independent tool development.**

NeoCISC32 keeps the useful CISC programming model—variable-length encodings, memory operands, conditional operations, and complex addressing—while removing legacy mechanisms that make an architecture difficult to specify and implement. The repository is an **ISA documentation project only**. It contains architecture manuals, not an assembler, emulator, compiler, or processor implementation.

[Volume 1 — Basic Integer Instructions](NeoCISC32-v0.4.0-Volume1-Basic-Integer-Instructions.pdf) · [Volume 2 — Privileged Programming](NeoCISC32-v0.4.0-Volume2-Privileged-Programming.pdf) · [Appendix](NeoCISC32-v0.4.0-Appendix.pdf)

## Current edition

**Revision 0.4.0, December 2026 — final release of Volume 1.**

The manual is split into three PDFs and matching Markdown sources:

1. **Volume 1: Basic Integer Instructions.** 47 base integer instruction families, the uniform tagged operand format, `EFLAGS` in its final bit layout, predicate prefix, base exceptions 0–4, and their 256-byte base opcode map. This volume is finalized; later privileged changes do not alter it.
2. **Volume 2: Privileged Programming.** Control registers and `LDCR`/`STCR`, gates and trap delivery, `INT`/`IRET`, `SAVED_GIE`, two-level paging and `TLBINV`, and the core timer.
3. **Appendix.** Shared technical appendices: flag-setting rules, complete 256-byte opcode map, exception/fault model, worked encodings/test vectors/glossary, and a compact system-programming reference.

Volume 1 is complete and stable at this revision. Future operating-system facilities live in Volume 2 and the Appendix volume; they do not require changing Volume 1.

### Final changes in version 0.4.0

- **EFLAGS final layout:** `CF`=0, `PF`=1, `ZF`=2, `SF`=3, `OF`=4. `DEFINED_FLAGS_MASK = 0000001FH`.
- **Exception vectors renumbered:** `#DE`=0, `#UD`=1, `#GP`=2, `#PF`=3, `#FP`=4 (reserved for future FPU); vectors 5–15 reserved for future hardware exceptions; 16–255 system use.
- **Control registers:** implicit 32-bit register file indexed through 32-bit indices; `LDCR crIndex,dst` and `STCR src,crIndex` use the common operand tags with restricted operand classes.
- **CMS at `20H`:**
  - bits 1:0 current `CPL` (read-only);
  - bits 3:2 saved `RET_CPL`;
  - bit 4 `GIE`;
  - bit 5 `PE` (paging enable);
  - bit 10 `SAVED_GIE`.
- **Trap state is minimal:** hardware saves the return EIP and the previous CPL/GIE, records vector/error; it does **not** save `rSP`, EFLAGS, or general registers and does not stack a frame. OS entry/exit code handles those.
- **Paging base is `27H` (`PT_BASE`);** `TRAP_EIP`=`21H`, `TRAP_CAUSE`=`22H`, `PF_ADDR`=`23H`, timer registers=`24H`–`26H`.
- **Gates are control registers:** `INT_HANDLER(v)=10000H+2v`, `INT_ATTR(v)=10000H+2v+1`; `ENABLE` is in the attribute word, with DPL and TARGET_CPL. No vector-enable bitmap and no IPL.
- **New system instructions:** `LDCR`, `STCR`, `INT`, `IRET`, `TLBINV` (all / by VA), opcodes `30H`–`35H`.

## Architecture at a glance

| Property | Definition in revision 0.4.0 |
|:---|:---|
| Class | 32-bit, variable-length, register-memory CISC |
| General registers | 32: `r0` through `r31`, each 32 bits; low-byte aliases `r0L`–`r31L` |
| Stack pointer | `r2`, alias `rSP`; implicit only for `PUSH`, `POP`, `CALL`, `RET` |
| Integer data widths | Byte (8 bits) and dword (32 bits); no 16-bit operand forms |
| Address space | Flat 32-bit virtual; paging optional (10+10+12, 4 KB or 4 MB pages) |
| Privilege | Four rings: 0 kernel, 1–2 supervisor, 3 user |
| Byte order | Little-endian for multi-byte fields, memory data, addresses, displacements, immediates |
| Operand format | Uniform tagged operand stream; no RX, ModR/M, SIB, R3, or direction bits |
| Data-processing arity | Source-first: `src1,src2,dst`; unary/move `src,dst`; destination last |
| Memory operand limit | At most two explicit memory operand slots per instruction; three are `#UD` |
| Predicate prefix | Optional single byte `1111cccc`; sixteen condition codes; applies to any instruction |
| Instruction length | 1–20 bytes without prefix; 1–21 bytes with prefix |
| Flags | `EFLAGS` defined bits 0–4; mask `0000001FH`; no AF/DF |
| Control registers | Implicit 32-bit register file, 32-bit index; CPUID fields `00H`–`1FH`, system registers `20H`–`27H`, gates `10000H`–`101FFH` |
| Trap entry | Saves return EIP and old CPL/GIE; records cause/error; no stack push |
| Paging | Two-level 10+10+12; independent R/W/X/U bits, A/D bits; 4 KB and 4 MB pages |
| Timer | Core-local counter/compare with one-shot/periodic pending interrupt; vector 16–255 |
| Base exceptions | `#DE`=0, `#UD`=1, `#GP`=2, `#PF`=3, `#FP`=4 reserved |
| System instructions | `LDCR`, `STCR`, `INT`, `IRET`, `TLBINV`; five new families |
| Family/schema count | 52 families; 54 opcode schemas (`00H`–`35H`); 186 reserved primary bytes (`36H`–`EFH`); 16 predicate prefixes (`F0H`–`FFH`) |

The 47 base families are the non-destructive three-operand, two-operand, stack,
control-transfer, flag-access, bit, and atomic instructions of Volume 1. Five
Volume 2 families provide privileged programming. `SAL` is an alias for `SHL`.

## Repository map

| Path | Purpose |
|:---|:---|
| [README.md](README.md) | Project overview |
| [CLAUDE.md](CLAUDE.md) | Mandatory working constraints for collaborators and AI agents |
| [LICENSE](LICENSE) | Creative Commons Attribution-ShareAlike 4.0 International legal text |
| [.gitignore](.gitignore) | Rules for local build/PDF/tool intermediates |
| [.gitattributes](.gitattributes) | Line-ending and binary-file rules |
| [docs/](docs/01-introduction.md) | Volume 1, Volume 2, and Appendix Markdown sources |
| [NeoCISC32-v0.4.0-Volume1-Basic-Integer-Instructions.pdf](NeoCISC32-v0.4.0-Volume1-Basic-Integer-Instructions.pdf) | Final Volume 1 PDF |
| [NeoCISC32-v0.4.0-Volume2-Privileged-Programming.pdf](NeoCISC32-v0.4.0-Volume2-Privileged-Programming.pdf) | Volume 2 PDF |
| [NeoCISC32-v0.4.0-Appendix.pdf](NeoCISC32-v0.4.0-Appendix.pdf) | Shared Appendix PDF |

Volume 1 source files are `docs/01-*.md` through `docs/05*.md`; Volume 2 sources are under `docs/volume2/`; appendices are `docs/appendix-*.md`.

## Publication and development policy

The Markdown files are the source of truth. For revision 0.4.0 the three PDFs were generated from the frozen Markdown and are part of this release. After this release, subsequent development is **Markdown-only again**; do not rebuild or commit PDFs until the maintainer explicitly requests the next release build. Volume 1 is finalized; ordinary work on privileged features should modify Volume 2 and the Appendix only.

## Contributing

Read [CLAUDE.md](CLAUDE.md) before proposing or making a change. It records the documentation-only boundary, American-English rules, architectural invariants, synchronization requirements, validation expectations, and Git hygiene. In particular:

- Do not add implementation code, assemblers, simulators, build scripts, or generated toolchains to this repository.
- Do not rebuild PDFs during ordinary development after the v0.4.0 release.
- Preserve the finalized Volume 1 interface unless an explicit breaking revision is approved.

## License

Copyright © 2026 NeoCISC32 contributors.

The documentation and distributed PDFs in this repository are licensed under the [Creative Commons Attribution-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-sa/4.0/) (SPDX: `CC-BY-SA-4.0`). The full legal text is in [LICENSE](LICENSE). You may share and adapt the material for any purpose, provided you give appropriate attribution, link to the license, indicate changes, and distribute adaptations under the same license.

The Intel 80386 Programmer's Reference Manual is cited only as background and structural inspiration. It is not part of this repository and is not licensed under this project's license. NeoCISC32 is an independent architecture project and is not affiliated with or endorsed by Intel Corporation.
