# Appendix D — Worked Encodings and Glossary {#appendix-d}

This appendix gives byte-level examples, semantic test vectors, and a
compact glossary for the current architecture. The examples are consequences
of the uniform operand tags and the source-first instruction forms.

## Predicate-prefix examples

A predicate prefix is the byte `F0H + cc` placed before the opcode. The
examples below use the new source-first syntax:

| Documentation syntax | Encoding | Meaning |
|:---|:---|:---|
| `PRED E JMP target` | `F4 15 ...` | Conditional branch; target is `REL32`, `imm32`, `reg32`, or `mem32` |
| `PRED E MOV r8,r9` | `F4 17 28 29` | If `ZF=1`, copy `r8` to `r9`; otherwise do nothing |
| `PRED NE MOV r8,r9` | `F5 17 28 29` | If `ZF=0`, copy `r8` to `r9` |
| `PRED L MOV 0,r9` | `FC 17 80 00 29` | If signed less, set `r9` to dword zero |
| `PRED NE JMP −5` | `F5 15 C1 FB FF FF FF` | Jump five bytes before the end of this seven-byte instruction |

The conditional-boolean sequence is:

```text
MOV 0,r9             ; source imm8 0, destination r9
PRED E MOV 1,r9      ; if the comparison was equal, replace r9 by 1
```

The first instruction has encoding `17 80 00 29`; the second is
`F4 17 80 01 29`. The first `MOV` does not modify EFLAGS, so the prefix on
the second instruction still tests the original comparison. The old
destination-first `SETcc` sequence is not present; this source-first form is
the replacement.

## Worked encodings

