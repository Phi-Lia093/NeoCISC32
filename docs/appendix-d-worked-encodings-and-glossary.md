# Appendix D — Worked Encodings and Glossary {#appendix-d}

This appendix gives byte-level examples, semantic test vectors, and a
compact glossary for revision 0.3.0. The examples are consequences of the
uniform operand tags and the source-first instruction forms.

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
| `EFLAGS = 0`; `STF 805H`; `CLF 1`; `RVF 4` | After the three instructions `EFLAGS = 00000800H` |
| `r2 = 1000H`, `[1000H] = 2000H`; `POP r2` | final `r2 = 2000H` |
| `r2 = 1000H`; `PUSH r2` | final `r2 = 0FFCH`; dword at `[0FFCH]` is `1000H` |
| `r17 = 11223344H`; `BSWAP r17,r17` | `r17 = 44332211H`; flags unchanged |
| `r10 = 0`; `ADD [r8+10H],r9,[r8+10H]` where `[r8+10H]=5`, `r9=3` | memory becomes `8`; flags from the ordinary 32-bit addition; the instruction is not atomic |

For the `STF`/`CLF`/`RVF` sequence: `STF 805H` sets `CF`, `PF`, and `OF`;
`CLF 1` clears `CF`; `RVF 4` toggles `PF`, leaving only `OF` set. Only bits
selected by `mask AND 000008C5H` participate. In the final multi-memory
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

**Architectural state.** The registers, flags, memory-visible state, and
privilege state whose values software can observe or depend on.

**`cc`.** The four-bit condition-code selector used in a predicate prefix
and in the documentation notation `PRED cc instruction`.

**Dword.** A 32-bit data value, four bytes in memory.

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

**Little-endian.** Byte order in which the least significant byte of a
multi-byte field or memory value is at the lowest address.

**Memory operand slot.** One explicit `mem8` or `mem32` operand. An
instruction may have at most two slots. A repeated address counts as two
slots, and ordinary multi-slot instructions are not atomic.

**Predicate prefix.** The optional byte `1111cccc`, which conditions the
following instruction on one of sixteen conditions. At most one is allowed.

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

**Vector.** The numeric identifier of an exception in the base exception
table. The delivery layout is reserved for the system volume.

## Conformance surface

An implementation of revision 0.3.0 conforms to this volume only if it:

1. implements every defined opcode schema in the primary map, every
   condition code in the predicate prefix, and every defined operand tag and
   address descriptor;
2. supports all 32 general registers and their low-byte aliases in every
   live register-selector position, and all 32 as both base and index;
3. implements the source-first non-destructive three-operand forms of the 23
   converted families while rejecting their old two-operand forms and the old
   one-operand unary forms;
4. produces the defined flag and arithmetic result for every instruction,
   including zero-count, large-count, zero-source, sign-extension, wrap, and
   aliasing cases;
5. allows at most two explicit memory operand slots, defines the permitted
   two-memory operations, and rejects a third slot with `#UD`;
6. raises `#UD`, `#DE`, `#GP`, and `#PF` with the precision and priority of
   [Appendix C](appendix-c-exception-model.md#appendix-c);
7. provides locked naturally aligned memory `CMPXCHG` and the sequentially
   consistent memory model of Appendix C; and
8. exposes no string, repeat, segment, real-mode, virtual-8086, decimal,
   floating-point, coprocessor, or 16-bit operand state through base
   instructions.

Cycle timing and internal structures are outside this conformance surface.
