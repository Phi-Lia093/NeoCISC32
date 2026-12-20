# CLAUDE.md — Project Rules for AI Agents and Collaborators

This file is mandatory reading before changing NeoCISC32. It protects the
project's documentation-only boundary, architectural decisions, and
publication quality. Follow it together with higher-priority instructions
from the session or the maintainer.

## Mission and hard boundary

NeoCISC32 is an **ISA documentation-only** project. Its purpose is to
define an architecture in prose and tables, not to implement, simulate,
assemble, compile, or benchmark one.

- **MUST NOT** add implementation code of any kind to this repository:
  no emulator, interpreter, assembler, disassembler, compiler, operating
  system, bootloader, firmware, C/assembly snippets meant to execute,
  reference model, generator, test harness, CI workflow, package manifest,
  or build script.
- **MUST NOT** commit the toolchain used to render the PDF. Keep local
  helpers and render tools outside the tracked tree and remove or ignore
  their output. `.gitignore` lists the expected local build and render
  intermediates.
- Permitted tracked content is limited to the ISA manual in English
  Markdown under `docs/`, the user-facing `README.md`, this `CLAUDE.md`,
  the unmodified CC-BY-SA-4.0 legal text in `LICENSE`, `.gitignore`,
  `.gitattributes`, and the one current final PDF generated from the manual
  sources. Do not add images, fonts, binary reference manuals, or
  third-party archives. Older manual PDFs remain available through Git tags
  and history, not as extra working-tree files.
- Never copy the D: reference PDF, Intel text in bulk, or a third-party
  toolchain into the repository. The Intel manual is a private background
  reference, not project content.
- Only the current final PDF is a tracked generated artifact. All
  intermediate files (`.build/`, `build/`, `out/`, caches, temporary
  conversions) remain untracked and ignored.

## Language and style

- All repository prose, commit messages, comments in documentation, and
  PDF text **MUST** be written in standard American English (`en_US`). Do
  not add prose in any other natural language, and do not add parallel
  translations. ASCII identifiers and the documented mathematical or
  typographic symbols (for example, em dash, multiplication sign, arrows,
  and minus sign) are acceptable inside English documentation.
- Prefer plain American spelling and usage: `behavior`, `normalize`,
  `sign-extended`, `little-endian`, `serialize`, `canceled`. Avoid British
  spelling and mixed locale variants.
- Use RFC 2119 keywords (`MUST`, `MUST NOT`, `REQUIRED`, `SHALL`, `SHOULD`,
  `MAY`, `OPTIONAL`) only for normative requirements. Explain observable
  results; do not present implementation timing, pipelining, or a specific
  microarchitecture as architecture.
- Write original explanations. It is fine to follow the 80386 manual's
  chapter and instruction-entry structure, but do not reproduce its prose
  wholesale or imply that its encodings, modes, or legacy features are
  normative here.
- Use code formatting consistently for mnemonics, register names, opcode
  values, field names, bit names, and exception names. In prose, write
  hexadecimal numbers with the trailing `H` convention used by the manual
  (for example, `0F7FH`) and byte values in tables in uppercase hex.
- Keep identifiers, filenames, anchors, link targets, and code-facing names
  ASCII and stable. Headings and prose are en_US text and may use the
  standard em dash in an entry title such as `ADD — Add`. Do not rename a
  published section anchor without updating every link.
- Write a link to another chapter as a repository-relative Markdown link
  that includes the target filename and anchor, such as
  `02-programming-model.md#flags-register`, so it works when a chapter is
  browsed on its own. The PDF build normalizes such links to internal
  anchors in the concatenated manual.

## Fixed architecture decisions for revision 0.2.0

Unless the maintainer explicitly approves a new revision, preserve every
item below. Revision 0.2.0 deliberately breaks revision 0.1.0.

### Registers and encoding

1. There are **32 general registers**, `r0`–`r31`, each 32 bits. Every
   register has a low-byte alias `rXL`; for example `r9L` is bits 7:0 of
   `r9`. There are no high-byte aliases and no old `EAX`–`EDI` names.
2. `r2` has the alternate name `rSP`. `PUSH`, `POP`, `CALL`, and `RET` use
   `r2` implicitly as the stack pointer. It is the only implicit general
   register. `EIP` remains implicit. There is no fixed accumulator, fixed
   high-half register, fixed counter, or fixed string index.
3. Register codes are five bits. Three low bits live in ModR/M or SIB and
   the high two bits live in the **mandatory RX byte** immediately after
   the opcode for every opcode that uses ModR/M. RX layout is
   `R[1:0] | X[1:0] | B[1:0] | reserved[1:0]`; reserved bits MUST be zero.
   RX is part of the instruction format, not an optional prefix.
