# CLAUDE.md — Project Rules for AI Agents and Collaborators

This file is mandatory reading before changing NeoCISC32. It protects the
documentation-only boundary, the current architecture, and the publication
policy.

## Mission and hard boundary

NeoCISC32 is an **ISA documentation-only** project. It defines an
architecture; it does not implement, simulate, assemble, compile, or
benchmark one.

- **MUST NOT** add implementation code to this repository: no emulator,
  interpreter, assembler, disassembler, compiler, operating system,
  bootloader, firmware, executable code snippets, reference model, generator,
  test harness, CI workflow, package manifest, or build script.
- **MUST NOT** commit rendering tools, toolchains, fonts, third-party reference
  manuals, or private reference material. Keep local helpers outside the
  tracked tree.
- Permitted tracked content: English Markdown under `docs/`, `README.md`,
  this `CLAUDE.md`, unmodified CC-BY-SA-4.0 `LICENSE`, `.gitignore`,
  `.gitattributes`, and release PDFs explicitly approved for a release.
- The **last committed release** is v0.5.0, whose tracked PDFs were
  `NeoCISC32-v0.5.0-Volume1-Basic-Integer-Instructions.pdf` and
  `NeoCISC32-v0.5.0-Volume2-Privileged-Programming.pdf`.
- The current **v1.0.0 final-volume review** generates
  `NeoCISC32-v1.0.0-Volume1-Basic-Integer-Instructions.pdf` and
  `NeoCISC32-v1.0.0-Volume2-Privileged-Programming.pdf`. These drafts are
  intentionally uncommitted and untracked until the maintainer approves them.
- The **Appendix is Markdown-only**. Do not generate or track an Appendix
  PDF unless the maintainer explicitly requests one.
- After this release, development is **Markdown-only** until the maintainer
  explicitly requests the next release PDF build. Do not rebuild PDFs during
  ordinary development. At a requested release, rebuild only the volumes the
  maintainer requests and validate them.

## Language and style

- All repository prose and commit messages **MUST** be standard American
  English (`en_US`). Conversation with the maintainer may be Chinese.
- Prefer plain American spelling and usage. Use RFC 2119 keywords only for
  normative requirements. Explain observable architecture, not timing or a
  particular microarchitecture.
- Write original explanations. The 80386 manual may inspire organization and
  entry shape; do not reproduce its prose or imply its legacy features are
  normative.
- Use code formatting for mnemonics, registers, opcode values, tags, fields,
  flags, and exception names. Prose hexadecimal uses a trailing `H`; encoding
  table bytes use uppercase hex.
- Markdown links between files include the target filename and anchor. For
  links from Volume 2 use paths relative to `docs/volume2/`; from Volume 1 or
  appendices use paths relative to `docs/`.

## Final-volume editorial and cover rules (v1.0.0)

Finalized volumes describe the architecture **as it is**. They MUST NOT contain
revision histories, changelogs, "Changes in ..." sections, old/new comparisons,
removed/former/legacy instructions or formats, or previous-version references.
Do not compare the architecture with i386, the 80386, other architectures, or
legacy designs, and do not list absent external features for contrast (for
example, no fixed accumulator, no implicit high-half register, no implicit
loop counter, or no implicit index register). State the current operands,
registers, encodings, and rules directly and positively.

This rule targets historical and external-comparison prose, not ordinary
technical uses of words such as "change" for architectural state transitions or
"old" for the value before an instruction updates it. Normative statements that
a current encoding is reserved, illegal, non-atomic, or unavailable remain
valid when they define present behavior. The internal invariant notes below
may name legacy constructs for rule enforcement; those notes are never to be
copied into a finalized volume.

- **Revision string:** finalized volumes use `1.0.0` on the cover, running
  headers, contents pages, and PDF metadata.
- **Minimal cover:** the first page contains only the dark title header
  (`ARCHITECTURE SPECIFICATION · VOLUME N`, `NeoCISC32`, `INSTRUCTION SET
  ARCHITECTURE MANUAL`, the volume subtitle, and `Volume N · Revision 1.0.0 ·
  December 2026`) and the bottom copyright footer. Do not include a lede
  sentence, descriptive feature/tagline line, or a
  `REVISION / STATUS / LICENSE` grid.
- **Attribution:** the cover copyright reads `© 2026 PhiLia093`; PDF metadata
  author is `PhiLia093`. Keep the CC BY-SA 4.0 licence notice and `LICENSE`
  itself intact unless explicitly instructed otherwise.
