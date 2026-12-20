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
  `.gitattributes`, and the three release PDFs for v0.4.0.
- For v0.4.0 the maintainer explicitly requested the three release PDFs:
  - `NeoCISC32-v0.4.0-Volume1-Basic-Integer-Instructions.pdf`
  - `NeoCISC32-v0.4.0-Volume2-Privileged-Programming.pdf`
  - `NeoCISC32-v0.4.0-Appendix.pdf`
- After this release, development is **Markdown-only** until the maintainer
  explicitly requests the next release PDF build. Do not rebuild PDFs during
  ordinary development. At a requested release, rebuild all affected volumes
  from frozen Markdown and validate them.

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

## The three-volume release

- **Volume 1: Basic Integer Instructions** is finalized at v0.4.0.
  Source: `docs/01-introduction.md`, `02-programming-model.md`,
  `03-instruction-encoding.md`, `04-instruction-set-overview.md`,
  `05-instruction-reference.md`, and `05a`–`05d` reference files.
  It contains the 47 base families and the final EFLAGS/vector layout.
  Future privileged work MUST NOT require editing Volume 1.
- **Volume 2: Privileged Programming.** Source: `docs/volume2/01`–`06`.
  It defines control registers, `LDCR`/`STCR`, gates, traps, `INT`/`IRET`,
  paging, `TLBINV`, the timer, `SAVED_GIE`, and the five system family
  entries.
- **Appendix.** Source: `docs/appendix-a` through `appendix-e`.
  A–D are shared flag/opcode/exception/example references; E is the compact
  system-programming reference table. Appendices are not inside Volume 1's
  PDF. The three PDFs use separate covers, contents, and page numbering.
- PDF generation is local tooling only (not tracked). Historical release
  artifacts live in their tags: v0.1.0 and v0.2.0 contain their own PDFs,
  v0.3.0 is Markdown-only, and v0.4.0 carries the three release PDFs.

## Final Volume 1 architecture invariants

### Registers, flags, and vectors

1. 32 GPRs `r0`–`r31`, all 32-bit; low-byte aliases `r0L`–`r31L`; no high-byte
   aliases or old EAX-style names.
2. `r2` alias `rSP`; used implicitly by `PUSH`, `POP`, `CALL`, `RET`. `EIP`
   implicit. No other implicit GPR; no accumulator, high-half, loop counter.
3. **Final EFLAGS layout:** `CF`=0, `PF`=1, `ZF`=2, `SF`=3, `OF`=4. Defined
   mask `0000001FH`; other bits read zero and ignore writes. AF/DF do not
   exist. `CLF`/`STF`/`RVF` and `MOV EFLAGS` use this mask.
4. Explicit flag access: `MOV` with `EFLAGS`, `CLF mask`, `STF mask`,
   `RVF mask`. Ordinary `MOV` and the mask operations do not calculate
   arithmetic flags. `MOV src,EFLAGS` loads defined bits; `MOV EFLAGS,dst`
   stores them zero-extended; neither changes the source. Never restore
   `EFLAGS` from a trap register—hardware does not save it.
5. **Final exception vectors:** `#DE`=0, `#UD`=1, `#GP`=2, `#PF`=3, `#FP`=4
   (reserved for a future FPU; no current producer); 5–15 reserved for future
   hardware exceptions; 16–255 system use. Base integer instructions produce
   only #DE/#UD/#GP/#PF (the base #GP reason is misaligned locked CMPXCHG;
   Volume 2 adds privileged #GP causes).
6. Predicate prefix remains optional single `1111cccc` (`F0`–`FF`); at most
   one; false suppresses data reads/writes/faults but decode #UD and fetch
   #PF remain. Prefix is counted in relative branch length. No Jcc/SETcc/
   CMOVcc families.

### Unified operand format

7. Every explicit operand uses the tagged stream. No RX, ModR/M, SIB, R3,
   direction bit, old opcode, or dual format. Tag kinds: reg8 `00–1F`, reg32
   `20–3F`, mem8 `40`, mem32 `60`, imm8 `80`+1B, imm32 `A0`+4B; special
   `C0` EFLAGS / `C1` REL32 / `C2` EA; others reserved `#UD`. Memory/immediate
   tags have low five bits zero.