4. For SIB, `index=100` with `RX.X=00` is no index; with nonzero `RX.X`,
   `r12`, `r20`, and `r28` are real indexes. Thus `r4` is the only register
   that cannot be used as an index. `r5` with `mod=00` and `RX.B=00`
   requires a displacement; nonzero `RX.B` makes `r13`, `r21`, and `r29`
   usable without displacement. There is no EIP-relative addressing.
5. `CMPXCHG` has an **R3 byte** after RX and before ModR/M: bits 7:5 are
   reserved zero and bits 4:0 hold `rExpected`. ModR/M `reg` is `rNew` and
   `r/m` is the destination. No other instruction has R3.

### Predicate prefix

6. The only prefix is the optional **predicate prefix** `1111cccc`:
   high nibble `1111`, low nibble one of the sixteen conditions. Bytes
   `F0H`–`FFH` are prefix bytes and MUST NOT be used as primary opcodes.
   The prefix byte is `F0H + cc`.
7. At most **one** predicate prefix may precede an instruction. A second
   prefix raises `#UD`. The prefix applies to exactly the following
   instruction and is included in its length, including relative branch
   target calculation.
8. A prefixed instruction executes normally when the condition is true.
   When false it is a NOP: no register, flag, stack pointer, memory, lock,
   or operand access happens, and no data-dependent `#DE`, `#GP`, or `#PF`
   is raised. Decode validation and `#UD` still occur; instruction-fetch
   `#PF` still applies. The predicate is evaluated from the EFLAGS value
   before the instruction.
9. There are **no `Jcc`, `SETcc`, or `CMOVcc` opcode families**. A
   conditional branch is `PRED cc JMP`; a conditional move is
   `PRED cc MOV`; every other base instruction can be prefixed the same
   way. Documentation writes the prefix as `PRED cc instruction`.
10. The sixteen conditions are `O`, `NO`, `B`/`C`/`NAE`, `AE`/`NB`/`NC`,
    `E`/`Z`, `NE`/`NZ`, `BE`/`NA`, `A`/`NBE`, `S`, `NS`, `P`/`PE`,
    `NP`/`PO`, `L`/`NGE`, `GE`/`NL`, `LE`/`NG`, and `G`/`NLE`, with codes
    `0`–`F` in that order.

### Flags

11. `EFLAGS` is an **independent 32-bit register**, not one of `r0`–`r31`
    and with no low-byte alias. The only defined bits are `CF` (0), `PF`
    (2), `ZF` (6), `SF` (7), and `OF` (11). `DEFINED_FLAGS_MASK` is
    `000008C5H`. All other bits read zero and ignore writes.
12. `AF` and `DF` are removed. Do not reintroduce half-carry, BCD,
    direction-flag, string, or rotate-through-carry behavior.
13. Explicit EFLAGS access is limited to `MOV r32,EFLAGS`,
    `MOV EFLAGS,r32`, `MOV EFLAGS,imm32`, `CLF mask`, `STF mask`, and
    `RVF mask`. A mask may be `r32` or `imm32` where the entries list it;
    only mask bits in `000008C5H` participate. These instructions do not
    perform ordinary arithmetic flag calculations.
14. `MOV` never performs an automatic flag update. Ordinary `MOV` leaves
    EFLAGS unchanged; forms with EFLAGS as destination replace only its
    defined bits from the source. Arithmetic, compare, bit, shift,
    multiply, divide, remainder, and `CMPXCHG` instructions still update
    their documented condition flags automatically. `ADC`/`SBB` still use
    `CF`; predicate prefixes still test flags. All flag outputs are defined.
15. No flag result is undefined. `CLF`, `STF`, and `RVF` affect only bits
    selected by the operand mask; `BSF`/`BSR` leave zero-source destination
    unchanged; shifts and rotates define zero-count and large-count cases.

### Instruction set and semantics

16. The base instruction set contains exactly **47 families**:
    `ADC`, `ADD`, `AND`, `BSF`, `BSR`, `BSWAP`, `BT`, `BTC`, `BTR`, `BTS`,
    `CALL`, `CLF`, `CMP`, `CMPXCHG`, `DEC`, `DIV`, `IDIV`, `IMUL`, `IMULH`,
    `INC`, `IREM`, `JMP`, `LEA`, `MOV`, `MOVSX`, `MOVZX`, `MUL`, `MULH`,
    `NEG`, `NOP`, `NOT`, `OR`, `POP`, `PUSH`, `REM`, `RET`, `ROL`, `ROR`,
    `RVF`, `SAR`, `SBB`, `SHL`, `SHR`, `STF`, `SUB`, `TEST`, `XOR`.
    `SAL` is an alias of `SHL`; it is not an additional opcode family.
