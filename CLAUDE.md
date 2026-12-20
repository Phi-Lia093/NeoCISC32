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
- The **current release** is v1.0.0. It publishes four PDFs:
  `NeoCISC32-v1.0.0-Volume1-Basic-Integer-Instructions.pdf`,
  `NeoCISC32-v1.0.0-Volume2-Privileged-Programming.pdf`,
  `NeoCISC32-v1.0.0-Volume3-Vector-Extension.pdf`, and
  `NeoCISC32-v1.0.0-Appendix.pdf`. Volume 2 now includes the SIMD control,
  `#VC`, and TLB rules integrated with Volume 3. The old v0.5.0 PDFs were
  removed.
- The **Appendix is published as part of v1.0.0** at
  `NeoCISC32-v1.0.0-Appendix.pdf`. After this release, development is
  **Markdown-only** until the maintainer explicitly requests the next release
  PDF build. Do not rebuild PDFs during ordinary development. At a requested
  release, rebuild only the volumes the maintainer requests and validate them.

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
  links from Volume 2 use paths relative to `docs/volume2/`; from Volume 3 use
  paths relative to `docs/volume3/`; from Volume 1 or appendices use paths
  relative to `docs/`.

## Final-volume editorial and cover rules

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

- **Revision string:** all four collections — Volume 1, Volume 2, Volume 3,
  and the Appendix — are revision `1.0.0`. Use that revision on covers,
  running headers, contents pages, and PDF metadata.
- **Minimal cover:** the first page contains only the dark title header
  (`ARCHITECTURE SPECIFICATION · VOLUME N`, `NeoCISC32`, `INSTRUCTION SET
  ARCHITECTURE MANUAL`, the volume subtitle, and `Volume N · Revision 1.0.0 ·
  December 2026` with the revision assigned to that volume) and the bottom
  copyright footer. Do not include a lede
  sentence, descriptive feature/tagline line, or a
  `REVISION / STATUS / LICENSE` grid.
- **Attribution:** the cover copyright reads `© 2026 PhiLia093`; PDF metadata
  author is `PhiLia093`. Keep the CC BY-SA 4.0 licence notice and `LICENSE`
  itself intact unless explicitly instructed otherwise.
- **Published PDF names:**
  `NeoCISC32-v1.0.0-Volume1-Basic-Integer-Instructions.pdf`,
  `NeoCISC32-v1.0.0-Volume2-Privileged-Programming.pdf`,
  `NeoCISC32-v1.0.0-Volume3-Vector-Extension.pdf`, and
  `NeoCISC32-v1.0.0-Appendix.pdf`.
- Apply the same minimal-cover style if another volume is later finalized.
- After the v1.0.0 release, do not commit or push PDF rebuilds or documentation
  changes unless the maintainer explicitly requests a new release or edit.

## The four source collections

- **Volume 1: Basic Integer Instructions — revision 1.0.0.** Source:
  `docs/01-introduction.md`, `02-programming-model.md`,
  `03-instruction-encoding.md`, `04-instruction-set-overview.md`,
  `05-instruction-reference.md`, and `05a`–`05d` reference files.
  It has the 47 base families, 48 base schemas, final EFLAGS layout, EIP-relative
  addressing, and exception vectors 0–5.
- **Volume 2: Privileged Programming — revision 1.0.0.**
  Source:
  `docs/volume2/01`–`07`:
  privileged programming model, traps/interrupts, MMU, core timer, debug
  support, system instruction reference, and OS initialization/flows. It
  integrates the shared Volume 3 control-register, `SIMD_EN`, `#VC`, and TLB
  rule.
- **Volume 3: Vector Extension — revision 1.0.0.** Source:
  `docs/volume3/01`–`07`: vector programming model, vector encoding and
  control state, vector memory/data movement, integer operations, floating
  point operations, SIMD privilege/lazy save, and the vector instruction
  reference.
- **Appendix — Reference Tables and Examples, revision 1.0.0.** Source:
  `docs/appendix-a` through `appendix-e`. A–D are shared
  flag/opcode/exception/example references; E is the compact
  system-programming reference table. The v1.0.0 Appendix PDF includes the
  SIMD extension tables.
