# Appendix D — Worked Encodings and Glossary {#appendix-d}

This appendix gives byte-level examples, semantic test vectors, and a
compact glossary. The examples are normative consequences of the encoding
rules and instruction entries. They are not an assembler grammar.

## Predicate-prefix examples

A predicate prefix is the byte `F0H + cc`. The following sequences show how
a condition changes an instruction without a condition-suffixed opcode:

| Assembly-level notation | Encoding | Meaning |
|:---|:---|:---|
| `PRED E MOV r5, r31` | `F4 43 0C EF` | Execute the move only when `ZF = 1` |
| `PRED NE JMP −5` | `F5 90 FB FF FF FF` | If `ZF = 0`, jump to the address five bytes before the end of this six-byte instruction |
| `PRED L MOV r9, 0` | `FC 45 04 C1 00 00 00 00` | If signed less (`SF ≠ OF`), set `r9 = 0`; otherwise do not access or write the destination |
| `PRED E JMP target` | `F4 90 rel32` | Conditional branch; the prefix is included in the length used for the target |

A conditional boolean result:

```text
MOV r9, 0
PRED E MOV r9, 1
```

The first `MOV` does not modify EFLAGS, so the prefix on the second still
tests the original comparison. The first instruction has encoding
`45 04 C1 00 00 00 00`; the second is `F4 45 04 C1 01 00 00 00`.

## Worked encodings

`BYTE PTR` and `DWORD PTR` are assembly size qualifiers used only when the
mnemonic and the other operands do not already make the width clear. They
are not encoded as separate bits. Hexadecimal bytes are in memory order;
the spaces are explanatory.

| Assembly syntax | Encoding | Derivation |
|:---|:---|:---|
| `MOV r10, r8` | `43 44 D0` | `43`; RX `44` gives `R=1`, `B=1`; ModR/M `D0` has `mod=11`, destination `r10`, source `r8` |
| `ADD r12L, BYTE PTR [r8+r9*4+10H]` | `02 54 64 88 10` | `02`; RX `54` has `R=1`, `X=1`, `B=1`; ModR/M `64` has `mod=01`, register `r12L`, SIB; SIB `88` selects scale 4, index `r9`, base `r8`; disp8 `10H` |
| `MOV DWORD PTR [r8+r9*8+12345678H], r31` | `41 D4 BC C8 78 56 34 12` | `41`; RX `D4`; ModR/M `BC` has `mod=10`, `reg=r31`, SIB; SIB `C8` selects scale 8, index `r9`, base `r8`; then little-endian `disp32` |
| `CMPXCHG DWORD PTR [r10+8], r13, r12` | `4A 44 0D 62 08` | `4A`; RX `44`; R3 `0D` names `rExpected=r13`; ModR/M `62` names `rNew=r12` and `[r10+disp8]`; `disp8=08H` |
| `SHL r10, r9L` | `65 44 CA` | `65` is the dword register-count form; RX `44`; ModR/M `CA` has `reg=r9` as count and `r/m=r10` as destination |
| `MULH r12, r9` | `C4 44 E1` | `C4`; RX `44`; ModR/M `E1` has `mod=11`, `reg=r12`, `r/m=r9` |
| `DIV r8, r9` | `C6 44 C1` | `C6`; RX `44` has `R=1`, `B=1`; ModR/M `C1` selects `reg=r8` (dividend/quotient), `r/m=r9` (divisor) |
| `CLF 1` | `6A 01 00 00 00` | `6A` with a 32-bit mask immediate; clears only `CF` |
| `STF r10` | `6E 04 C2` | `6E` is `STF r32`; RX `04` extends `r/m`; ModR/M `C2` selects `r10` as mask |
| `MOV r8, EFLAGS` | `70 04 C0` | `70` is `MOV r32,EFLAGS`; RX `04`; ModR/M `C0` selects `r8` |
| `BSWAP r17` | `CA 08 C1` | `CA /0`; RX `08` gives `B=2`; ModR/M `C1` has a register-direct `r/m` of `r17` |

For `ADD r12L, ...`, the byte destination is the low byte of `r12`; the
upper 24 bits of `r12` stay unchanged. For `MOV DWORD PTR ...`, the
destinations and base/index registers use all three RX extension fields.
For `CMPXCHG`, memory is always locked; it is listed without a data prefix
here, and `04` in RX is the R/B extension byte, not a prefix.

## Semantic test vectors

The following vectors are useful when checking an independent model. Flags
not named are unchanged; the listed results are the ones the instruction
defines. `PF` is the even-parity value of the low result byte.

