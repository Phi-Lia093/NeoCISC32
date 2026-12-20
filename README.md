# NeoCISC32

**A clean-sheet, 32-bit CISC instruction set architecture for research, teaching, and independent tool development.**

NeoCISC32 keeps the useful CISC programming model—variable-length encodings, memory operands, conditional operations, and complex addressing—while removing legacy mechanisms that make an architecture difficult to specify and implement. The repository is an **ISA documentation project only**. It contains architecture manuals, not an assembler, emulator, compiler, or processor implementation.

[Volume 1 — Basic Integer Instructions](NeoCISC32-v0.5.0-Volume1-Basic-Integer-Instructions.pdf) · [Volume 2 — Privileged Programming](NeoCISC32-v0.5.0-Volume2-Privileged-Programming.pdf) · [Appendix Markdown](docs/appendix-a-flag-rules.md) (Markdown only this release)

## Current edition

**Revision 0.5.0, December 2026.**

The manual uses three source collections:

1. **Volume 1: Basic Integer Instructions** — 47 base integer instruction families, the uniform tagged operand format, EIP-relative addressing, the final EFLAGS layout, predicate prefix, exception vectors 0–5, and the 256-byte base map. A PDF is generated.
2. **Volume 2: Privileged Programming** — control registers and `LDCR`/`STCR`, gates and trap delivery, `INT`/`IRET`, `SAVED_GIE`, two-level paging and `TLBINV`, the core timer, and CPL 3 debug support (`DBG_CTRL`, `DBG_ADDR0`–`14`, `DBG_STATUS`, `BP`, and `#DB`). A PDF is generated.
3. **Appendix** — shared Markdown appendices: flag-setting rules, complete opcode map, exception/fault model, worked encodings/test vectors/glossary, and system reference tables. **No v0.5.0 Appendix PDF is generated; the Markdown appendices are normative and updated.**

### Changes in version 0.5.0

- **EIP-relative addressing:** `dispMode=11` in the address descriptor selects `disp32` with an implicit EIP base. An index and scale are optional: `[EIP+disp32]` or `[EIP+index*scale+disp32]`. Absolute `[disp32]` remains `dispMode=10`; all 32 GPRs remain available as base/index.
- **Debug exception:** vector 5 is `#DB`. Vectors 6–15 remain reserved for future hardware exceptions; hardware interrupt sources remain 16–255. `#FP` remains reserved at vector 4.
- **`BP`:** one-byte opcode `E0H`, no operands; true-predicated form is the short form of software `INT 5`. `BP`/`INT 5` remain gate-governed when debug is disabled.
- **Debug registers:** `DBG_CTRL` at `28H`; `DBG_ADDR0`–`DBG_ADDR14` at `29H`–`37H`; read-only `DBG_STATUS` at `38H`. All are user-accessible. Address registers hold virtual addresses.
- **`DBG_CTRL`:** bit 0 `STEP`; bits 15:11 `R4..R0` for `DBG_ADDR0`–`4`; bits 10:6 `W4..W0` for `DBG_ADDR5`–`9`; bits 5:1 `X4..X0` for `DBG_ADDR10`–`14`. From bit 15 to bit 1 the mask is `RRRRRWWWWWXXXXX`.
- **`DBG_STATUS`:** read-only, same field layout as the breakpoint mask plus bit 0 `STEP_HIT`; overwritten on each `#DB`. Software `BP`/`INT 5` writes zero.
- **CMS bit 11 `DBG_EN`:** Kernel-only master enable. When zero, CPL 3 single-step and hardware breakpoints are inactive; user debug-register writes remain legal and are retained. `BP` and `INT 5` are not disabled by `DBG_EN`.
- **CPL 3 only:** hardware debug events are possible only at CPL 3 and with `DBG_EN=1`. `#DB` entry does not clear `STEP`; a CPL 3 handler must clear it, while a CPL 0 handler is outside debug scope.
- **`DBG_STATUS` and breakpoints:** read/write breakpoints match any byte of an actual data access, including implicit stack accesses; execute breakpoints compare the first instruction byte. Single-step is after a successfully completed CPL 3 instruction; an instruction that already raises another exception/trap is not additionally single-stepped.

## Architecture at a glance