17. These families are removed and MUST NOT reappear as current features:
    `CLC`, `STC`, `CMC`, `CLD`, `STD`, `PUSHAD`, `POPAD`, `PUSHFD`, `POPFD`,
    `LEAVE`, `CDQ`, `RCL`, `RCR`, `LOOP`, `LOOPE`, `LOOPNE`, `JECXZ`,
    `XCHG`, `CMOVcc`, `Jcc`, `SETcc`, `MOVS`, `STOS`, `LODS`, `SCAS`, and
    `CMPS`. Repeat prefixes, string-control bytes, and all string state are
    removed as well.
18. Shift/rotate counts are an immediate `imm8` or an explicit `rXL`
    register operand. The count is read before any destination write and
    masked with `AND 31`. Rotate-through-carry instructions do not exist.
    Shift instruction opcodes are `30`/`31` with group extensions for
    immediate counts and `60`–`69` with `ModR/M.reg` as the count register
    for register counts.
19. Multiplication/division use explicit two-address operands:
    `MUL`, `IMUL`, `MULH`, `IMULH`, `DIV`, `REM`, `IDIV`, `IREM`.
    Low-half `MUL`/`IMUL` set `CF`/`OF` on overflow and return the low
    dword; `MULH`/`IMULH` return the high dword and clear `CF`/`OF`.
    `IMUL` keeps `imm8`/`imm32` forms; `MUL` has no immediate form.
    Division/remainder use a single dword dividend (no high-half register)
    and clear all five condition flags on success. `IDIV` has the signed
    overflow `#DE`; `IREM` only has the zero-divisor `#DE`.
20. `CMPXCHG r/m32, rExpected, rNew` is dword-only and explicit.
    `old ← DEST`, flags from `rExpected − old`; if equal `DEST ← rNew`,
    otherwise `rExpected ← old`. All inputs are read before writes.
    Memory form is always locked, must be a naturally aligned dword, and
    requires write permission regardless of whether the comparison
    succeeds. Alignment is checked before paging: misalignment raises
    `#GP`, while a non-writable or inaccessible page raises `#PF` even
    when the destination does not equal `rExpected`. Register form is
    ordinary. There is no unlocked memory form and no separate `LOCK` or
    string primitive.
21. The base data memory model is sequentially consistent for ordinary
    reads/writes and locked memory `CMPXCHG`. Do not weaken this without a
    new approved revision. Page tables and privilege transitions remain
    reserved for a later volume.
22. Base exceptions are `#DE` (0), `#UD` (6), `#GP` (13), and `#PF` (14).
    `#GP` is only for misaligned locked `CMPXCHG`. No string restart state
    exists. `EIP` remains a 32-bit implicit instruction pointer because the
    privilege and MMU interface are intentionally kept simple.

### System direction and remaining omissions

23. Flat, paged 32-bit virtual memory; four privilege rings exist, with
    ring 0 as kernel, ring 3 as user, and rings 1–2 reserved for supervisor
    use. Paging formats, privilege transitions, exception-gate formats, and
    privileged/system instructions are reserved for a later volume. No
    segmentation, real mode, virtual-8086 mode, LDT, TSS, call gate, or
    16-bit interrupt gate may be added silently.
24. Floating-point, SIMD, coprocessor, I/O-space, cache-control, debug,
    performance-monitoring, multimedia, and virtual-machine instructions
    are outside this edition.
25. No instruction timing or microarchitecture is specified.

## Decision control

Ask the maintainer before changing any of these:

- adding, removing, or renaming an instruction family, condition code,
  register, flag, exception, or architectural field;
- changing opcode assignments, RX/R3 layout, prefix encoding, ModR/M or
  SIB rules, immediate widths, or sign-extension rules;
- changing arithmetic, flag, predicate, stack, atomic, memory-ordering, or
  exception behavior, including previously defined edge cases;
- removing or weakening the single-prefix rule, sequential consistency, or
  the `CMPXCHG` alignment/lock rule;
- reintroducing 16-bit, segmentation, decimal, floating-point, string,
  coprocessor, privileged-system, or timing material;
- changing the revision number or claiming implementation conformance
  without evidence.

For editorial fixes that do not change normative behavior, proceed. If a
genuine architectural ambiguity remains, ask the maintainer and record the
answer before writing around it.

## Source of truth and synchronization

- The Markdown chapter files under `docs/` are the source of truth. The
  final PDF is a derived rendering. Never edit only the PDF and never treat
  the PDF as an editable source.
- After changing a normative rule, update every affected instruction entry,
  overview tables, README if user-facing facts change, flag appendix,
  exception appendix, opcode map, and worked examples. Check cross-links
  in both directions.
