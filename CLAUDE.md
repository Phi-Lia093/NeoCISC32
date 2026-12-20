# CLAUDE.md — Project Rules for AI Agents and Collaborators

This file is mandatory reading before changing NeoCISC32. It protects the
documentation-only boundary, the current architectural decisions, and the
publication policy.

## Mission and hard boundary

NeoCISC32 is an **ISA documentation-only** project. It defines an
architecture; it does not implement, simulate, assemble, compile, or
benchmark one.

- **MUST NOT** add implementation code to this repository: no emulator,
  interpreter, assembler, disassembler, compiler, operating system,
  bootloader, firmware, executable code snippets, reference model,
  generator, test harness, CI workflow, package manifest, or build script.
- **MUST NOT** commit rendering tools, toolchains, fonts, third-party
  reference manuals, or private reference material. Keep local helpers
  outside the tracked tree.
- Permitted tracked content is: the English Markdown manual under `docs/`,
  `README.md`, this `CLAUDE.md`, the unmodified CC-BY-SA-4.0 `LICENSE`, the
  small `.gitignore` and `.gitattributes` files, and a release PDF only when
  the maintainer explicitly requests a release build.
- **During development, no PDF is produced, updated, or committed.** As of
  revision 0.3.0 the manual is Markdown-only until the final release freeze.
  Iteration, typo fixes, validation, and intermediate architectural revisions
  do not trigger a PDF build. Generate a PDF only when the maintainer says it
  is release time; a release PDF is then derived from frozen Markdown.
- The v0.2.0 PDF is retained only in the `v0.2.0` tag and history. It is not
  a working-tree file in revision 0.3.0 development.

## Language and style

- All repository prose and commit messages **MUST** be standard American
  English (`en_US`). Do not add prose in another language or parallel
  translations. The maintainer conversation may be in Chinese.
- Prefer plain American spelling and usage. Use RFC 2119 keywords only for
  normative requirements. Explain observable architecture, not
  implementation timing or a particular microarchitecture.
- Write original explanations. The 80386 manual may inspire organization and
  entry shape; do not reproduce its prose or imply that its encodings, modes,
  or removed features are normative here.
- Use code formatting consistently for mnemonics, registers, opcode values,
  tags, fields, flags, and exception names. Prose hexadecimal uses the
  trailing `H` convention; encoding-table bytes use uppercase hex.
- Markdown links between chapters include the target filename and anchor,
  such as `02-programming-model.md#flags-register`. No PDF links are kept in
  the development tree.

## Fixed architecture decisions for revision 0.3.0

Preserve these unless the maintainer explicitly approves another revision.

### Registers, stack, and flags

1. There are 32 general registers `r0`–`r31`, all 32-bit, each with a
   low-byte alias `r0L`–`r31L`. No high-byte register aliases and no old
   `EAX`–`EDI` names.
2. `r2` has the alias `rSP` and is used implicitly by `PUSH`, `POP`, `CALL`,
   and `RET`. `EIP` remains implicit. No other implicit GPR; no accumulator,
   high-half, loop counter, or string index.
3. `EFLAGS` is independent, 32 bits, not a GPR. Defined bits: `CF`=0,
   `PF`=2, `ZF`=6, `SF`=7, `OF`=11; mask `000008C5H`. Other bits read zero
   and ignore writes. `AF` and `DF` do not exist.
4. Explicit flag access uses `MOV` with `EFLAGS`, `CLF mask`, `STF mask`, and
   `RVF mask`. Mask/value operations never calculate arithmetic flags.
   `MOV src,EFLAGS` loads defined bits; `MOV EFLAGS,dst` stores the
   zero-extended defined bits. Ordinary `MOV` does not change EFLAGS.
5. Flat, paged 32-bit virtual memory; rings 0 (kernel), 3 (user), 1–2
   supervisor-reserved. Paging format, privilege transitions, and privileged
   instructions remain reserved for a later volume. No segmentation, real
   mode, virtual-8086, decimal, string, floating-point, SIMD, coprocessor,
   I/O, debug, or virtual-machine instructions.
6. The base data memory model is sequentially consistent. Only a
   memory-destination `CMPXCHG` is locked and atomic. Base exceptions are
   `#DE`=0, `#UD`=6, `#GP`=13, `#PF`=14. `#GP` is only misaligned locked
   `CMPXCHG`; its alignment check precedes paging and any memory `newSrc`
   read. All results are defined; no undefined flags.

### Uniform operand format

7. Every explicit operand of every instruction uses the new tagged operand
   stream. There is no RX, ModR/M, SIB, R3, direction bit, opcode-embedded
   register, or old v0.2 encoding. No dual format or legacy alias.