| Property | Definition in revision 0.5.0 |
|:---|:---|
| Class | 32-bit, variable-length, register-memory CISC |
| General registers | 32: `r0` through `r31`, each 32 bits; low-byte aliases `r0L`–`r31L` |
| Stack pointer | `r2`, alias `rSP`; implicit only for `PUSH`, `POP`, `CALL`, `RET` |
| Integer data widths | Byte (8 bits) and dword (32 bits); no 16-bit operand forms |
| Address space | Flat 32-bit virtual; EIP-relative address form with optional index and `disp32`; paging optional (10+10+12, 4 KB or 4 MB pages) |
| Privilege | Four rings: 0 kernel, 1–2 supervisor, 3 user; hardware debug events only at CPL 3 |
| Byte order | Little-endian for multi-byte fields, memory data, addresses, displacements, immediates |
| Operand format | Uniform tagged operand stream; no RX, ModR/M, SIB, R3, or direction bits |
| Data-processing arity | Source-first: `src1,src2,dst`; unary/move `src,dst`; destination last |
| Memory operand limit | At most two explicit memory operand slots per instruction; three are `#UD` |
| Predicate prefix | Optional single byte `1111cccc`; sixteen condition codes; applies to any instruction |
| Instruction length | 1–20 bytes without prefix; 1–21 bytes with prefix |
| Flags | `EFLAGS` defined bits 0–4; mask `0000001FH`; no AF/DF |
| Control registers | CPUID `00H`–`1FH`; system `20H`–`27H`; debug `28H`–`38H`; gates `10000H`–`101FFH` |
| Trap entry | Saves return EIP and old CPL/GIE; records cause/error; no stack push |
| Paging | Two-level 10+10+12; independent R/W/X/U bits, A/D bits; 4 KB and 4 MB pages |
| Timer | Core-local counter/compare with one-shot/periodic pending interrupt; vector 16–255 |
| Exception vectors | `#DE`=0, `#UD`=1, `#GP`=2, `#PF`=3, `#FP`=4 reserved, `#DB`=5 |
| Debug | `DBG_CTRL`, `DBG_ADDR0`–`14`, `DBG_STATUS`; CMS bit 11 `DBG_EN`; `BP` at `E0H` |
| System/debug instructions | `LDCR`, `STCR`, `INT`, `IRET`, `TLBINV`; `BP` |
| Family/schema count | 53 families; 55 opcode schemas; defined `00H`–`35H` and `E0H`; 185 reserved primary bytes (`36H`–`DFH`, `E1H`–`EFH`); 16 predicate prefixes (`F0H`–`FFH`) |

The 47 base families are the non-destructive three-operand, two-operand, stack,
control-transfer, flag-access, bit, and atomic instructions of Volume 1. Five
Volume 2 system families plus `BP` complete the map. `SAL` is an alias for `SHL`.

## Repository map

| Path | Purpose |
|:---|:---|
| [README.md](README.md) | Project overview |
| [CLAUDE.md](CLAUDE.md) | Mandatory working constraints for collaborators and AI agents |
| [LICENSE](LICENSE) | Creative Commons Attribution-ShareAlike 4.0 International legal text |
| [.gitignore](.gitignore) | Rules for local build/PDF/tool intermediates |
| [.gitattributes](.gitattributes) | Line-ending and binary-file rules |
| [docs/](docs/01-introduction.md) | Volume 1, Volume 2, and Appendix Markdown sources |
| [NeoCISC32-v0.5.0-Volume1-Basic-Integer-Instructions.pdf](NeoCISC32-v0.5.0-Volume1-Basic-Integer-Instructions.pdf) | Volume 1 PDF |
| [NeoCISC32-v0.5.0-Volume2-Privileged-Programming.pdf](NeoCISC32-v0.5.0-Volume2-Privileged-Programming.pdf) | Volume 2 PDF |

Volume 1 source files are `docs/01-*.md` through `docs/05*.md`; Volume 2 sources are under `docs/volume2/`; appendices are `docs/appendix-*.md`. The v0.5.0 Appendix has no generated PDF.

## Publication and development policy

The Markdown files are the source of truth. For revision 0.5.0, Volume 1 and Volume 2 PDFs were generated from the frozen Markdown; **the Appendix is Markdown-only and no Appendix PDF is part of this release**. After this release, subsequent development is **Markdown-only again**; do not rebuild or commit PDFs until the maintainer explicitly requests the next release build. Volume 1 was revised for EIP-relative addressing and `#DB`; future debug/privileged work should change Volume 2 and the Appendix without unnecessary changes to Volume 1.

## Contributing

Read [CLAUDE.md](CLAUDE.md) before proposing or making a change. It records the documentation-only boundary, American-English rules, architectural invariants, synchronization requirements, validation expectations, and Git hygiene. In particular:

- Do not add implementation code, assemblers, simulators, build scripts, or generated toolchains to this repository.
- Do not rebuild PDFs during ordinary development after the v0.5.0 release.
- Preserve the v0.5.0 base interface unless an explicit later revision is approved.

## License

Copyright © 2026 NeoCISC32 contributors.

The documentation and distributed PDFs in this repository are licensed under the [Creative Commons Attribution-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-sa/4.0/) (SPDX: `CC-BY-SA-4.0`). The full legal text is in [LICENSE](LICENSE). You may share and adapt the material for any purpose, provided you give appropriate attribution, link to the license, indicate changes, and distribute adaptations under the same license.

The Intel 80386 Programmer's Reference Manual is cited only as background and structural inspiration. It is not part of this repository and is not licensed under this project's license. NeoCISC32 is an independent architecture project and is not affiliated with or endorsed by Intel Corporation.
