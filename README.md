# NeoCISC32

**A 32-bit CISC instruction set architecture for research, teaching, and independent tool development.**

NeoCISC32 keeps a variable-length, memory-operand CISC programming model while
specifying a compact, uniform operand format and explicit privilege, paging,
and SIMD rules. The repository is an **ISA documentation project only**. It
contains architecture manuals, not an assembler, emulator, compiler, or
processor implementation.

## Revision 1.0.0

[Volume 1 — Basic Integer Instructions](NeoCISC32-v1.0.0-Volume1-Basic-Integer-Instructions.pdf) ·
[Volume 2 — Privileged Programming](NeoCISC32-v1.0.0-Volume2-Privileged-Programming.pdf) ·
[Volume 3 — Vector Extension](NeoCISC32-v1.0.0-Volume3-Vector-Extension.pdf) ·
[Appendix — Reference Tables and Examples](NeoCISC32-v1.0.0-Appendix.pdf)

The current Markdown sources and PDFs are revision **1.0.0**, December 2026.

## Source collections

1. **Volume 1: Basic Integer Instructions** — 47 base families and 48 base
   schemas at `00H`–`2FH`, uniform tagged operands, EIP-relative addressing,
   EFLAGS bits 0–4, the predicate prefix, and exception vectors 0–5.
2. **Volume 2: Privileged Programming** — CMS and other control registers,
   `LDCR`/`STCR`, gates and trap delivery, `INT`/`IRET`, `SAVED_GIE`,
   two-level paging and `TLBINV`, the core timer, CPL 3 debug support, and the
   shared privileged behavior used by SIMD.
3. **Volume 3: Vector Extension** — 32 × 512-bit vector registers, integer
   and IEEE 754 floating-point lanes, four mask registers and vector FP
   control state, 64-byte page-contained vector memory, integer division,
   direct constant loads, and the `SIMD_EN`/`#VC` lazy-save mechanism.
4. **Appendix: Reference Tables and Examples** — shared references for flag
   rules, the complete opcode and operand format, exceptions and memory
   ordering, worked encodings and glossary, and system tables.

Volume 2 sources are under `docs/volume2/`; Volume 3 sources are under
`docs/volume3/`; Volume 1 sources are the root `docs/01`–`05d` files; shared
appendices are `docs/appendix-*.md`.

## Architecture at a glance

| Property | Definition |
|:---|:---|
| Class | 32-bit, variable-length CISC; base integer plus a 512-bit SIMD extension |
| General registers | 32: `r0`–`r31`, each 32 bits; low-byte aliases `r0L`–`r31L` |
| Vector registers | 32: `v0`–`v31`, each 512 bits; full-width operations only |
| SIMD lane types | `int8`/`uint8`, `int16`/`uint16`, `int32`/`uint32`, `int64`/`uint64`, IEEE 754 `fp32`/`fp64` |
| Scalar FPU | None; floating-point operations are SIMD-only |
| Scalar/vector data exchange | Memory only; no direct GPR↔vector data move |
| Stack pointer | `r2`, alias `rSP`; implicit only for `PUSH`, `POP`, `CALL`, `RET` |
| Address space | Flat 32-bit virtual; optional 10+10+12 paging with 4 KB and 4 MB pages |
| Privilege | Four rings: 0 kernel, 1–2 supervisor, 3 user; SIMD instructions are unprivileged and available at every CPL |
| Byte order | Little-endian for multi-byte fields, data, addresses, displacements, immediates, and vector lanes |
| Operand format | Uniform tagged operand stream; vector domain additionally uses context-selected vector/memory/mask operands |
| Instruction length | 1–20 bytes without prefix; 1–21 bytes with prefix for scalar instructions; vector instructions are at most 12 bytes including prefix |
| Flags | `EFLAGS` bits 0–4; SIMD operations do not modify EFLAGS; vector FP flags live in `VFP_CSR` |
| Control registers | CPUID `00H`–`1FH`; system `20H`–`27H`; debug `28H`–`38H`; vector `39H`–`41H`; gates `10000H`–`101FFH` |
| Exception vectors | `#DE`=0, `#UD`=1, `#GP`=2, `#PF`=3, `#FP`=4 reserved, `#DB`=5, `#VC`=6; 7–15 reserved; 16–255 system |
| Scalar opcode schemas | 53 families, 55 schemas at `00H`–`35H` and `E0H`; vector escape at `C0H`; 184 reserved non-prefix primary bytes; 16 predicate prefixes |
| Vector operations | 59 VOP assignments; `C0H VOP VEXT` plus operand tags |
| SIMD memory | 64-byte-aligned, page-contained vector block; otherwise `#GP`; non-atomic byte-component order |
| SIMD masks | Four 64-bit control masks, `VMASK0`–`VMASK3`, with compare and logical mask operations |
| SIMD lazy save | `CMS.SIMD_EN` at bit 12; disabled SIMD raises hardware-only `#VC` at vector 6, including for reads of vector/control state |
| System/debug instructions | `LDCR`, `STCR`, `INT`, `IRET`, `TLBINV`; `BP` |

`SAL` is an alias for `SHL` and has no separate opcode. A scalar FPU and a
compound hardware state-save instruction are not part of the architecture.

## Publication and development policy

The Markdown files are the source of truth. Revision 1.0.0 publishes PDFs for
all four collections: Volume 1, Volume 2, Volume 3, and the Appendix. All PDFs
use the same minimal cover and editorial rules. During subsequent development,
do not rebuild PDFs until the maintainer explicitly requests a release build.

## Contributing

Read [CLAUDE.md](CLAUDE.md) before proposing or making a change. It records the
documentation-only boundary, American-English rules, architectural invariants,
synchronization requirements, validation expectations, and Git hygiene. In
particular:

- Do not add implementation code, assemblers, simulators, build scripts, or
  generated toolchains to this repository.
- Do not generate PDFs during ordinary development.
- Keep Volume 1, Volume 2, Volume 3, and Appendix semantics synchronized.

## License

Copyright © 2026 PhiLia093.

The documentation and distributed PDFs in this repository are licensed under
the [Creative Commons Attribution-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-sa/4.0/)
(SPDX: `CC-BY-SA-4.0`). The full legal text is in [LICENSE](LICENSE). You may
share and adapt the material for any purpose, provided you give appropriate
attribution, link to the license, indicate changes, and distribute adaptations
under the same license.