8. Operand tag: bits 7:5 = kind, bits 4:0 = register code or selector:
   - kind 0 `reg8`, tag `00H`–`1FH`;
   - kind 1 `reg32`, tag `20H`–`3FH`;
   - kind 2 `mem8`, tag `40H`;
   - kind 3 `mem32`, tag `60H`;
   - kind 4 `imm8`, tag `80H`, followed by one byte;
   - kind 5 `imm32`, tag `A0H`, followed by four bytes;
   - kind 6 special, tags `C0H`–`DFH`: payload 0 `EFLAGS`, 1 `REL32`
     (followed by signed 4-byte displacement), 2 `EA` (address expression
     only, for `LEA`), others reserved;
   - kind 7 reserved, `#UD`.
   For `mem8`, `mem32`, `imm8`, `imm32`, tag bits 4:0 MUST be zero.
9. Every memory/EA tag is followed by a little-endian 16-bit address
   descriptor:
   - bit 15 `Bpresent`, bit 14 `Ipresent`;
   - bits 13:12 scale (`00`=1, `01`=2, `10`=4, `11`=8);
   - bits 11:7 base code; bits 6:2 index code; bits 1:0 dispMode
     (`00` none, `01` disp8 signed, `10` disp32, `11` reserved).
   - If base absent, base field MUST be zero; if index absent, index and
     scale MUST be zero; if both absent, dispMode MUST be `10`; else `#UD`.
     No sentinel register: all 32 can be base and all 32 index.
10. Operand order is source-first: `src1,src2,dst`; unary/move `src,dst`.
    Destination is last and never immediate. A repeat of a source as
    destination is explicit in-place, not an implicit RMW.
11. An instruction may have at most **two explicit memory operand slots**.
    `ADD [memA],[memB],rD` and `ADD [memA],rS,[memA]` are allowed. Three
    memory slots raise `#UD`. Repeated same-address slots count as two and
    ordinary multi-memory instructions are not atomic. `LEA`'s `EA` and
    implicit stack accesses do not count as explicit slots.
12. No `Jcc`, `SETcc`, or `CMOVcc` opcode families. Optional single prefix
    `1111cccc` (`F0H`–`FFH`) applies to the next instruction; at most one;
    false means architectural NOP with no data accesses or data-dependent
    faults, but decode `#UD` and instruction-fetch `#PF` still apply. Prefix
    is part of instruction length and relative target base.

### Instruction catalog and arity

13. Exactly **47 families**: `ADC`, `ADD`, `AND`, `BSF`, `BSR`, `BSWAP`,
    `BT`, `BTC`, `BTR`, `BTS`, `CALL`, `CLF`, `CMP`, `CMPXCHG`, `DEC`,
    `DIV`, `IDIV`, `IMUL`, `IMULH`, `INC`, `IREM`, `JMP`, `LEA`, `MOV`,
    `MOVSX`, `MOVZX`, `MUL`, `MULH`, `NEG`, `NOP`, `NOT`, `OR`, `POP`,
    `PUSH`, `REM`, `RET`, `ROL`, `ROR`, `RVF`, `SAR`, `SBB`, `SHL`,
    `SHR`, `STF`, `SUB`, `TEST`, `XOR`. `SAL` is alias of `SHL`.
14. The following 23 are non-destructive three-operand families with source-
    first forms and **no old two-operand forms**:
    `ADD`, `ADC`, `SUB`, `SBB`, `AND`, `OR`, `XOR`, `MUL`, `IMUL`, `MULH`,
    `IMULH`, `DIV`, `REM`, `IDIV`, `IREM`, `SHL`/`SAL`, `SHR`, `SAR`,
    `ROL`, `ROR`, `BTS`, `BTR`, `BTC`.
    - Binary ALU: `src1,src2,dst`; `ADC`/`SBB` still take `CF` implicitly.
    - Multiply: `src1,src2,dst`; low/high forms as named.
    - Divide/remainder: `dividend,divisor,dst`.
    - Shift/rotate: `value,count,dst`; count is a control value, low 5 bits.
    - Bit modify: `bitBase,bitIndex,dst`; index is a control value, low 5 bits.
15. `BSWAP`, `INC`, `DEC`, `NEG`, `NOT` are non-destructive two-operand
    `src,dst`; their old single-operand in-place forms are removed.
    `MOV`, `MOVSX`, `MOVZX`, `LEA`, `BSF`, `BSR` stay two-operand.
    `CMP`, `TEST`, and `BT` are source-only and have no result destination.
    `NOP` has no operands.