- **Final PDF names:**
  `NeoCISC32-v1.0.0-Volume1-Basic-Integer-Instructions.pdf` and
  `NeoCISC32-v1.0.0-Volume2-Privileged-Programming.pdf`.
- Apply the same style if the Appendix or another volume is later finalized.
- Unless the maintainer explicitly requests a commit, treat v1.0.0 final
  volume drafts as uncommitted review artifacts. Do not push or commit them.

## The three source collections

- **Volume 1: Basic Integer Instructions — revision 1.0.0 (final review).** Source:
  `docs/01-introduction.md`, `02-programming-model.md`,
  `03-instruction-encoding.md`, `04-instruction-set-overview.md`,
  `05-instruction-reference.md`, and `05a`–`05d` reference files.
  It has the 47 base families, 48 base schemas, final EFLAGS layout, EIP-relative
  addressing, and exception vectors 0–5.
- **Volume 2: Privileged Programming — revision 1.0.0 (final review).** Source:
  `docs/volume2/01`–`07`:
  privileged programming model, traps/interrupts, MMU, core timer, debug
  support, system instruction reference, and OS initialization/flows.
- **Appendix — Markdown only.** Source: `docs/appendix-a` through
  `appendix-e`. A–D are shared flag/opcode/exception/example references; E is
  the compact system-programming reference table. Appendices are not inside
  Volume 1's PDF and have no PDF in this review. The Appendix has not yet
  received the v1.0.0 editorial cleanup.
- PDF generation is local tooling only (not tracked). Historical release
  artifacts live in their tags: v0.1.0 and v0.2.0 contain their own PDFs,
  v0.3.0 is Markdown-only, v0.4.0 carried three PDFs (Volume 1, Volume 2,
  Appendix), and v0.5.0 carried Volume 1 and Volume 2 only. The v1.0.0
  Volume 1 and Volume 2 final-review drafts are not yet committed.

## Volume 1 invariants (v1.0.0)

### Registers, flags, and vectors

1. 32 GPRs `r0`–`r31`, all 32-bit; low-byte aliases `r0L`–`r31L`; no high-byte
   aliases or old EAX-style names.
2. `r2` alias `rSP`; implicit for `PUSH`, `POP`, `CALL`, `RET`. `EIP` is
   implicit. No other implicit GPR; no accumulator, high-half, loop counter.
3. **EFLAGS:** `CF`=0, `PF`=1, `ZF`=2, `SF`=3, `OF`=4; defined mask
   `0000001FH`; other bits read zero and ignore writes. AF/DF do not exist.
   `CLF`/`STF`/`RVF` and `MOV EFLAGS` use this mask.
4. Explicit flag access: `MOV` with `EFLAGS`, `CLF mask`, `STF mask`,
   `RVF mask`. Ordinary `MOV` and mask operations do not calculate arithmetic
   flags. `MOV src,EFLAGS` loads defined bits; `MOV EFLAGS,dst` stores them
   zero-extended; neither changes the source. Hardware does not save EFLAGS.
5. **Vectors:** `#DE`=0, `#UD`=1, `#GP`=2, `#PF`=3, `#FP`=4 (reserved for a
   future FPU; no current producer), `#DB`=5 (debug exception); 6–15 reserved
   for future hardware exceptions; 16–255 system use. Base integer
   instructions produce #DE/#UD/#GP/#PF; `#DB` comes from CPL 3 debug events
   or software `INT 5`/`BP`.
6. Predicate prefix remains optional single `1111cccc` (`F0`–`FF`); at most
   one; false suppresses data reads/writes/faults but decode #UD and fetch
   #PF remain. Prefix is counted in relative branch length. No Jcc/SETcc/
   CMOVcc families.

### Unified operand format and EIP-relative addressing

7. Every explicit operand uses the tagged stream. No RX, ModR/M, SIB, R3,
   direction bit, old opcode, or dual format. Tag kinds: reg8 `00–1F`, reg32
   `20–3F`, mem8 `40`, mem32 `60`, imm8 `80`+1B, imm32 `A0`+4B; special
   `C0` EFLAGS / `C1` REL32 / `C2` EA; others reserved `#UD`. Memory/immediate
   tags have low five bits zero.