8. Memory/EA address descriptor is 16-bit little-endian: bit15 Bpresent,
   bit14 Ipresent, bits13:12 scale (1/2/4/8), bits11:7 base, bits6:2 index,
   bits1:0 dispMode (0/1=disp8/2=disp32/3 reserved). Absent base/index fields
   and scale zero; both absent requires disp32. No sentinel hole: all 32
   registers usable as base and index.
9. Operand order source-first: `src1,src2,dst`, unary/move `src,dst`; destination
   last and never immediate. Repeating destination is explicit in-place.
   Max two explicit memory operand slots; repeated same address counts two;
   ordinary multi-memory operations are not atomic; three slots #UD. `EA` for
   LEA and implicit stack accesses are not explicit memory slots.
10. Widths: `ADD ADC SUB SBB AND OR XOR CMP TEST MOV NOT NEG INC DEC SHL/SAL
    SHR SAR ROL ROR` byte/dword; `MOVSX/MOVZX` fixed byte→dword; all other data
    ops and LEA dest dword-only. Byte reg/mem data on dword-only #UD. `imm8` is
    short sign-extended dword scalar in dword scalar ops, and byte value for
    byte/MOVSX/MOVZX sources. Shift counts/bit indexes are width-neutral low
    five bits.
11. 23 three-operand families: ADD ADC SUB SBB AND OR XOR MUL IMUL MULH IMULH
    DIV REM IDIV IREM SHL SHR SAR ROL ROR BTS BTR BTC; no old two-operand
    forms. Five non-destructive unary two-op: BSWAP INC DEC NEG NOT (no old
    one-op forms). CMP/TEST/BT source-only no dest. `CMPXCHG rExpected,newSrc,dst`
    remains special: expected reg32 read-write, newSrc any readable dword,
    dst reg32/mem32, memory dst always locked/aligned/write-permission both
    outcomes, all inputs read before writes.
12. Memory operand atomic/ordering and flag rules of Volume 1 remain fixed;
    no flag outputs are undefined; no AF/DF; existing undefined-free cases
    (zero count, zero source, etc.) remain.

## Privileged programming invariants (Volume 2)

### Control registers and instructions

13. Control register file implicit, each 32-bit, index full 32-bit. Assigned:
    - `00H`–`1FH` CPUID0–31: read-only zero, any CPL can LDCR; STCR #GP.
    - `20H` CMS; `21H` TRAP_EIP; `22H` TRAP_CAUSE; `23H` PF_ADDR;
      `24H` TIMER_COUNT; `25H` TIMER_COMPARE; `26H` TIMER_CTRL_STATUS;
      `27H` PT_BASE; `10000H+2v` handler; `10000H+2v+1` gate attr.
    - Other index #UD. All 20–27 and gates are Kernel-only; insufficient
      privilege/write to read-only whole register #GP. Reserved fields read
      zero/write ignore unless stated.
14. `LDCR crIndex,dst`: crIndex imm32/reg32; **dst reg32 only**. `STCR src,crIndex`:
    src and crIndex imm32/reg32 only. No memory, imm8, reg8, or other tags;
    otherwise #UD. Not privileged opcodes; per-CR access checks. No EFLAGS
    change. Index snapshot before writing dst/CR. An unassigned imm32 index
    is a decode #UD even under a false predicate; an unassigned reg32 index
    is an execution-time #UD suppressed by a false predicate.
15. CMS bits: 1:0 CPL RO; 3:2 RET_CPL RW; 4 GIE; 5 PE (paging enable);
    10 SAVED_GIE; others reserved. No IPL. Any `STCR` to `CMS` or `PT_BASE`
    invalidates all TLB, even if PE is unchanged. RET_CPL and SAVED_GIE are
    hardware-written on trap; Kernel may
    read/write for contexts.
16. `TRAP_CAUSE` low8 vector, high24 error code. For #PF bits 8=P,9=W,10=U,
    11=X,12=RSVD; other errors zero. `PF_ADDR` is last #PF virtual address,
    only updated on #PF. `TRAP_EIP` state depends on exception/INT/hardware.
17. Gate attr bits: 0 ENABLE, 2:1 DPL, 4:3 TARGET_CPL; rest reserved. No
    vector bitmap and no priority/IPL. 256 gates at 10000H–101FFH.