- PDF generation is local tooling only (not tracked). Historical release
  artifacts live in their tags: v0.1.0 and v0.2.0 contain their own PDFs,
  v0.3.0 is Markdown-only, v0.4.0 carried three PDFs (Volume 1, Volume 2,
  Appendix), v0.5.0 carried Volume 1 and Volume 2 only, and v1.0.0 carried
  Volume 1 and Volume 2; v1.0.0 publishes all four collections including
  Volume 3 and the Appendix.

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
   in Volume 1 and 16–255 system use. Volume 3 assigns vector 6 to hardware
   `#VC`; 7–15 remain reserved. Base integer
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
    - `39H` VFP_CSR; `3AH`–`41H` VMASK0_LO–VMASK3_HI (four 64-bit masks).
    - `10000H+2v` handler; `10000H+2v+1` gate attr; `v=0..255`.
    - Other indices #UD. System 20–27/gates are K-only. Debug 28–37 are R/W
      at all CPL; DBG_STATUS is R at all CPL and write #GP. VFP_CSR and masks
      are R/W at all CPL only when SIMD_EN=1; an actual access while 0 raises
      #VC. Reserved fields read zero/write ignore unless stated.
15. `LDCR crIndex,dst`: crIndex imm32/reg32; **dst reg32 only**. `STCR src,crIndex`:
    src and crIndex imm32/reg32 only. No memory, imm8, reg8, or other tags;
    otherwise #UD. Not privileged opcodes; per-CR access checks. No EFLAGS
    change. Index snapshot before writing dst/CR. An unassigned imm32 index
    is a decode #UD even under a false predicate; an unassigned reg32 index
    is an execution-time #UD suppressed by a false predicate.
16. CMS bits: 1:0 CPL RO; 3:2 RET_CPL RW; 4 GIE; 5 PE (paging enable);
    10 SAVED_GIE; 11 DBG_EN; 12 SIMD_EN (K only, reset 0); others reserved.
    A CMS write invalidates all TLB only when the **value of PE changes**;
    any PT_BASE write invalidates all TLB. Writes leaving PE unchanged,
    including SIMD_EN/DBG_EN toggles, do not flush the TLB. RET_CPL and
    SAVED_GIE are hardware-written on trap; Kernel may read/write for contexts.
17. `TRAP_CAUSE` low8 vector, high24 error code. For #PF bits 8=P,9=W,10=U,
    11=X,12=RSVD. SIMD #DE high24 is `0x800000 | (lane<<2) | reason`, where
    bit23 is set, bits7:2 are the lowest failing lane, reason 0=zero divisor
    or 1=signed quotient overflow. Other scalar errors are zero. PF_ADDR is
    last #PF virtual address, only updated on #PF. TRAP_EIP depends on event.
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
    allowed when gate permits **except vector 6**: software `INT 6` always
    #GP and never #VC. Hardware interrupt sources (timer/external) still only
    16–255. #VC at vector 6 is hardware-only for SIMD_EN=0.
26. On any trap: TRAP_EIP←return EIP; CMS.RET_CPL←CPL; CMS.SAVED_GIE←GIE;
    CMS.CPL←gate.TARGET_CPL; CMS.GIE←0; TRAP_CAUSE←(err<<8)|v; on #PF
    PF_ADDR←faulting VA; then EIP←handler. It MUST NOT write a stack or alter
    rSP/EFLAGS/GPRs/PE/PT_BASE/debug registers, vector registers, masks,
    VFP_CSR, or SIMD_EN. Hardware saves only the minimal EIP/CPL/GIE state.
27. IRET: require RET_CPL≥current CPL else #GP; EIP←TRAP_EIP, CPL←RET_CPL,
    GIE←SAVED_GIE. Does not restore/alter EFLAGS or rSP and never pops stack;
    does not modify debug state or SIMD_EN. A false predicate suppresses
    return. No privilege raise.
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
    P=0,RSVD=1. TLBINV op34 all, 35 va imm32/reg32 K only; only a CMS write
    that changes PE or a PT_BASE write flushes all; no ASID. #PF vector3,
    TRAP_CAUSE bits, PF_ADDR.