Spaces separate bytes and are explanatory. Unless stated, no predicate
prefix is present. The tag values are from
[Operand Tags](03-instruction-encoding.md#operand-tags).

| Assembly syntax | Encoding | Length | Derivation |
|:---|:---|:---:|:---|
| `ADD r10,r8,r5` | `01 2A 28 25` | 4 | `01`; `2A`=`reg32 r10`, `28`=`reg32 r8`, `25`=`reg32 r5` |
| `ADD r10,imm8 7,r12` | `01 2A 80 07 2C` | 5 | `80` is `imm8`; data `07` is sign-extended to dword; `2C`=`reg32 r12` |
| `ADD r10,imm32 12345678H,r12` | `01 2A A0 78 56 34 12 2C` | 8 | `A0` is `imm32`, followed by little-endian data |
| `ADD [r8+r9*4+10H],r10,r12` | `01 60 25 E4 10 2A 2C` | 7 | `60`=`mem32`; descriptor word `E425H`; bytes `25 E4`; then `disp8 10H`, source `r10`, destination `r12` |
| `ADD [r8],[r9],r10` | `01 60 00 84 60 80 84 2A` | 8 | Two `mem32` sources with base-only descriptors `8400H` and `8480H`; register destination `r10` |
| `ADD [r8+10H],r9,[r8+10H]` | `01 60 01 84 10 29 60 01 84 10` | 10 | Explicit in-place memory form; two `mem32` slots, same address |
| `CMPXCHG r13,r12,[r10+8]` | `0D 2D 2C 60 01 85 08` | 7 | Opcode `0D`; expected `r13`; new value `r12`; `mem32` destination with descriptor `8501H` and `disp8 08H` |
| `CMPXCHG r13,[r8],[r10+8]` | `0D 2D 60 00 84 60 01 85 08` | 9 | Two memory slots: new-source `mem32` and destination `mem32` |
| `SHL r10,r9L,r12` | `29 2A 09 2C` | 4 | `09` is `reg8 r9L` as a control count; `2A` and `2C` are dword value/destination |
| `MOV r31,[r8+r9*8+12345678H]` | `17 3F 60 26 F4 78 56 34 12` | 9 | Store `r31` to the memory address; descriptor `F426H`; `disp32` little-endian |
| `MOV [r8+r9*8+12345678H],r31` | `17 60 26 F4 78 56 34 12 3F` | 9 | Memory source, register destination |
| `MOV EFLAGS,r8` | `17 C0 28` | 3 | Source `EFLAGS`; destination `r8` |
| `MOV r8,EFLAGS` | `17 28 C0` | 3 | Source `r8`; destination `EFLAGS` |
| `BSWAP r17,r18` | `05 31 32` | 3 | Non-destructive unary form; source `r17`, destination `r18` |
| `CLF 1` | `0B 80 01` | 3 | `imm8` mask `01H`, sign-extended to dword |
| `STF r10` | `2B 2A` | 2 | Dword mask `r10` |
| `JMP −5` | `15 C1 FB FF FF FF` | 6 | `C1`=`REL32`; displacement `FFFFFFFBH` |
| `JMP imm32 12345678H` | `15 A0 78 56 34 12` | 6 | Absolute target immediate; not a relative branch |
| `PRED NE JMP −5` | `F5 15 C1 FB FF FF FF` | 7 | `F5` prefix plus the complete relative jump |
| `CALL r10` | `0A 2A` | 2 | Indirect dword register target |
| `PUSH r8` | `21 28` | 2 | Implicit `r2` stack write |
| `PUSH imm8 FFH` | `21 80 FF` | 3 | Sign-extended to `FFFFFFFFH` before pushing |
| `RET` | `23` | 1 | No operand |
| `RET imm32 16` | `2F A0 10 00 00 00` | 6 | Separate `RET imm32` schema |
| `MUL r8,r9,r10` | `1A 28 29 2A` | 4 | Dword-only three-operand multiply |
| `IMUL r8,imm8 FFH,r9` | `11 28 80 FF 29` | 5 | `imm8 FFH` is sign-extended to dword `FFFFFFFFH` |

The address descriptor word for `[r8+r9*4+10H]` is `E425H`: `Bpresent=1`,
`Ipresent=1`, scale 4, base `r8`, index `r9`, `dispMode=01`. The dword
destination of `CMPXCHG` in `CMPXCHG r13,r12,[r10+8]` is memory, so that
operation is always a locked naturally aligned operation.

Byte examples: `ADD r10L,r11L,r12L` is `01 0A 0B 0C`. A byte data operand on a
dword-only schema is invalid: for example `MUL r8L,r9L,r10L` would have
opcode `1A` with byte tags `08 09 0A`, so it raises `#UD`. `JMP r8L` has
the undefined byte target and raises `#UD`; use `JMP r10` (`15 2A`) for a
register target. Three memory operands are invalid regardless of their
widths; for example `ADD [r8],[r9],[r10]` has three `mem32` slots and raises
`#UD` before executing.

## System-instruction examples

The Volume 2 system instructions use the same operand tags:

| Assembly syntax | Encoding | Length | Meaning |
|:---|:---|:---:|:---|
| `LDCR 20H,r5` | `30 A0 20 00 00 00 25` | 7 | Read CMS into `r5`; requires CPL 0 |
| `STCR r6,21H` | `31 26 A0 21 00 00 00` | 7 | Write `r6` to `TRAP_EIP`; requires CPL 0 |
| `INT 80H` | `32 80 80` | 3 | Software vector `80H`; gate checks apply |
| `IRET` | `33` | 1 | Restore EIP/CPL/GIE; no stack pop |
| `TLBINV` | `34` | 1 | Invalidate all TLB entries; requires CPL 0 |
| `TLBINV r10` | `35 2A` | 2 | Invalidate translations covering the VA in `r10` |
| `TLBINV imm32 12345000H` | `35 A0 00 50 34 12` | 6 | Invalidate entries covering that VA |

The control-register index and `STCR` source in these examples are `imm32`
or `reg32` only; `LDCR` destination is `reg32` only. `LDCR`/`STCR` do not
change EFLAGS. `IRET` does not push or pop a stack frame.

### EIP-relative and debug examples

| Assembly syntax | Encoding | Length | Meaning |
|:---|:---|:---:|:---|
| `MOV r31,[EIP+12345678H]` | `17 3F 60 03 00 78 56 34 12` | 9 | Store `r31` to memory at `EIP_next+12345678H`; descriptor `0003H` |
| `MOV [EIP+12345678H],r31` | `17 60 03 00 78 56 34 12 3F` | 9 | Load `r31` from memory at `EIP_next+12345678H` |
| `LEA [EIP+r10*4+10H],r5` | `16 C2 2B 60 10 00 00 00 25` | 9 | EA is `EIP_next + r10*4 + 10H`; no data access |
| `BP` | `E0` | 1 | Short software trap to vector 5 |
| `LDCR 28H,r5` | `30 A0 28 00 00 00 25` | 7 | Read `DBG_CTRL` into `r5` at any CPL |
| `STCR r6,28H` | `31 26 A0 28 00 00 00` | 7 | Write `r6` to `DBG_CTRL` at any CPL |
| `LDCR 38H,r3` | `30 A0 38 00 00 00 23` | 7 | Read the read-only `DBG_STATUS` |

For those `MOV` examples, `EIP_next` is the address after the complete
nine-byte instruction; the first form is a store and the second is a load.
The `LEA` descriptor is `602BH` (bytes `2B 60`):
`dispMode=11`, `Ipresent=1`, scale 4, index `r10`, and base field zero.
An unassigned or illegal control-register index, or a write to `DBG_STATUS`,
follows the `LDCR`/`STCR` exception rules in Volume 2.

## Semantic test vectors

Flags not named are unchanged; the listed results are the ones the
instruction defines. `PF` is the even-parity value of the low result byte.
The tests use explicit non-destructive forms unless the same register is
repeated as source and destination.

| Initial state and instruction | Architectural result |
|:---|:---|
| `r0 = 7FFFFFFFH`; `ADD r0,1,r0` | `r0 = 80000000H`; `CF=0`, `OF=1`, `ZF=0`, `SF=1`, `PF=1` |
| `r0L = 81H`; `ROL r0L,8,r0L` | `r0L = 81H`; `CF=1`; `OF=0`; `PF`, `ZF`, and `SF` unchanged |
| `r0L = 80H`; `SAR r0L,9,r0L` | `r0L = FFH`; `CF=1`, `OF=0`, `SF=1`, `ZF=0`, `PF=1` |
| `r0 = FFFFFFFFH`, `r1 = 2`; `MUL r0,r1,r0` | `r0 = FFFFFFFEH`; `CF=1`, `OF=1`, `SF=1`, `ZF=0`, `PF=0` |
| `r0 = FFFFFFFFH`, `r1 = 2`; `IMUL r0,r1,r0` | `r0 = FFFFFFFEH`; `CF=0`, `OF=0`; other status flags from `FFFFFFFEH` |
| `r0 = 7`, `r1 = 3`; `DIV r0,r1,r10` | `r10 = 2`; `CF=PF=ZF=SF=OF=0` |
| `r0 = 7`, `r1 = 3`; `REM r0,r1,r10` | `r10 = 1`; `CF=PF=ZF=SF=OF=0` |
| `r0 = 80000000H`, `r1 = FFFFFFFFH`; `IDIV r0,r1,r10` | `#DE`; `r0`, `r1`, `r10`, and flags unchanged |
| `r0 = 80000000H`, `r1 = FFFFFFFFH`; `IREM r0,r1,r10` | `r10 = 0`; `CF=PF=ZF=SF=OF=0` |
| `r8 = 5`, `r9 = 9`, `[r10] = 5`; `CMPXCHG r8,r9,[r10]` | `[r10] = 9`; `r8` unchanged; `ZF=1` and flags from `5 − 5` |
| `r8 = 4`, `r9 = 9`, `[r10] = 5`; `CMPXCHG r8,r9,[r10]` | `[r10] = 5`; `r8 = 5`; `ZF=0`, `CF=1`, `SF=1`, `PF=1`, `OF=0` |
| `EFLAGS = 0`; `STF 13H`; `CLF 1`; `RVF 2` | After the three instructions `EFLAGS = 00000010H` |
| `r2 = 1000H`, `[1000H] = 2000H`; `POP r2` | final `r2 = 2000H` |
| `r2 = 1000H`; `PUSH r2` | final `r2 = 0FFCH`; dword at `[0FFCH]` is `1000H` |
| `r17 = 11223344H`; `BSWAP r17,r17` | `r17 = 44332211H`; flags unchanged |
| `r10 = 0`; `ADD [r8+10H],r9,[r8+10H]` where `[r8+10H]=5`, `r9=3` | memory becomes `8`; flags from the ordinary 32-bit addition; the instruction is not atomic |

For the `STF`/`CLF`/`RVF` sequence: `STF 13H` sets `CF` (bit 0), `PF` (bit
1), and `OF` (bit 4); `CLF 1` clears `CF`; `RVF 2` toggles `PF`, leaving
only `OF` set in bit 4. Only bits selected by `mask AND 0000001FH`
participate. In the final multi-memory
test, the two memory operand slots point to the same address; another
execution context may interleave between the first source read and the final
destination write. The instruction is not a locked read-modify-write.

The `MUL` vector sets `CF` and `OF` because the full unsigned double-width
product of `FFFFFFFFH` and `2` has a nonzero high dword. The `IMUL` vector
has the same low result but signed `−1 × 2 = −2` fits in a signed dword, so
its overflow flags are zero.

## Glossary

**Address descriptor.** The two-byte little-endian field following a
`mem8`, `mem32`, or `EA` tag. It carries independent base/index presence
bits, scale, five-bit base and index codes, and displacement mode.
`dispMode=11` selects the implicit EIP-relative `disp32` form.

**Architectural state.** The registers, flags, memory-visible state, and
privilege state whose values software can observe or depend on.

**`cc`.** The four-bit condition-code selector used in a predicate prefix
and in the documentation notation `PRED cc instruction`.

**Control register (`CR`).** One of the implicit 32-bit system registers
selected by a 32-bit index through `LDCR` or `STCR`. The assigned registers
are defined in Volume 2.

**`CMS`.** Current Machine Status control register `20H`; it holds `CPL`,
`RET_CPL`, `GIE`, `PE`, and `SAVED_GIE`.

**Dword.** A 32-bit data value, four bytes in memory.

**`#DB`.** The debug exception at vector 5. It is produced by CPL 3
single-step/hardware-breakpoint events when `CMS.DBG_EN=1`, or by the
software traps `BP` and `INT 5`.

**`BP`.** The one-byte `E0H` breakpoint instruction, equivalent to `INT 5`
under gate rules. It is not disabled by `CMS.DBG_EN`.

**`DBG_CTRL`.** Debug control register `28H`: bit 0 `STEP`, bits 15:11
read enables, bits 10:6 write enables, bits 5:1 execute enables. User R/W.

**`DBG_STATUS`.** Read-only debug status register `38H`, recording the
single-step/breakpoint causes of the most recent `#DB`.

**`DBG_EN`.** CMS bit 11, Kernel-only master enable for CPL 3 single-step
and hardware breakpoints. It does not disable `BP`/`INT 5` and does not
clear user-written debug registers.

**Debug breakpoint.** A CPL 3 event matched by an enabled `DBG_ADDRn` read,
write, or execute comparison. The addresses are virtual addresses.

**Effective address (`EA`).** The 32-bit virtual address computed from an
address descriptor before page translation. The special `EA` operand used by
`LEA` computes an address without accessing memory.

**Fault.** A synchronous exception reported with EIP identifying the faulting
instruction or instruction fetch. Its architectural effects are described in
[Appendix C](appendix-c-exception-model.md#appendix-c).

**`EFLAGS`.** The independent 32-bit flags register defined in
[Flags register](02-programming-model.md#flags-register). It is not part of
`r0`–`r31` and is a special operand when named by `MOV`.

**`EIP`.** The implicit 32-bit instruction pointer; it has no general
register code.

**Gate.** The pair `INT_HANDLER(v)` / `INT_ATTR(v)` in the control-register
file that defines the handler, enable state, DPL, and target CPL for vector
`v`.

**Little-endian.** Byte order in which the least significant byte of a
multi-byte field or memory value is at the lowest address.

**Memory operand slot.** One explicit `mem8` or `mem32` operand. An
instruction may have at most two slots. A repeated address counts as two
slots, and ordinary multi-slot instructions are not atomic.

**Predicate prefix.** The optional byte `1111cccc`, which conditions the
following instruction on one of sixteen conditions. At most one is allowed.

**`SAVED_GIE`.** The CMS bit holding the GIE value saved on trap entry and
restored by `IRET`.

**Single-step.** A CPL 3 debug event after a successfully completed
instruction when `DBG_CTRL.STEP=1` and `CMS.DBG_EN=1`. Entry to `#DB` does
not clear `STEP`.

**Reserved.** Not available for use by software in this revision. A reserved
instruction encoding raises `#UD`; a reserved `EFLAGS` bit reads zero and is
ignored on write.

**Short immediate.** An `imm8` source that denotes a dword by sign extension
when used by a dword scalar operation. It is not a byte-width operation;
`imm8` is an actual eight-bit value in byte operations and for `MOVSX`/
`MOVZX` sources.

**Source-first.** The operand order used by this revision: sources precede
the destination (`src1,src2,dst`; `MOV src,dst`). The destination is never an
immediate.

**Tag.** The self-describing operand byte with three bits of kind and five
bits of register code or selector. All explicit operands use a tag; there are
no RX, ModR/M, SIB, or R3 fields.

**TLB.** Translation lookaside buffer; cached paging translations must be
invalidated with `TLBINV` or a paging control-register write when changed.

**Trap.** Entry into a handler for a synchronous exception, software `INT`,
or hardware interrupt. Hardware saves only `TRAP_EIP`, `RET_CPL`, and old
`GIE` (`SAVED_GIE`), records cause/error, and does not write a stack frame.

**Vector.** The eight-bit number 0–255 selecting a gate. Synchronous
exceptions use 0–6 (`#VC`=6); hardware interrupt sources use 16–255; software
`INT` may use any vector with an eligible gate except vector 6, which raises
`#GP`.

## Conformance surface

An implementation of the current architecture conforms to this volume only if
it:

1. implements every defined opcode schema in the primary map, including
   `BP`, every condition code in the predicate prefix, and every defined
   operand tag and address descriptor;
2. supports all 32 general registers and their low-byte aliases in every
   live register-selector position, and all 32 as both base and index;
3. implements EIP-relative `dispMode=11` with optional index and `disp32`,
   while retaining absolute `dispMode=10` `disp32` addressing;
4. implements the source-first non-destructive three-operand forms of the 23
   converted families while rejecting their old two-operand forms and the old
   one-operand unary forms;
5. produces the defined flag and arithmetic result for every instruction,
   including zero-count, large-count, zero-source, sign-extension, wrap, and
   aliasing cases;
6. allows at most two explicit memory operand slots, defines the permitted
   two-memory operations, and rejects a third slot with `#UD`;
7. raises `#UD`, `#DE`, `#GP`, `#PF`, `#DB`, and the hardware-only `#VC`
   with the precision and priority of [Appendix C](appendix-c-exception-model.md#appendix-c);
8. provides locked naturally aligned memory `CMPXCHG` and the sequentially
   consistent memory model of Appendix C;
9. exposes no string, repeat, segment, real-mode, virtual-8086, decimal,
   floating-point, coprocessor, or 16-bit operand state through base
   instructions;
10. when the privileged programming interface is claimed, also conforms to
    all requirements of Volume 2: CMS bit behavior, Kernel-only system
    control registers, gate and `INT`/`IRET` checks, two-level paging and TLB
    rules, and the core timer;
11. when debug support is claimed, conforms to the CPL 3-only debug rules,
    `CMS.DBG_EN` gating, debug register/status behavior, `DBG_STATUS`
    causes, the `#DB`/`BP` vector-5 rules, and the single-step/breakpoint
    event priority of Volume 2;
12. when the SIMD extension is claimed, conforms to Volume 3: all 32
    512-bit vector registers, the four 64-bit masks, `VFP_CSR`, the 59
    vector VOPs, 64-byte-aligned page-contained vector memory, integer
    division `#DE`, IEEE floating-point flags without traps, and the
    `CMS.SIMD_EN`/`#VC` lazy-save behavior.

Cycle timing and internal structures are outside this conformance surface.