### Traps, INT/IRET, GIE

18. Vector-space rules: synchronous exceptions 0–4; hardware interrupt sources
    (timer/external) must use 16–255; software `INT` may use any 0–255 subject
    to its gate. `INT` ignores GIE; source any readable tag, low8 vector.
19. Software INT gate conditions: ENABLE=1, current CPL ≤ DPL, TARGET_CPL ≤
    current CPL; else #GP. Hardware gate conditions: vector16–255, GIE=1,
    ENABLE=1, TARGET_CPL ≤ current CPL; otherwise not eligible (no state
    change). Synchronous exceptions ignore GIE/DPL, require ENABLE=1 and
    TARGET_CPL ≤ current CPL; if gate unusable -> fatal stop. #FP reserved.
20. On any trap with vector v/error err, hardware atomically:
    `TRAP_EIP←return EIP`, `CMS.RET_CPL←CPL`, `CMS.SAVED_GIE←GIE`,
    `CMS.CPL←gate.TARGET_CPL`, `CMS.GIE←0`, `TRAP_CAUSE←(err<<8)|v`, and on
    #PF `PF_ADDR←faulting VA`, then `EIP←handler`. It MUST NOT write stack,
    change rSP/EFLAGS/GPRs/PE/PT_BASE. Trap entry saves minimal EIP/CPL/GIE.
21. `IRET`: require RET_CPL ≥ current CPL else #GP; then EIP←TRAP_EIP,
    CPL←RET_CPL, GIE←SAVED_GIE. It never restores/alters EFLAGS or rSP and
    never pops a stack; OS restores those and general registers. A false
    predicate suppresses return. IRET cannot raise privilege.
22. Single trap state set. Nested traps overwrite EIP/cause/RET_CPL/SAVED_GIE;
    handler must software-save before re-enabling GIE or using INT. No automatic
    nested save. `GIE` is cleared atomically on entry; old GIE is saved in
    SAVED_GIE and restored by IRET. No priority; hardware eligible pending
    sources choose lowest vector.
23. Hardware saves no GPR/EFLAGS/rSP. OS entry code must switch stack/save
    context in software before using stack; single-core scratch via kernel
    absolute memory assumed. Trap does not switch page-table root. Handler
    code/entry scratch/kernel stack must be mapped supervisor/exec under
    current root. SMP is not supported by these control registers.
24. Timer: `TIMER_COUNT` increments while ENABLE; compare match sets PENDING;
    one-shot clears ENABLE, periodic resets count. CR26 bits 0 ENABLE,1
    PERIODIC,2 IRQ_ENABLE,15:8 VECTOR (16–255 if IRQ enable),31 PENDING
    RO/W1C. STCR leaving IRQ_ENABLE=1 with VECTOR<16 -> #GP no change.
    Delivery clears pending. Interrupt priority absent; lowest vector wins.
25. MMU: `PT_BASE` bits31:12 root physical base, low12 reserved; `CMS.PE`
    paging enable. 10+10+12, 4KB and 4MB PS PDE. Entry bits V0,R1,W2,X3,U4,
    A5,D6,PS7(PDE only), software11:8, physical31:12 (large PDE 31:22, bits
    21:12 zero). Effective 4KB R/W/X/U = AND PDE/PTE; 4MB only PDE. CPL3
    requires U all levels; CPL0–2 ignore U. R/W/X independent. Hardware A/D.
    #PF uses vector3, TRAP_CAUSE bits, PF_ADDR. `TLBINV` opcode34 all, 35
    `va` imm32/reg32 only; K only. Any STCR to CMS or PT_BASE flushes all.
    No ASID. A/D page-walk updates can survive a later fault; they are
    metadata and excluded from data-memory rollback.
26. New opcodes extend base map: 30H LDCR, 31H STCR, 32H INT, 33H IRET,
    34H TLBINV, 35H TLBINV va. Families 47+5=52; schemas 48+6=54; defined
    bytes 00–35; reserved 36–EF (186); prefix F0–FF (16); total 256. New
    system instructions do not modify EFLAGS. Do not add other opcodes,
    control registers, vector priority, IPL, stack-pushed trap frames, or
    hardware SP/flags saving without explicit approval.