32. Scalar opcodes: 30H LDCR,31H STCR,32H INT,33H IRET,34H TLBINV,35H TLBINV
    va,E0H BP. 47 base +5 system +1 debug = **53 scalar families**, 48+6+1 =
    **55 scalar schemas**; plus C0H vector escape. Defined primary-byte map:
    00H–35H, E0H, C0H escape. Reserved non-prefix primaries: **184**
    (`36H`–`BFH`, `C1H`–`DFH`, `E1H`–`EFH`); predicate prefixes F0–FF =16;
    total256. Volume 3 assigns **59 VOPs** under C0H. `SAL` alias SHL.
    System/debug and SIMD instructions do not modify EFLAGS.
33. Do not add unapproved opcodes, control registers, debug events, priority/IPL,
    trap-stack frames, hardware SP/flags save, or change debug event timing
    without explicit approval. The Volume 3 SIMD state, encodings, and
    float/int semantics require explicit approval to change.

## Volume 3 SIMD invariants (revision 1.0.0)

37. Vector register state is exactly 32 × 512-bit `v0`–`v31` and the four
    64-bit masks; every vector operation uses a complete 512-bit vector. There
    are no vector subregister aliases, vector-length controls, or partial-width
    SIMD modes.
38. Lane types are `int8`/`uint8`, `int16`/`uint16`, `int32`/`uint32`,
    `int64`/`uint64`, `fp32`, and `fp64`, codes `1`–`10`; raw `0` is the
    untyped 512-bit block type used by VLD/VST/VMOV. Codes `11`–`15` are
    reserved. Lane 0 is least significant and memory lane order is
    little-endian.
39. `v` data and GPR data do not move directly. GPRs may provide vector memory
    address components and the predicate may condition a complete vector
    instruction; GPRs cannot be vector data sources/destinations or shift
    counts. Scalar/vector data exchange is memory-only. Control-register
    access to `VFP_CSR`/`VMASK` is control-plane access, not vector data.
40. The vector domain begins with primary-byte escape `C0H`, then `VOP`,
    then `VEXT`. `VEXT[3:0]` is type, `VEXT[7:4]` must be zero. VOP `00H`–`68H`
    has **59 assigned operations** and all other VOPs are reserved `#UD`.
    Vector instructions are at most 12 bytes including an optional predicate.
    In this domain, existing `reg32`-shaped tags name `v0`–`v31`, `mem32`
    names a 64-byte vector block, and special tags `C3H`–`C6H` name
    `VMASK0`–`VMASK3`. `reg8`, `mem8`, other special tags, and unused
    `imm32` are invalid. Address descriptors still use GPR base/index fields.
41. `VMASK0`–`VMASK3` are four 64-bit logical masks at control-register
    pairs `3AH`–`41H` (low half then high half). Comparisons write a complete
    mask with bits above active lanes cleared; mask bit i corresponds to lane
    i. `VSEL`, `VMASKAND`, `VMASKOR`, `VMASKXOR`, and `VMASKNOT` are the
    defined mask consumers/producers. There is no separate vector mask file.
42. `VFP_CSR` at `39H`: bits1:0 RND; bit3 IE, bit4 ZE, bit5 OE, bit6 UE,
    bit7 PE; other bits reserved. Flags are sticky and software-visible;
    there are no trap-enable fields. `#FP` remains vector 4 reserved and no
    SIMD operation raises it. IEEE operations use RN/RZ/RP/RM, no FTZ/DAZ,
    canonical quiet NaN, and FMA with single rounding.
43. Vector memory operands must be 64-byte aligned and wholly within one page;
    otherwise `#GP` before paging. Vector memory accesses are non-atomic.
    Only `VLD`, `VST`, and `VLDBCST` access memory in this volume. There is no
    gather/scatter, masked vector load/store, or arithmetic memory destination.
    Arithmetic SIMD ops are register-only.
44. Integer arithmetic covers wrapping add/sub, signed/unsigned saturating
    add/sub, negate, signed abs, min/max, bitwise logic, shifts/rotates by
    vector or imm8 counts, signed/unsigned low/high multiply, and
    signed/unsigned quotient/remainder. Integer comparisons write masks, not
    EFLAGS. Vector integer division raises `#DE` when any lane divides by zero
    or signed quotient overflows; the complete destination is unchanged and
    the lowest failing lane/reason is encoded in `TRAP_CAUSE[31:8]`.
