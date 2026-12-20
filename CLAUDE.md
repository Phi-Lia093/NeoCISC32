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
  `.gitattributes`, and the final PDF generated from the manual sources.
  Do not add images, fonts, binary reference manuals, or third-party
  archives.
- Never copy the D: reference PDF, Intel text in bulk, or a third-party
  toolchain into the repository. The Intel manual is a private background
  reference, not project content.
- Only the final PDF is a tracked generated artifact. All intermediate
  files (`.build/`, `build/`, `out/`, caches, temporary conversions) remain
  untracked and ignored.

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

## Fixed architecture decisions for revision 0.1.0

Unless the maintainer explicitly approves a new revision, preserve every
item below.

1. **Scope:** the first edition is the base integer architecture. It
   includes data movement, stack operations, arithmetic, logical
   operations, shifts and rotates, bit operations, conditional
   operations, control transfer, and string operations. Floating point,
   SIMD, multimedia, coprocessor, I/O, debug, performance, and privileged
   system instructions are not part of this edition.
2. **CISC model:** variable-length instructions with register-memory
   operation forms, memory destinations, and complex addressing are
   intentional. Do not turn the project into a load/store or fixed-width
   RISC architecture.
3. **Clean-sheet encoding:** the encoding is new and designed for regular
   decoding. Do not restore Intel 80386 opcode numbers, prefixes, ModR/M
   quirks, accumulator-special forms, or binary compatibility. Keep the
   common ModR/M and SIB mechanism and familiar assembly-style syntax.
4. **Widths:** only byte (8-bit) and dword (32-bit) integer operands exist.
   Remove 16-bit operand forms, 16-bit stack forms, `CX`/`DX` loop or
   string counter state, operand-size and address-size overrides, and
   high-byte register aliases. Byte operations use only the low-byte
   alias of each of the eight general registers.
5. **Registers:** `EAX`, `ECX`, `EDX`, `EBX`, `ESP`, `EBP`, `ESI`, `EDI`
   are the eight GPR codes 0–7. Their low-byte aliases are `AL`, `CL`,
   `DL`, `BL`, `SPL`, `BPL`, `SIL`, `DIL`. The register code is identical
   for byte and dword accesses. There are no segment, control, or debug
   registers in this edition.
6. **Addressing:** 32-bit, flat, little-endian. Effective addresses use
   the documented ModR/M and SIB mechanism; 32-bit arithmetic wraps for
   address calculation. `ESP` cannot be a scaled index; `index = 100`
   means no index; the `mod = 00, r/m = 101` and SIB no-base forms carry a
   `disp32`.
7. **System direction:** flat, paged 32-bit virtual memory; four privilege
   rings exist, with ring 0 as kernel, ring 3 as user, and rings 1–2
   reserved for supervisor use. Paging formats, privilege transitions,
   exception-gate formats, and system instructions are reserved for a
   later volume. Do not silently add segment, LDT, TSS, call-gate,
   real-mode, virtual-8086, or 16-bit interrupt-gate machinery.
8. **Flags:** the `EFLAGS` bits defined in revision 0.1.0 are `CF` (0),
   `PF` (2), `AF` (4), `ZF` (6), `SF` (7), `DF` (10), and `OF` (11). All
   other bits read zero and ignore writes. Every flag output is defined;
   never introduce an "undefined flag" result or an instruction whose
   flag effect is left to the implementation.
9. **Exceptions:** the base synchronous exceptions are `#DE` (vector 0),
   `#UD` (vector 6), and `#PF` (vector 14). Preserve fault precision and
   the restart state of repeated string instructions. Do not add a new
   base exception without reviewing every affected instruction entry.
10. **No timing:** do not add cycle-count columns or implementation
    timings. Performance is outside the architectural specification.

## Decision control

Ask the maintainer before making any of these changes:

- adding, removing, or renaming an instruction, operand form, condition
  code, register, flag, exception, or field;
- changing any opcode assignment, reserved encoding, ModR/M or SIB rule,
  instruction length, immediate width, or sign-extension rule;
- changing arithmetic, shift/rotate, stack, string, conditional, or
  exception semantics, including previously defined edge cases;
- admitting any 16-bit, segmentation, real-mode, decimal, floating-point,
  SIMD, coprocessor, or privileged system facility into the base edition;
- changing the version number or claiming implementation conformance
  without evidence.

For smaller editorial fixes, proceed if they do not change normative
behavior. If an architectural choice is genuinely unresolved, ask the
maintainer and record the answer before writing around it. Do not guess
and then present a guess as settled architecture.

## Source of truth and synchronization

- The Markdown chapter files under `docs/` are the source of truth. The
  final PDF is a derived, distributable rendering. Never edit only the
  PDF and never treat the PDF as the editable source.
- After changing a normative rule, update every affected instruction
  entry, the overview, `README.md` if the high-level description changes,
  the flag appendix, the exception appendix, the opcode map, and worked
  examples. Check cross-references in both directions.