8. Memory/EA address descriptor is 16-bit little-endian: bit15 Bpresent,
   bit14 Ipresent, bits13:12 scale (1/2/4/8), bits11:7 base, bits6:2 index,
   bits1:0 dispMode. `dispMode` values: `00` none, `01` disp8, `10` disp32,
   `11` EIP-relative disp32. Absent base field zero; absent index ⇒ index+scale
   zero. No sentinel register code: all 32 GPRs usable as base and index.
9. **EIP-relative form:** `dispMode=11` means implicit EIP base plus disp32;
   it requires Bpresent=0 and base=0. Index/scale are optional:
   `[EIP+disp32]` or `[EIP+index*scale+disp32]`. EIP is not a register code.
   `EIP_next` is the address after the complete instruction, including prefix
   and immediate bytes; `EA = (EIP_next + index*scale + disp32) mod 2^32`.
   Absolute `[disp32]` remains Bpresent=0, Ipresent=0, dispMode=10. No
   EIP-relative disp8. `LEA` can use the same descriptor without data access.
10. Operand order source-first: `src1,src2,dst`, unary/move `src,dst`;
    destination last and never immediate. Max two explicit memory operand
    slots; repeated same address counts two; ordinary multi-memory operations
    are not atomic; three slots #UD. `EA` for LEA and implicit stack accesses
    are not explicit memory slots.
11. Widths: `ADD ADC SUB SBB AND OR XOR CMP TEST MOV NOT NEG INC DEC SHL/SAL
    SHR SAR ROL ROR` byte/dword; `MOVSX/MOVZX` fixed byte→dword; all other data
    ops and LEA dest dword-only. Byte reg/mem data on dword-only #UD. `imm8` is
    short sign-extended dword scalar in dword scalar ops, and byte value for
    byte/MOVSX/MOVZX sources. Shift counts/bit indexes are width-neutral low
    five bits.
12. 23 three-operand families: ADD ADC SUB SBB AND OR XOR MUL IMUL MULH IMULH
    DIV REM IDIV IREM SHL SHR SAR ROL ROR BTS BTR BTC; no old two-operand
    forms. Five non-destructive unary two-op: BSWAP INC DEC NEG NOT (no old
    one-op forms). CMP/TEST/BT source-only no dest. `CMPXCHG rExpected,newSrc,dst`
    remains special: expected reg32 read-write, newSrc any readable dword,
    dst reg32/mem32, memory dst always locked/aligned/write-permission both
    outcomes, all inputs read before writes.
13. Memory operand atomic/ordering and flag rules of Volume 1 remain fixed;
    no flag outputs are undefined; no AF/DF.

## Privileged programming invariants (Volume 2)

### Control registers, instructions, and gates

14. Control register file implicit, each 32-bit, index full 32-bit. Assigned:
    - `00H`–`1FH` CPUID0–31: read-only zero, any CPL can `LDCR`; `STCR` #GP.
    - `20H` CMS; `21H` TRAP_EIP; `22H` TRAP_CAUSE; `23H` PF_ADDR;
      `24H` TIMER_COUNT; `25H` TIMER_COMPARE; `26H` TIMER_CTRL_STATUS;
      `27H` PT_BASE.
    - `28H` DBG_CTRL; `29H`–`37H` DBG_ADDR0–14; `38H` DBG_STATUS.
    - `10000H+2v` handler; `10000H+2v+1` gate attr; `v=0..255`.
    - Other indices #UD. System 20–27/gates are K-only. Debug 28–37 are R/W
      at all CPL; DBG_STATUS is R at all CPL and write #GP. Reserved fields
      read zero/write ignore unless stated.
15. `LDCR crIndex,dst`: crIndex imm32/reg32; **dst reg32 only**. `STCR src,crIndex`:
    src and crIndex imm32/reg32 only. No memory, imm8, reg8, or other tags;
    otherwise #UD. Not privileged opcodes; per-CR access checks. No EFLAGS
    change. Index snapshot before writing dst/CR. An unassigned imm32 index
    is a decode #UD even under a false predicate; an unassigned reg32 index
    is an execution-time #UD suppressed by a false predicate.
16. CMS bits: 1:0 CPL RO; 3:2 RET_CPL RW; 4 GIE; 5 PE (paging enable);
    10 SAVED_GIE; 11 DBG_EN; others reserved. Any `STCR` to CMS or PT_BASE
    invalidates all TLB even if PE unchanged. RET_CPL and SAVED_GIE are
    hardware-written on trap; Kernel may read/write for contexts.