45. FP VOPs cover add, sub, mul, div, sqrt, min, max, abs, neg, copysign, and
    FMA. `VFCMP` is a quiet compare with predicate 0–7 (`EQ`, `NEU`, `LT`,
    `LE`, `GT`, `GE`, `UNORD`, `ORD`). `VCVT` has source type in VEXT and
    destination type + group in its imm8 control; source/destination lane
    count ratio selects one group of lanes, and unused destination lanes are
    zero. No scalar FPU exists.
46. Direct constant VOPs `60H`–`68H` are `VPI`, `VHALFPI`, `VQUARTERPI`,
    `V2PI`, `VLN2`, `VLOG2E`, `VLOG10E`, `VSQRT2`, `VE`, loading the exact
    corrected bits documented in Volume 3 for fp32/fp64. They do not access
    memory and do not set flags.
47. `CMS.SIMD_EN` is bit 12, K-only, reset 0. When 0, every actual SIMD state
    access, including reads, raises `#VC` at vector 6. This includes all
    vector operations, vector loads/stores, all mask operations, and
    `LDCR`/`STCR` access to `VFP_CSR`/`VMASK`. A false predicate is NOP and
    suppresses `#VC`; invalid encoding raises `#UD` first. `#VC` is
    hardware-only; software `INT 6` raises `#GP`. A #VC handler must set
    `SIMD_EN=1` before any SIMD/mask/VFP_CSR access. #VC saves no vector,
    mask, or FP control state and does not change `SIMD_EN`.
48. Lazy save is OS-managed; the processor has no vector dirty/owner state.
    The OS must save the previous owner's complete vector, mask, and VFP_CSR
    state before loading another task's state. `CMS` writes invalidate the
    entire TLB only when `PE` changes; any `PT_BASE` write invalidates it.
    No CMS write with unchanged PE, including `SIMD_EN` toggles, flushes it.
49. Reset: `SIMD_EN=0`, `v0`–`v31` zero, all masks zero, `VFP_CSR` RND=RN
    and flags zero. `SIMD_EN` is not automatically changed by trap or `IRET`.
    Kernel code is not exempt: a kernel SIMD access while disabled also
    raises `#VC`.
50. No PDF may be rebuilt after v1.0.0 without an explicit maintainer request.
    The four v1.0.0 PDFs are the current release artifacts.

## Removed/excluded forms

34. No old two-op forms of converted families, no old one-op unary forms, no
    RX/ModR/M/SIB/R3/direction bit/v0.2 opcode values.
35. Removed legacy families remain absent: CLC STC CMC CLD STD PUSHAD POPAD
    PUSHFD POPFD LEAVE CDQ RCL RCR LOOP LOOPE LOOPNE JECXZ XCHG CMOVcc Jcc
    SETcc MOVS STOS LODS SCAS CMPS; no repeat/string state; AF/DF gone.
36. Volume 2 defines the base privileged environment; Volume 3 separately
    defines SIMD and overrides the shared CMS, control-register, vector, and
    TLB rules as integrated there. I/O-space, cache control, debug beyond the
    defined CPL3 facilities, virtualization, a priority interrupt controller,
    ASID/PCID, SMP per-core bases, and OS policy remain outside. Scalar FPU
    operations are absent; SIMD FP is flags-only and `#FP` stays reserved.

## Decision control

Ask before changing family/VOP counts, opcodes, EFLAGS layout/vector
numbering, operand tag/address rules, EIP-relative rules, any CR index/bit,
SIMD_EN/#VC semantics, vector type/lane layout, vector memory alignment,
mask semantics, VFP_CSR behavior, debug event/step/breakpoint semantics, gate
rules, trap state, GIE/SAVED_GIE, MMU formats, timer behavior, or
reintroducing removed features. Editorial fixes that do not change normative
behavior may proceed; record answers to real ambiguities before writing
around them.

## Source of truth and synchronization

- Markdown is normative. The v1.0.0 PDFs for Volume 1, Volume 2, Volume 3,
  and the Appendix are final and must not be rebuilt until a new release is
  requested.
- Volume 1 sources are root docs `01`–`05d`; Volume 2 is `docs/volume2/`;
  Volume 3 is `docs/volume3/`; appendices are root `docs/appendix-a`..
  `appendix-e`.