- File order for rendering is lexicographic over `docs/*.md`:
  `01-*`, `02-*`, `03-*`, `04-*`, `05-*` (including `05a`–`05d`), then
  `appendix-a-*` through `appendix-d-*`. Each `05[a-d]-*.md` file is a
  continuation of the single Instruction Set Reference chapter and begins
  with instruction entries at `##`, not a new `#` chapter heading.
- An instruction entry **MUST** use this sequence:
  1. `## MNEMONIC — Human-Readable Name`
  2. a three-column Markdown table: `Opcode | Instruction | Description`
  3. bold `**Operation**` with an executable-specification pseudocode
     block or a direct state assignment;
  4. bold `**Description**`;
  5. bold `**Flags Affected**`;
  6. bold `**Exceptions**`;
  7. optional bold `**Notes**`.
  Every flag not named in `Flags Affected` is unchanged. Every possible
  exception for the instruction is listed.
- New instruction entries go in alphabetical order by canonical mnemonic
  within the appropriate `05a`–`05d` chunk (or a new continuation chunk
  if the alphabet range no longer fits), the overview table is updated,
  and the family count in the overview introduction is corrected.
- Opcode tables in instruction entries use `/digit` for a group
  extension, `/0` when `reg` is reserved zero, and `+rd` for the low
  three opcode bits of `BSWAP` forms. Do not reuse the old conflicting
  `/digit` role when the bit-test instruction needs `reg` as the index
  register: register-index bit-test opcodes are `2C`–`2F`, while `34 /0`–
  `/3` are the immediate-index forms.
- After editing, regenerate the PDF from all sources and check page count,
  bookmarks, tables, cross-references, and representative pages. PDF and
  Markdown changes belong in the same commit unless the commit is
  explicitly editorial-only and touches neither.
- If a tool intermediate is produced inside the repository, it **MUST**
  be untracked and covered by `.gitignore`. Do not leave temporary files
  in `docs/` or at the repository root.

## Verification checklist for any change

1. Read the affected existing files before editing. Use targeted edits,
   not broad rewrites, when the intent is local.
2. Recompute or simulate every changed encoding and edge case. Confirm
   no opcode is assigned to two incompatible owners and that reserved
   bytes remain reserved. In particular check the opcode allocation table
   against the instruction entries and the primary map.
3. Confirm every flag that the instruction can write is defined by
   Appendix A or its own entry; confirm all other flags are said to be
   unchanged.
4. Confirm memory operands, stack effects, operand order, immediate
   extension, and wrap rules match across the entry, overview, and worked
   examples.
5. Confirm the manual stays entirely in en_US and contains no other
   language, no placeholder markers, and no implementation source.
6. Regenerate the final PDF, inspect its metadata and page count, verify
   that each instruction and appendix appears in the extracted text, and
   visually inspect the title page, table of contents, a dense encoding
   table, an instruction entry, and an appendix page.
7. Use `git status` to confirm only intended files are tracked. Do not
   commit build caches, extracted reference text, tool archives, or logs.

## Git and remote handling

Use the Git executable configured for the contributor's machine. On the
current Windows workstation, the MSYS Git executable may need to be
invoked by its full path because it is not on `PATH`. The repository's
remote is `origin`, branch `main`.

- Stage intended documentation files explicitly; never use a blind bulk
  stage that could include build output, a local reference PDF, or tools.
- Keep commits coherent and message them in imperative English, usually
  with a conventional prefix such as `docs:` or `chore:`. A revision
  that changes architecture should be one reviewable commit (or a small
  series) containing Markdown, README metadata if affected, and the
  regenerated PDF.
- Before committing, review `git diff --check`, the staged diff summary,
  and `git status --short`.
- Pull or fetch before integrating remote changes. Never force-push,
  rewrite shared history, or overwrite unrelated remote work. Push only
  ordinary fast-forward changes to the configured `main` after local
  verification.
- Do not commit any confidential material, credentials, machine-specific
  absolute paths, or the private reference manual.

## Licensing and attribution

The repository documentation is licensed under
**Creative Commons Attribution-ShareAlike 4.0 International
(CC-BY-SA-4.0)**. Keep the full legal text in `LICENSE` unmodified.
Attribution should name the NeoCISC32 Project and its contributors, cite
the manual and revision, link to the license, and indicate modifications
when redistributing adapted material. Third-party works mentioned as
background remain under their own terms and must not be copied into this
repository.

## Current publication

- Version: **0.1.0**, technical-review draft, December 2026.
- Manual title: *NeoCISC32 Instruction Set Architecture Manual, Volume 1:
  Base Integer Architecture*.
- Final tracked PDF: `NeoCISC32-ISA-Manual-v0.1.0.pdf`.
- Markdown chapter source: `docs/`.
- Current base family count: **65**.
- Current primary opcode table: all 256 byte values are accounted for in
  Appendix B; 150 primary bytes are defined and the rest are reserved.