17. `TRAP_CAUSE` low8 vector, high24 error code. For #PF bits 8=P,9=W,10=U,
    11=X,12=RSVD; other errors zero. PF_ADDR is last #PF virtual address,
    only updated on #PF. TRAP_EIP state depends on exception/INT/hardware.
18. Gate attr bits: 0 ENABLE, 2:1 DPL, 4:3 TARGET_CPL; rest reserved. No
    bitmap and no priority/IPL. `#DB` uses gate 5; a hardware debug #DB uses
    synchronous exception rules; `BP`/INT 5 use software INT rules including
    DPL.
19. `CMS.DBG_EN` is Kernel-only R/W and never automatically changed. When 0,
    CPL 3 single-step and hardware breakpoints are disabled, but debug
    registers remain user R/W and retain values. `BP` and INT 5 are not
    disabled by DBG_EN.
20. **Debug controls:** DBG_CTRL bit0 STEP; bits15:11 `R4..R0` for
    DBG_ADDR0–4 (read); bits10:6 `W4..W0` for DBG_ADDR5–9 (write); bits5:1
    `X4..X0` for DBG_ADDR10–14 (execute). Read from bit15 to bit1 the mask is
    `RRRRRWWWWWXXXXX`; within each group lowest name = lowest bit (R0 bit11,
    W0 bit6, X0 bit1). DBG_ADDRn is a 32-bit virtual address.
21. **DBG_STATUS (38H):** read-only, same R/W/X bit positions as DBG_CTRL and
    bit0 STEP_HIT; bits31:16 reserved zero. Hardware overwrites it on each
    #DB delivery: debug events set exact hit/step bits; BP/INT 5 write zero.
    Reads do not clear; not cleared by IRET; reset zero. It is a snapshot,
    not a pending register.
22. **Debug scope:** hardware debug events exist only at CPL 3 and with
    DBG_EN=1. CPL 0–2 fetches/data/instructions never trigger these.
    Execute breakpoint compares first-byte EIP including prefix, triggers after
    fetch/decode but before execution; fetch/decode faults win. Data R/W
    breakpoints match any byte of actual CPL 3 data access, including implicit
    stack access; not instruction fetch or page walks. Data debug trap occurs
    after successful completion; other exception/trap wins and no extra
    data/step #DB. Execute breakpoint is not suppressed by false predicate.
23. **Single-step:** only for an instruction that begins and completes at CPL3
    without exception/trap; check `DBG_EN=1` and `STEP=1` at completion
    (current value). It raises #DB after instruction with TRAP_EIP=next. A
    false-predicated normal/BP/INT instruction still counts for single-step if
    no own trap; a true BP/INT is not additionally stepped. `STCR` setting
    STEP=1 at CPL3 is followed by #DB on completion; clearing STEP stops it.
    No automatic clear on #DB entry. Gate5 target CPL0 is outside debug scope;
    a CPL3 handler must clear STEP as its first instruction. A CPL3 handler
    cannot re-arm STEP and return by IRET without an immediate #DB at the
    target before it executes; sustained single-step uses a CPL0–2 handler.
    A synchronous debug #DB precedes pending maskable hardware interrupts at
    that boundary.
24. **BP:** opcode `E0H`, no operands, 1 byte (2 with prefix); true-predicated
    equivalent to `INT 5` with next TRAP_EIP, error zero, gate5 DPL/ENABLE/
    target checks; false predicate no trap; not gated by DBG_EN. Delivery
    writes zero to DBG_STATUS. BP has no memory access.

### Traps, GIE, MMU, timer

25. `INT`: any readable source, low8 vector 0–255; ignores GIE; gate checks
    ENABLE/current CPL≤DPL/TARGET_CPL≤current CPL else #GP. `INT` to0–15 is
    allowed when gate permits. Hardware interrupt sources (timer/external)
    still only 16–255.
26. On any trap: TRAP_EIP←return EIP; CMS.RET_CPL←CPL; CMS.SAVED_GIE←GIE;
    CMS.CPL←gate.TARGET_CPL; CMS.GIE←0; TRAP_CAUSE←(err<<8)|v; on #PF
    PF_ADDR←faulting VA; then EIP←handler. It MUST NOT write a stack or alter
    rSP/EFLAGS/GPRs/PE/PT_BASE/debug registers. Hardware saves only the minimal
    EIP/CPL/GIE state.