16. `CMPXCHG` remains a dedicated three-operand instruction:
    `CMPXCHG rExpected,newSrc,dst`. `rExpected` MUST be a `reg32` and is
    read-write; `newSrc` may be any readable dword source (reg/mem/imm);
    `dst` is `reg32` or `mem32`. Memory dst is always locked and naturally
    aligned, requires write permission on either comparison outcome; if
    `newSrc` and dst are both memory they are exactly the two allowed slots.
    Alignment `#GP` is checked first; then memory `newSrc` is read, then the
    locked dst event. All inputs are read before writes; expected is updated
    with old dst on failure.
17. Widths: `ADD`, `ADC`, `SUB`, `SBB`, `AND`, `OR`, `XOR`, `CMP`, `TEST`,
    `MOV`, `NOT`, `NEG`, `INC`, `DEC`, `SHL`/`SAL`, `SHR`, `SAR`, `ROL`,
    `ROR` are byte-or-dword; `dst` selects width (for `CMP`/`TEST`, first
    non-immediate source; two immediates must be both `imm8` or both
    `imm32`). `MOVSX`/`MOVZX` are fixed byte source → dword destination.
    All other data operations and `LEA` destination are dword-only.
    A `reg8`/`mem8` data operand on a dword-only schema raises `#UD`.
18. `imm8` is a short dword scalar sign-extended when a dword schema accepts
    an immediate; it is not a byte operation. Byte operations accept only
    `imm8`, not `imm32`. Shift counts and bit indexes are width-neutral
    control values using low five bits and may be any read mode.
19. `MOV src,dst` uses source-first; byte/dword width comes from dst. Memory
    to memory is allowed (two slots, not atomic). `EFLAGS` is a special
    operand: `MOV EFLAGS,dst` writes flags to a dword reg/mem; `MOV
    src,EFLAGS` loads defined bits from a dword reg/mem/imm. Byte with EFLAGS
    is invalid. `MOVSX`/`MOVZX` accept byte register/memory/imm8 source and
    dword reg/mem dest. `LEA` source is `EA` only, dest `reg32`.
20. `JMP`/`CALL` target uses the standard operand tag: `REL32`, absolute
    `imm32`, `reg32`, or `mem32`; byte targets raise `#UD`. `RET` has no
    operand and opcode `23H`; `RET imm32` uses opcode `2FH` and only an
    `imm32` operand (no `imm8`). `PUSH` takes a dword reg/mem or imm8 short /
    imm32; `POP` takes dword reg/mem. Stack forms use `r2` implicitly.
21. Primary map is completely reassigned: opcodes `00H`–`2FH` are the 48
    schemas (47 families plus separate `RET imm32`), alphabetically by
    family; `30H`–`EFH` reserved; `F0H`–`FFH` predicate prefixes. Exact
    mapping is in Appendix B. Do not reuse v0.2 values or RX/ModRM/SIB.
22. Flags: all v0.2 definitions apply with renamed operands. `MUL` low
    `CF=OF` full-product overflow; `MULH`/`IMULH` clear `CF=OF`; `DIV`/
    `REM`/`IDIV`/`IREM` clear all five on success and preserve on `#DE`;
    shifts/rotates use count&31, zero count no change; bit tests set CF/clear
    OF/SF/PF and preserve ZF; `BSF`/`BSR` zero source sets ZF and leaves dst
    unchanged (memory dst not written); `CMPXCHG` flags from old expected −
    old dst. No AF/DF/undefined outputs.

### Removed forms and legacy exclusions

23. No old two-operand form of any of the 23 converted families; no old
    one-operand in-place form of `BSWAP`/`INC`/`DEC`/`NEG`/`NOT`. No RX,
    ModR/M, SIB, R3, direction bit, immediate-width opcode groups, or old
    v0.2 opcode values.
24. All v0.2 removals remain: `CLC`, `STC`, `CMC`, `CLD`, `STD`, `PUSHAD`,
    `POPAD`, `PUSHFD`, `POPFD`, `LEAVE`, `CDQ`, `RCL`, `RCR`, `LOOP`,
    `LOOPE`, `LOOPNE`, `JECXZ`, `XCHG`, `CMOVcc`, `Jcc`, `SETcc`, `MOVS`,
    `STOS`, `LODS`, `SCAS`, `CMPS`, repeat/string state, AF, DF.
25. Three or more explicit memory operands are forbidden; no absolute
    `imm8` JMP/CALL target; no `imm8` RET adjustment; no byte multiply/
    divide/bit-operate/CMPXCHG; no `MOV` to immediate.

## Decision control

Ask the maintainer before changing any of these: instruction set membership
or family count; register/flag/exception definitions; opcode assignment;
operand tag values or kinds; address-descriptor bit layout or presence
rules; source-first order; three-operand vs two-operand status; memory-slot
limit or two-memory semantics; packed/format or width rules; memory ordering;
or reintroducing a removed family or format. For editorial fixes that do not
change normative behavior, proceed. If a genuine ambiguity remains, ask and
record the answer before writing around it.