- Lexicographic documentation order is: `01-*`, `02-*`, `03-*`, `04-*`,
  `05-instruction-reference.md`, the continuation chunks
  `05a-reference-adc-to-bts.md`, `05b-reference-call-to-jmp.md`,
  `05c-reference-lea-to-push.md`, `05d-reference-rem-to-xor.md`, then
  `appendix-a-*` through `appendix-d-*`. Each `05[a-d]-*.md` file continues
  the single Instruction Set Reference chapter and begins with `##`, not a
  new `#` chapter.
- An instruction entry MUST use this sequence:
  1. `## MNEMONIC — Human-Readable Name`
  2. a three-column Markdown table: `Opcode | Instruction | Description`
  3. bold `**Operation**` with pseudocode or a direct state assignment;
  4. bold `**Description**`;
  5. bold `**Flags Affected**`;
  6. bold `**Exceptions**`;
  7. optional bold `**Notes**`.
  Every flag not named in `Flags Affected` is unchanged. RX is implied for
  every table row with a ModR/M operand; R3 appears only for `CMPXCHG`.
  There are no `Jcc`, `SETcc`, or `CMOVcc` entries.
- New instruction entries go in alphabetical order within the appropriate
  `05a`–`05d` chunk (or a new continuation chunk if an alphabet range no
  longer fits). Update the overview and the **47-family** count.
- If a tool intermediate is produced inside the repository, it MUST be
  untracked and covered by `.gitignore`. Do not leave temporary files in
  `docs/` or at the repository root.

## Verification checklist for any change

1. Read affected files before editing; use targeted edits when possible.
2. Recompute every changed encoding and edge case. Check opcode allocation
   against entries and the primary map, including group extensions and
   reserved bytes. Preserve `F0`–`FF` as prefix bytes.
3. Check flags: only `CF`, `PF`, `ZF`, `SF`, `OF` exist. Confirm `AF` and
   `DF` do not reappear as live state. Confirm every flag an instruction
   writes is defined, and all other flags are described as unchanged.
4. Check predicate semantics for false target: decode `#UD` still occurs;
   data exceptions, memory accesses, locks, and writes are suppressed;
   prefix is counted in instruction length and relative targets.
5. Check all 32 registers and low-byte aliases in examples and entries;
   remember RX is mandatory with ModR/M and `r2` is `rSP`.
6. Confirm the manual is en_US only, contains no placeholders, and contains
   no implementation code or committed toolchain.
7. Regenerate the final PDF with the current version, inspect metadata,
   page count, bookmarks, links, dense tables, instruction entries,
   appendices, and rendering. Clean up ignored intermediates before final
   status review.
8. Use `git status` and `git diff --check`; stage intended files explicitly.
   Never commit caches, extracted reference text, tool archives, logs, or
   machine-specific paths.

## Git and remote handling

Use the Git executable configured for the contributor's machine. On the
current Windows workstation, the MSYS Git executable may need to be invoked
by its full path because it is not on `PATH`. The repository's remote is
`origin`, branch `main`.

- Keep the annotated `v0.1.0` tag on the original commit; do not rewrite
  it. Revision work for 0.2.0 proceeds on `main`.
- Stage intended documentation files explicitly; never use a blind bulk
  stage that could include build output, a local reference PDF, or tools.
- Use clear imperative English commit messages, for example
  `docs: redesign NeoCISC32 registers and encoding for v0.2.0`.
- Before committing, review `git diff --check`, cached diff summary, and
  `git status --short`.
- Fetch before integrating remote work. Never force-push, rewrite shared
  history, or overwrite unrelated remote work. Push ordinary fast-forward
  `main` and the release tags after local verification.
- Do not commit credentials, machine-specific absolute paths, private
  reference manuals, or tool archives.

## Licensing and attribution

The repository documentation is licensed under
**Creative Commons Attribution-ShareAlike 4.0 International
(CC-BY-SA-4.0)**. Keep the full legal text in `LICENSE` unmodified.
Attribution should name the NeoCISC32 Project and its contributors, cite
the manual and revision, link to the license, and indicate modifications
when redistributing adapted material. Third-party background works remain
under their own terms and must not be copied into this repository.

## Current publication

- Version: **0.2.0**, technical-review draft, December 2026.
- Manual title: *NeoCISC32 Instruction Set Architecture Manual, Volume 1:
  Base Integer Architecture*.
- Final tracked PDF: `NeoCISC32-ISA-Manual-v0.2.0.pdf`.
- Markdown chapter source: `docs/`.
- Current base family count: **47**.
- Primary opcode map: 256 byte values are accounted for; 101 non-prefix
  primary opcodes are defined, 139 non-prefix primary opcodes are reserved,
  and 16 bytes (`F0H`–`FFH`) are predicate prefixes.
- History: annotated tag `v0.1.0` marks the superseded eight-register
  edition; `v0.2.0` marks the current revision.