## Removed/excluded forms

27. No old two-op forms of converted families, no single-op unary forms, no
    RX/ModR/M/SIB/R3/direction bit/v0.2 opcode values.
28. Removed legacy families remain absent: CLC STC CMC CLD STD PUSHAD POPAD
    PUSHFD POPFD LEAVE CDQ RCL RCR LOOP LOOPE LOOPNE JECXZ XCHG CMOVcc Jcc
    SETcc MOVS STOS LODS SCAS CMPS; no repeat/string state; AF/DF gone.
29. Volume 2 excludes floating-point execution, SIMD, I/O-space, cache
    control, debug, virtualization, priority interrupt controller, ASID/PCID,
    SMP per-core bases, and OS policy. `#FP` is reserved only.

## Decision control

Ask before changing family counts, opcodes, EFLAGS layout/vector numbering,
operand tag/address rules, any CR index/bit, gate rules, trap state, GIE/
SAVED_GIE behavior, MMU formats, timer behavior, or reintroducing removed
features. Editorial fixes that do not change normative behavior may proceed;
record answers to real ambiguities before writing around them.

## Source of truth and synchronization

- Markdown is normative. For v0.4.0 three release PDFs are derived artifacts.
  After release, do not rebuild PDFs until an explicit next release request.
- Volume 1 sources are root docs 01–05d; Volume 2 is `docs/volume2/`;
  appendices are root `docs/appendix-a`..`appendix-e`.
- Instruction entries use `## MNEM — Name`, `Opcode | Instruction |
  Description`, then Operation, Description, Flags Affected, Exceptions,
  optional Notes. No RX/R3 tables. All system instruction entries use same
  format.
- Update every affected reference, appendix, example, README/CLAUDE statement
  together. Check links and stale numbers.
- No toolchain/intermediates in repo. `.gitignore` excludes development PDFs
  except the three v0.4.0 release PDFs explicitly unignored.

## Verification checklist

1. Volume 1: 47 base families, 48 base schemas 00–2F, flags mask1F bits0–4,
   vectors 0–4, no AF/DF, no old forms, links and tables valid.
2. Volume 2: CR map indices/access, LDCR/STCR tags, CMS bits, SAVED_GIE,
   gate attr, INT/IRET, hardware vector range, 16–255 timer, PTE/PDE rules,
   no priority/IPL, no stack-save claims.
3. Appendix: map 54 defined/186 reserved/16 prefix =256, new system schemas
   present, A–E updated, flags/exception examples use new layout/vectors.
4. PDFs: build three from frozen Markdown with separate covers/contents/page
   numbering using local untracked toolchain; inspect metadata, bookmarks,
   links, dense tables, and representative pages; names exactly as README.
5. Run Markdown checks (tables, fences, links/anchors, markers, English,
   trailing whitespace), `git diff --check`, and exact staged file review.
6. Keep v0.1.0/v0.2.0/v0.3.0 tags and history intact; commit v0.4.0, tag,
   fast-forward push main and tag.

## Git and remote

Use MSYS Git on this workstation if needed. Never force-push/rewrite history.
Stage intended files explicitly; include the three PDFs and removed old PDFs
as appropriate. Push ordinary fast-forward main plus the v0.4.0 tag.

## License

Documentation and release PDFs are CC-BY-SA-4.0; keep `LICENSE` unchanged.
Attribute NeoCISC32 Project/contributors, cite manual/revision, link the
license, indicate modifications; third-party background material is not
project content.

## Current publication

- Revision **0.4.0**, December 2026.
- Volume 1 finalized (47 families, 48 schemas at 00–2F, EFLAGS bits0–4 mask1F,
  vectors0–4 with #FP reserved).
- Volume 2 privileged programming adds five families/six schemas at 30–35:
  LDCR, STCR, INT, IRET, TLBINV/TLBINV va.
- Total 52 families, 54 schemas, 54 defined primary bytes 00–35, 186 reserved
  36–EF, 16 predicate bytes F0–FF.
- Three release PDFs listed above; no v0.2.0 PDF or other development PDF in
  current tree.
- Previous tags: v0.1.0, v0.2.0, v0.3.0.