- Instruction entries use `## MNEM — Name`, `Opcode | Instruction |
  Description`, then Operation, Description, Flags Affected, Exceptions,
  optional Notes. No RX/R3 tables. Volume 2 file order is:
  `01-privileged-programming-model.md`, `02-traps-and-interrupts.md`,
  `03-memory-management.md`, `04-core-timer.md`, `05-debug-support.md`,
  `06-system-instruction-reference.md`, `07-os-entry-and-initialization.md`.
- Volume 3 file order is a programming-model/encoding/memory/integer/FP/
  privilege/reference progression. Its instruction reference is a grouped
  VOP table, with complete type/operand/exception rules in the same volume;
  the Volume 1 internal entry template is not repeated for every vector VOP.
- Update every affected reference, appendix, example, README/CLAUDE statement
  together. Check links and stale versions/counts.
- No toolchain/intermediates in repo. `.gitignore` contains exceptions for
  the four v1.0.0 release PDF names.

## Verification checklist

1. Volume 1: 47 base families/48 base schemas 00–2F; EIP-relative
   `dispMode=11` optional index and absolute mode10 unchanged; base vectors
   0–5 with #DB; flags mask1F bits0–4; no AF/DF or old forms; links/anchors.
2. Volume 2: CR map incl debug 28–38 and vector 39–41; access classes; CMS
   bit11 DBG_EN and bit12 SIMD_EN; CPL3-only debug; gates/MMU/timer; TLB
   only on PE change/PT_BASE write; INT6 #GP; final-volume current-state text.
3. Volume 3: 32×512-bit v; full width only; types 1–10; C0/VOP/VEXT with 59
   VOPs; max12 bytes; vector tags/masks; 64B-aligned page-contained memory;
   integer div/#DE and FP flags/#FP reservation; all 9 constant bit patterns;
   SIMD_EN/#VC and lazy-save; links/anchors and tables.
4. Appendix PDF and Markdown: 55 scalar schemas + C0 vector escape + 59 VOPs;
   184 reserved primary bytes +16 prefixes =256; updated CR/CMS/vector/#VC/TLB
   tables; v1.0.0 final edition.
5. PDFs: all four v1.0.0 files exist, with minimal covers, correct
   author/copyright, revision 1.0.0, bookmarks, internal links, and font/layout
   checks. Do not rebuild until an explicit new release request.
6. Run Markdown checks (tables, fences, links/anchors, markers, English,
   trailing whitespace), `git diff --check`, exact file review. The maintainer
   authorized the v1.0.0 commit and push.

## Git and remote

Use MSYS Git on this workstation if needed. Never force-push/rewrite history.
The v1.0.0 release, including all four PDFs, is committed and pushed. Do not
rewrite history.

## License

Documentation and release PDFs are CC-BY-SA-4.0; keep `LICENSE` unchanged.
Attribute the copyright holder shown in the volume (currently `PhiLia093`),
cite manual/revision, link the license, indicate modifications; third-party
background material is not project content.

## Current publication

- **Current release:** v1.0.0, December 2026. It publishes four PDFs: Volume 1,
  Volume 2, Volume 3, and the Appendix, all revision 1.0.0.
- **Contents:** Volume 2 includes the SIMD control-register, `SIMD_EN`, `#VC`,
  TLB, and OS-flow integration. Volume 3 defines the complete SIMD extension.
  The Appendix includes the SIMD reference tables. README, CLAUDE, and all
  affected Markdown are synchronized.
- **State:** 32×512-bit vector registers; four 64-bit masks; VFP_CSR at 39H;
  SIMD_EN=CMS bit12; vectors 0–6 with #VC=6; 59 vector VOPs under C0H.
  Volume 1 remains 47 base families / 48 base schemas; Volume 2 contributes
  53 scalar families / 55 scalar schemas including BP.
- **Appendix:** revision 1.0.0, published as
  `NeoCISC32-v1.0.0-Appendix.pdf`.
- **Prior releases:** v0.1.0/v0.2.0 have their own PDFs, v0.3.0 is
  Markdown-only, v0.4.0 carried three PDFs, v0.5.0 carried Volume 1 and
  Volume 2 only.