27. IRET: require RET_CPL≥current CPL else #GP; EIP←TRAP_EIP, CPL←RET_CPL,
    GIE←SAVED_GIE. Does not restore/alter EFLAGS or rSP and never pops stack;
    does not modify debug state. A false predicate suppresses return. No
    privilege raise.
28. One trap-state set; nested traps overwrite EIP/cause/RET_CPL/SAVED_GIE;
    nested #PF also PF_ADDR. Handler must save before nesting. GIE is saved in
    SAVED_GIE and cleared on entry. No priority; hardware pending eligible
    sources choose lowest vector.
29. Hardware saves no GPR/EFLAGS/rSP. OS entry code switches stack/saves
    context in software; single-core absolute kernel scratch assumed. Trap does
    not switch page-table root; handler/scratch/stack must be mapped under
    current root. SMP is unsupported by these registers.
30. Timer: count increments while ENABLE; compare sets PENDING; one-shot clears
    ENABLE; periodic resets count. CR26 bits0 ENABLE,1 PERIODIC,2 IRQ_ENABLE,
    15:8 VECTOR (16–255 if IRQ enabled),31 PENDING RO/W1C. STCR leaving
    IRQ_ENABLE=1 with VECTOR<16 -> #GP no change. Delivery clears pending;
    lowest vector wins.
31. MMU: PT_BASE bits31:12 root physical base, low12 reserved; CMS.PE paging
    enable; 10+10+12, 4KB and 4MB PS PDE. Entry bits V0,R1,W2,X3,U4,A5,D6,PS7
    (PDE only), software11:8, physical31:12 (large PDE uses31:22; 21:12 zero).
    4KB effective R/W/X/U = AND PDE/PTE; 4MB only PDE; CPL3 requires U at all
    levels; CPL0–2 ignore U; R/W/X independent. Hardware A/D; A/D metadata may
    survive a later fault. PTE.PS=1 or reserved malformed entry -> #PF with
    P=0,RSVD=1. TLBINV op34 all, 35 va imm32/reg32 K only; any STCR CMS or
    PT_BASE flushes all; no ASID. #PF vector3, TRAP_CAUSE bits, PF_ADDR.
32. New opcodes: 30H LDCR,31H STCR,32H INT,33H IRET,34H TLBINV,35H TLBINV va,
    E0H BP. 47 base +5 system +1 debug = **53 families**, 48+6+1 = **55
    schemas**; defined bytes `00H`–`35H` and `E0H`; reserved non-prefix
    `36H`–`DFH` and `E1H`–`EFH` =185; predicate prefixes F0–FF =16; total256.
    `SAL` alias SHL. System/debug instructions do not modify EFLAGS.
33. Do not add unapproved opcodes, control registers, debug events, priority/IPL,
    trap-stack frames, hardware SP/flags save, or change debug event timing
    without explicit approval.

## Removed/excluded forms

34. No old two-op forms of converted families, no old one-op unary forms, no
    RX/ModR/M/SIB/R3/direction bit/v0.2 opcode values.
35. Removed legacy families remain absent: CLC STC CMC CLD STD PUSHAD POPAD
    PUSHFD POPFD LEAVE CDQ RCL RCR LOOP LOOPE LOOPNE JECXZ XCHG CMOVcc Jcc
    SETcc MOVS STOS LODS SCAS CMPS; no repeat/string state; AF/DF gone.
36. Volume 2 excludes floating-point execution, SIMD, I/O-space, cache
    control, debug beyond the defined CPL3 facilities, virtualization,
    priority interrupt controller, ASID/PCID, SMP per-core bases, and OS policy.
    `#FP` is reserved only.

## Decision control

Ask before changing family counts, opcodes, EFLAGS layout/vector numbering,
operand tag/address rules, EIP-relative rules, any CR index/bit, debug
event/step/breakpoint semantics, gate rules, trap state, GIE/SAVED_GIE,
MMU formats, timer behavior, or reintroducing removed features. Editorial
fixes that do not change normative behavior may proceed; record answers to
real ambiguities before writing around them.

## Source of truth and synchronization

- Markdown is normative. The current v1.0.0 Volume 1 and Volume 2 PDFs are
  uncommitted final-review artifacts; the Appendix is Markdown-only and has not
  yet received the v1.0.0 editorial cleanup. v0.5.0 remains the last committed
  release. After review, do not rebuild PDFs until an explicit release request.