| Initial state and instruction | Architectural result |
|:---|:---|
| `r0 = 7FFFFFFFH`; `ADD r0, 1` | `r0 = 80000000H`; `CF=0`, `OF=1`, `ZF=0`, `SF=1`, `PF=1` |
| `r0L = 81H`; `ROL r0L, 8` | `r0L = 81H`; `CF=1`; `OF=0`; `PF`, `ZF`, and `SF` unchanged |
| `r0L = 80H`; `SAR r0L, 9` | `r0L = FFH`; `CF=1`, `OF=0`, `SF=1`, `ZF=0`, `PF=1` |
| `r0 = FFFFFFFFH`, `r1 = 2`; `MUL r0, r1` | `r0 = FFFFFFFEH`; `CF=1`, `OF=1`, `SF=1`, `ZF=0`, `PF=0` |
| `r0 = FFFFFFFFH`, `r1 = 2`; `IMUL r0, r1` | `r0 = FFFFFFFEH`; `CF=0`, `OF=0`; other status flags from `FFFFFFFEH` |
| `r0 = 7`, `r1 = 3`; `DIV r0, r1` | `r0 = 2`; `CF=PF=ZF=SF=OF=0` |
| `r0 = 7`, `r1 = 3`; `REM r0, r1` | `r0 = 1`; `CF=PF=ZF=SF=OF=0` |
| `r0 = 80000000H`, `r1 = FFFFFFFFH`; `IDIV r0, r1` | `#DE`; `r0`, `r1`, and flags unchanged |
| `r0 = 80000000H`, `r1 = FFFFFFFFH`; `IREM r0, r1` | `r0 = 0`; `CF=PF=ZF=SF=OF=0` |
| `r8 = 5`, `r9 = 9`, `[r10] = 5`; `CMPXCHG [r10], r8, r9` | `[r10] = 9`; `r8` unchanged; `ZF=1` and flags from `5 − 5` |
| `r8 = 4`, `r9 = 9`, `[r10] = 5`; `CMPXCHG [r10], r8, r9` | `[r10] = 5`; `r8 = 5`; `ZF=0`, `CF=1`, `SF=1`, `OF=0` |
| `EFLAGS = 0`; `STF 805H`; `CLF 1`; `RVF 4` | after the three instructions `EFLAGS = 00000800H` |
| `r2 = 1000H`, `[1000H] = 2000H`; `POP r2` | final `r2 = 2000H` |
| `r2 = 1000H`; `PUSH r2` | final `r2 = 0FFCH`; dword at `[0FFCH]` is `1000H` |
| `r17 = 11223344H`; `BSWAP r17` | `r17 = 44332211H`; flags unchanged |

For `STF 805H`, `CLF 1`, and `RVF 4`: `STF 805H` sets `CF`, `PF`, and
`OF`; `CLF 1` clears `CF`; and `RVF 4` toggles `PF`, leaving only `OF`
set. Only bits selected by `mask AND 000008C5H` participate.

The `MUL` vector sets `CF` and `OF` because the full unsigned double-width
product of `FFFFFFFFH` and `2` has a nonzero high dword. The `IMUL` vector
has the same low result but signed `−1 × 2 = −2` fits in a signed dword,
so its overflow flags are zero.

## Glossary

**Architectural state.** The registers, flags, memory-visible state, and
privilege state whose values software can observe or depend on.

**`cc`.** The four-bit condition-code selector used in a predicate prefix
and in the documentation notation `PRED cc instruction`.

**Dword.** A 32-bit data value, four bytes in memory.

**Effective address (`EA`).** The 32-bit virtual address computed from a
ModR/M and optional SIB expression before page translation.

**Fault.** A synchronous exception reported with `EIP` identifying the
faulting instruction or instruction fetch. Its architectural effects are
described in [Appendix C](appendix-c-exception-model.md#appendix-c).

**`EFLAGS`.** The independent 32-bit flags register defined in
[Flags register](02-programming-model.md#flags-register). It is not part
of `r0`–`r31`.

**`EIP`.** The implicit 32-bit instruction pointer; it has no general
register code.

**Little-endian.** Byte order in which the least significant byte of a
multi-byte field or memory value is at the lowest address.

**ModR/M.** The byte selecting a register-direct operand or a memory
addressing form and supplying the low three bits of the `reg` field.

**Predicate prefix.** The optional byte `1111cccc`, which conditions the
following instruction on one of sixteen conditions. At most one is allowed.

**Reserved.** Not available for use by software in this revision. A
reserved instruction encoding raises `#UD`; a reserved `EFLAGS` bit reads
zero and is ignored on write.

**R3.** The third-register byte following RX for `CMPXCHG`; it carries the
five-bit expected-register code.

**RX.** The mandatory register-extension byte after an opcode that uses
ModR/M. It supplies the high two bits of `reg`, `index`, and `base` or
`r/m`.

**`rSP`.** The alternate name for register `r2`, used as the stack pointer
by `PUSH`, `POP`, `CALL`, and `RET`.

**SIB.** The Scale-Index-Base byte that completes a memory operand selected
by ModR/M.

**Vector.** The numeric identifier of an exception in the base exception
table. The delivery layout is reserved for the system volume.

## Conformance surface

An implementation of revision 0.2.0 conforms to this volume only if it:

1. implements every defined form in the primary map, every condition code
   in the predicate prefix, and every defined RX/R3 extension;
2. supports all 32 general registers and their low-byte aliases in every
   live register-selector position;
3. produces the defined flag result for every instruction, including the
   zero-count, large-count, zero-source, sign-extension, wrap, and aliasing
   cases in the entries;
4. raises `#UD`, `#DE`, `#GP`, and `#PF` with the precision and priority in
   [Appendix C](appendix-c-exception-model.md#appendix-c);
5. provides the locked, naturally aligned memory `CMPXCHG` and the
   sequentially consistent memory model in Appendix C; and
6. exposes no string, repeat, segment, real-mode, virtual-8086, decimal,
   floating-point, coprocessor, or 16-bit operand state through the base
   instructions.

Cycle timing and internal structures are outside this conformance surface.