## Source of truth and synchronization

- `docs/*.md` are the source of truth. No PDF is maintained during
  development; do not build one unless the maintainer requests release.
- Documentation order: `01-*`, `02-*`, `03-*`, `04-*`,
  `05-instruction-reference.md`, `05a-reference-adc-to-bts.md`,
  `05b-reference-call-to-jmp.md`, `05c-reference-lea-to-push.md`,
  `05d-reference-rem-to-xor.md`, appendices A–D. Reference continuation files
  begin with `##`.
- Each instruction entry uses: `## MNEMONIC — Name`; `Opcode | Instruction
  | Description` table; `**Operation**`; `**Description**`; `**Flags
  Affected**`; `**Exceptions**`; optional `**Notes**`. Every flag not named
  stays unchanged. All operands use uniform tags; no RX/R3 tables.
- After changing a rule update all affected entries, overview, category
  statements, flag/exception/opcode appendices, examples, README/CLAUDE as
  needed. Check links and stale old-format language.
- No tool intermediates in the repository. `.gitignore` covers PDFs and
  local build/render/tooling artifacts. Do not commit caches or toolchains.

## Verification checklist for any change

1. Read affected files before editing; use targeted edits when possible.
2. Recompute tags both ways: reg/imm tags, all 32 base/index possibilities,
   no-index/no-base canonical rules, displacement sizes, max length 20/21.
3. Check every opcode assignment against Appendix B, the reference entries,
   and the 48-schema map: 00–2F defined, 30–EF reserved, F0–FF prefix.
4. Check arity/source order for every entry; confirm old two-operand forms of
   the 23 converted families are absent and no single-operand unary form
   remains.
5. Check widths: byte-or-dword set; dword-only set; `MOVSX`/`MOVZX`
    exception; `imm8` short scalar; byte-data-on-dword-only `#UD`; control counts.
6. Check memory slots ≤2 for every encoding and all examples; verify two
   memory sources, same-address two-slot RMW, and three-memory rejection.
7. Check `CMPXCHG` expected `reg32`, memory `newSrc`, two memory slots,
   `#GP` before paging/source read, destination write permission both paths.
8. Check flags: only CF/PF/ZF/SF/OF; all defined; no AF/DF; check special
   `MOV` forms and zero count/source, large count, division edge cases.
9. Run Markdown checks: table cell count, heading anchors, local links,
    code fences, unfinished-marker/UTF-8/non-English scan, `git diff --check`.
10. Do not generate a PDF during development. At an explicitly requested
    release, build once from frozen Markdown and inspect metadata, contents,
    bookmarks, links, dense tables, and pages before committing the release
    PDF.

## Git and remote handling

Use the Git executable configured on the machine; on the current Windows
workstation, the MSYS Git executable may need its full path. Remote `origin`,
branch `main`. Keep the annotated tags `v0.1.0` and `v0.2.0` on their original
commits; never rewrite shared history or force-push. Stage intended files
explicitly; no blind bulk staging that could include PDF/tool artifacts.
Commit messages are clear imperative English. Fetch before final
integration; push ordinary fast-forward `main` and the release tag.

## Licensing and attribution

The repository documentation and any release PDF are licensed under
**Creative Commons Attribution-ShareAlike 4.0 International
(CC-BY-SA-4.0)**. Keep `LICENSE` legal text unmodified. Attribution should
name the NeoCISC32 Project and contributors, cite the manual/revision, link
the license, and indicate modifications when redistributing adapted material.
Third-party background works remain under their own terms and must not be
copied into this repository.

## Current publication

- Revision: **0.3.0**, development snapshot, December 2026.
- Manual: *NeoCISC32 Instruction Set Architecture Manual, Volume 1: Base
  Integer Architecture*.
- Source: `docs/**/*.md`; **no PDF in the current development tree**.
- Previous editions: tags `v0.1.0` (05a7300) and `v0.2.0` (5ac04f4); v0.2.0
  includes the last published PDF, retained only in its tag/history.
- Families: **47**; opcode schemas: **48**; defined primary bytes: **48**
  (`00H`–`2FH`); reserved non-prefix bytes: **192** (`30H`–`EFH`); predicate
  prefixes: **16** (`F0H`–`FFH`); total **256**.
- Three-operand families: **23**; special three-operand `CMPXCHG`: 1;
  unary non-destructive two-operand: 5; maximum explicit memory slots: 2.
- Release PDF: deferred until an explicit final-release request.