- Volume 1 sources are root docs `01`–`05d`; Volume 2 is `docs/volume2/`;
  appendices are root `docs/appendix-a`..`appendix-e`.
- Instruction entries use `## MNEM — Name`, `Opcode | Instruction |
  Description`, then Operation, Description, Flags Affected, Exceptions,
  optional Notes. No RX/R3 tables. Volume 2 file order is:
  `01-privileged-programming-model.md`, `02-traps-and-interrupts.md`,
  `03-memory-management.md`, `04-core-timer.md`, `05-debug-support.md`,
  `06-system-instruction-reference.md`, `07-os-entry-and-initialization.md`.
- Update every affected reference, appendix, example, README/CLAUDE statement
  together. Check links and stale versions/counts.
- No toolchain/intermediates in repo. `.gitignore` still unignores only the
  two committed v0.5.0 release PDFs; the v1.0.0 review PDFs are intentionally
  untracked until approval.

## Verification checklist

1. Volume 1: 47 base families/48 base schemas 00–2F; EIP-relative
   `dispMode=11` optional index and absolute mode10 unchanged; base vectors
   0–5 with #DB; flags mask1F bits0–4; no AF/DF or old forms; links/anchors.
2. Volume 2: CR map incl debug 28–38; access classes; CMS bit11 DBG_EN;
   CPL3-only debug, gating, single-step timing/no auto clear, R/W/X mask
   mapping, DBG_STATUS overwrite/RO, BP/INT5 unaffected by DBG_EN, gates,
   MMU/timer unchanged; final-volume text is current-state only.
3. Appendix Markdown: map 55 defined/185 reserved/16 prefix =256 incl BP E0;
   address descriptor and #DB; debug tables; A–E all updated; no Appendix PDF.
4. Final-review PDFs: the two v1.0.0 files exist; minimal header-plus-copyright
   covers, author/copyright PhiLia093, revision 1.0.0, separate contents/page
   numbering; metadata; bookmarks; internal links; dense tables. Old v0.5.0
   PDFs remain tracked only until an approved release cleanup.
5. Run Markdown checks (tables, fences, links/anchors, markers, English,
   trailing whitespace), `git diff --check`, exact staged file review.
6. Keep old tags intact. Do not commit or push the current v1.0.0 review unless
   the maintainer explicitly approves; after approval update release metadata
   and tag v1.0.0.

## Git and remote

Use MSYS Git on this workstation if needed. Never force-push/rewrite history.
The current v1.0.0 final-volume review is explicitly **do not commit, do not
push**. When the maintainer approves a release, stage only the intended files,
replace the old release PDFs, update README/.gitignore and release metadata,
and push a normal fast-forward main plus the new version tag.

## License

Documentation and release PDFs are CC-BY-SA-4.0; keep `LICENSE` unchanged.
Attribute the copyright holder shown in the volume (currently `PhiLia093`),
cite manual/revision, link the license, indicate modifications; third-party
background material is not project content.

## Current publication

- **Last committed release:** v0.5.0, December 2026 (Volume 1 and Volume 2
  PDFs; Appendix Markdown-only).
- **Uncommitted review state:** Volume 1 and Volume 2 are edited as revision
  1.0.0 final volumes, with minimal covers, author/copyright `PhiLia093`,
  current-state-only prose, and new PDFs
  `NeoCISC32-v1.0.0-Volume1-Basic-Integer-Instructions.pdf` and
  `NeoCISC32-v1.0.0-Volume2-Privileged-Programming.pdf`. Do not commit or push
  until the maintainer approves.
- Architecture counts remain: Volume 1 has 47 base families and 48 base
  schemas at `00H`–`2FH`; Volume 2 adds five system families plus `BP`, giving
  53 families and 55 schemas at `00H`–`35H` and `E0H`; 185 reserved primary
  bytes and 16 predicate prefixes. EFLAGS bits0–4/mask1F; vectors0–5 (`#DB`=5).
- Appendix remains Markdown-only and has not yet received the v1.0.0 editorial
  cleanup. README and `.gitignore` still describe the committed v0.5.0 release.
- Prior releases: v0.1.0/v0.2.0 have their own PDFs, v0.3.0 is Markdown-only,
  v0.4.0 carried three PDFs.
