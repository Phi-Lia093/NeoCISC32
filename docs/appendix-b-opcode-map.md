# Appendix B — Opcode Map {#appendix-b}

Every instruction begins with an optional predicate prefix followed by one
primary opcode byte. `C0H` is the vector escape: it is followed by a VOP byte
and a VEXT byte as defined in Volume 3. This appendix gives the complete
256-byte allocation, the uniform operand tag layout, and the address
descriptor. An em dash (`—`) denotes a reserved primary opcode: using it as
an opcode raises `#UD`.

## Primary opcode map

The map is split into low-nibble columns `0`–`7` and `8`–`F`. The row label
is the high hexadecimal digit, so row `20`, column `2` is opcode `22H`.
`PRED` cells in row `F0` are predicate prefixes, not opcodes.

| High | `0` | `1` | `2` | `3` | `4` | `5` | `6` | `7` |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| `00` | ADC | ADD | AND | BSF | BSR | BSWAP | BT | BTC |
| `10` | IDIV | IMUL | IMULH | INC | IREM | JMP | LEA | MOV |
| `20` | POP | PUSH | REM | RET | ROL | ROR | RVF | SAR |
| `30` | LDCR | STCR | INT | IRET | TLBINV | TLBINV | — | — |
| `40` | — | — | — | — | — | — | — | — |
| `50` | — | — | — | — | — | — | — | — |
| `60` | — | — | — | — | — | — | — | — |
| `70` | — | — | — | — | — | — | — | — |
| `80` | — | — | — | — | — | — | — | — |
| `90` | — | — | — | — | — | — | — | — |
| `A0` | — | — | — | — | — | — | — | — |
| `B0` | — | — | — | — | — | — | — | — |
| `C0` | VEC | — | — | — | — | — | — | — |
| `D0` | — | — | — | — | — | — | — | — |
| `E0` | BP | — | — | — | — | — | — | — |
| `F0` | PRED | PRED | PRED | PRED | PRED | PRED | PRED | PRED |

| High | `8` | `9` | `A` | `B` | `C` | `D` | `E` | `F` |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| `00` | BTR | BTS | CALL | CLF | CMP | CMPXCHG | DEC | DIV |
| `10` | MOVSX | MOVZX | MUL | MULH | NEG | NOP | NOT | OR |
| `20` | SBB | SHL | SHR | STF | SUB | TEST | XOR | RET imm32 |
| `30` | — | — | — | — | — | — | — | — |
| `40` | — | — | — | — | — | — | — | — |
| `50` | — | — | — | — | — | — | — | — |
| `60` | — | — | — | — | — | — | — | — |
| `70` | — | — | — | — | — | — | — | — |
| `80` | — | — | — | — | — | — | — | — |
| `90` | — | — | — | — | — | — | — | — |
| `A0` | — | — | — | — | — | — | — | — |
| `B0` | — | — | — | — | — | — | — | — |
| `C0` | — | — | — | — | — | — | — | — |
| `D0` | — | — | — | — | — | — | — | — |
| `E0` | — | — | — | — | — | — | — | — |
| `F0` | PRED | PRED | PRED | PRED | PRED | PRED | PRED | PRED |

There are **55 defined scalar opcode schemas** over **53 families**: the 47 base
families plus the separate `RET imm32` schema give 48 schemas at `00H`–`2FH`.
Volume 2 adds five system families and six schemas at `30H`–`35H` (`LDCR`,
`STCR`, `INT`, `IRET`, `TLBINV` all, and `TLBINV va`) and the `BP` family at
`E0H`. `C0H` is the vector escape and introduces the 59 vector operations
defined in Volume 3. There are **184 reserved non-prefix primary opcodes**
(`36H`–`BFH`, `C1H`–`DFH`, and `E1H`–`EFH`) and **16 predicate-prefix
bytes** (`F0H`–`FFH`), accounting for all 256 byte values. `SAL` is an alias
for `SHL` and has no separate opcode.

The base map is alphabetical by family: `ADC` is `00H`, `ADD` is `01H`, and
so on; the last base family `XOR` is `2EH`. The system schemas occupy
`30H`–`35H`, `BP` is at `E0H`, and the vector escape is at `C0H`.

## Predicate prefixes

```text
bits 7..4 = 1111
bits 3..0 = cc (0–F)
byte      = F0H + cc
```

| `cc` | Suffix | Condition | `cc` | Suffix | Condition |
|:---:|:---:|:---|:---:|:---:|:---|
| 0 | `O` | `OF=1` | 8 | `S` | `SF=1` |
| 1 | `NO` | `OF=0` | 9 | `NS` | `SF=0` |
| 2 | `B` | `CF=1` | A | `P` | `PF=1` |
| 3 | `AE` | `CF=0` | B | `NP` | `PF=0` |
| 4 | `E` | `ZF=1` | C | `L` | `SF≠OF` |
| 5 | `NE` | `ZF=0` | D | `GE` | `SF=OF` |
| 6 | `BE` | `CF=1∨ZF=1` | E | `LE` | `ZF=1∨SF≠OF` |
| 7 | `A` | `CF=0∧ZF=0` | F | `G` | `ZF=0∧SF=OF` |

Aliases and the full condition table are in
[Condition Codes](03-instruction-encoding.md#condition-codes). At most one
prefix may precede an opcode. A prefix followed by another prefix byte
raises `#UD`.

## Operand tag summary

Every explicit operand begins with one tag byte. There are no RX, ModR/M,
SIB, R3, or direction fields.

| Kind | Bits 7:5 | Tag byte(s) | Payload / following bytes |
|:---:|:---:|:---:|:---|
| `reg8` | `000` | `00H`–`1FH` | Low five bits = GPR code `0`–`31`; selects `rXL` |
| `reg32` | `001` | `20H`–`3FH` | Low five bits = GPR code `0`–`31` |
| `mem8` | `010` | `40H` | Low five bits MUST be zero; address descriptor + displacement |
| `mem32` | `011` | `60H` | Low five bits MUST be zero; address descriptor + displacement |
| `imm8` | `100` | `80H` | Low five bits MUST be zero; one immediate byte follows |
| `imm32` | `101` | `A0H` | Low five bits MUST be zero; four immediate bytes follow |
| `special` | `110` | `C0`–`DF` | Scalar domain: low five bits `0=EFLAGS`, `1=REL32`, `2=EA`. Vector domain: `3=VMASK0`, `4=VMASK1`, `5=VMASK2`, `6=VMASK3`; others reserved |
| reserved | `111` | `E0`–`FF` | `#UD` |

`REL32` is followed by four signed displacement bytes. `EA` is followed by
a 16-bit address descriptor and optional displacement and computes an
effective address without accessing memory. `EFLAGS` has no payload. The
four `VMASK` special operands are mask-register selectors used only in the
vector instruction domain.

In a vector instruction, `reg32`-shaped tags name `v0`–`v31`, and the
`mem32` tag names a 64-byte vector memory block. Address descriptors still
use GPRs for base and index. `reg8` and `mem8` are invalid in vector
instructions. Volume 3 defines the vector tag interpretation and validation.

## Address descriptor summary

For `mem8`, `mem32`, and `EA`, the two bytes after the tag are a little-endian
16-bit descriptor:

| Bits | Field | Meaning |
|:---:|:---|:---|
| 15 | `Bpresent` | Base register present |
| 14 | `Ipresent` | Index register present |
| 13:12 | `scale` | `00` = 1, `01` = 2, `10` = 4, `11` = 8 |
| 11:7 | `base` | Five-bit GPR code when present; zero when absent |
| 6:2 | `index` | Five-bit GPR code when present; zero when absent |
| 1:0 | `dispMode` | `00` none, `01` disp8, `10` disp32, `11` EIP-relative disp32 |

```text
baseTerm = Bpresent ? baseRegister : (dispMode = 11 ? EIP_next : 0)
EA = baseTerm
   + (Ipresent ? indexRegister × scale : 0)
   + displacement
```

`EIP_next` is the address after the complete instruction, including any
predicate prefix and immediate bytes. Canonical rules: if `Bpresent=0`,
`base` MUST be zero; if `Ipresent=0`, `index` and `scale` MUST be zero; if
both are absent, `dispMode` MUST be `10` (absolute) or `11` (EIP-relative).
`dispMode=11` requires `Bpresent=0` and permits an optional index. A `disp8`
is sign-extended. There is no sentinel register code, so all 32 registers
may be a base and all 32 may be an index; EIP is an implicit base with no
five-bit register code.

## Operand roles and limits

| Form class | Instructions | Arity and width | Notes |
|:---|:---|:---|:---|
| Binary arithmetic/logic | `ADD`, `ADC`, `SUB`, `SBB`, `AND`, `OR`, `XOR` | Three; byte or dword | `src1,src2,dst`; `ADC`/`SBB` use `CF` implicitly |
| Multiply | `MUL`, `IMUL`, `MULH`, `IMULH` | Three; dword only | `src1,src2,dst` |
| Divide/remainder | `DIV`, `REM`, `IDIV`, `IREM` | Three; dword only | `dividend,divisor,dst` |
| Shifts/rotates | `SHL`/`SAL`, `SHR`, `SAR`, `ROL`, `ROR` | Three; byte or dword data | `value,count,dst`; count is control |
| Bit modify | `BTS`, `BTR`, `BTC` | Three; dword only | `bitBase,bitIndex,dst`; index is control |
| Bit test | `BT` | Two sources; dword only | No result destination |
| Bit scan | `BSF`, `BSR` | Two; dword only | `src,dst` |
| Move | `MOV` | Two; byte/dword or EFLAGS dword | `src,dst`; memory-to-memory allowed |
| Extension move | `MOVSX`, `MOVZX` | Two; byte source, dword destination | `src,dst` |
| Address | `LEA` | Two; `EA,reg32` | Source is `EA` special operand |
| Unary | `BSWAP`, `INC`, `DEC`, `NEG`, `NOT` | Two; dword or byte/dword as listed | `src,dst`; non-destructive |
| Flag mask | `CLF`, `STF`, `RVF` | One; dword mask | EFLAGS implicit |
| Stack | `PUSH`, `POP` | One; dword | `r2/rSP` implicit |
| Control | `CALL`, `JMP` | One dword target | `REL32`, absolute `imm32`, `reg32`, `mem32`; byte `#UD` |
| Return | `RET` / `RET imm32` | Zero / one imm32 | Opcodes `23H` / `2FH` |
| Exchange | `CMPXCHG` | Three; dword only | `rExpected` is `reg32` read-write |
| No-op | `NOP` | Zero | — |
| Debug breakpoint | `BP` | Zero | Opcode `E0H`; short software trap to vector 5; `CMS.DBG_EN` does not gate it |
| Control register load/store | `LDCR`, `STCR` | Two; control-register index and data | `crIndex` is `imm32`/`reg32`; `LDCR` `dst` only `reg32`; `STCR` `src` only `imm32`/`reg32`; system instruction, Kernel access checks per CR |
| Software interrupt | `INT` | One readable source | Low 8 bits are vector 0–255; gate DPL/TargetCPL/Enable rules |
| Interrupt return | `IRET` | Zero | No stack pop; uses `TRAP_EIP`, `CMS.RET_CPL`, `CMS.SAVED_GIE`; cannot raise privilege |
| TLB invalidation | `TLBINV` / `TLBINV va` | Zero / one `va` | Opcodes `34H`/`35H`; `va` only `imm32`/`reg32`; Kernel only |
| Vector instruction domain | 59 VOPs in Volume 3 | `C0H` escape + VOP + VEXT + operand tags | `reg32` tags name vector registers; `mem32` names a 64-byte block; special `C3H`–`C6H` name masks |

**Width exception:** byte register/memory data operands on dword-only schemas
raise `#UD`. `imm8` is a sign-extended short dword scalar when a dword
schema accepts an immediate, and is an eight-bit value for a byte operation.
`imm32` is invalid for byte operations. Shift counts and bit indexes are
width-neutral control values using the low five bits.

**Memory limit:** at most two explicit memory operand slots per instruction.
`ADD [memA],[memB],rD` and `ADD [memA],rS,[memA]` are permitted;
`ADD [memA],[memB],[memC]` raises `#UD`. A repeated address still counts as
two slots. `EA` for `LEA` and implicit stack accesses do not count as
explicit memory operand slots.

## Reserved and illegal encodings

The following raise `#UD` before architectural state changes:

- an em dash in the primary map, or a prefix byte used as an opcode;
- a reserved tag kind `111`, a reserved special selector, or a nonzero
  reserved payload in a `mem8`, `mem32`, `imm8`, or `imm32` tag;
- an invalid address descriptor, including `dispMode=11` with `Bpresent=1`
  or a nonzero base;
- a width mismatch, an `imm32` in a byte operation, or a byte
  register/memory data operand on a dword-only schema;
- a byte `JMP`/`CALL` target, an `imm8` `RET` adjustment, or a non-`reg32`
  `CMPXCHG` expected operand;
- a third memory operand slot;
- a second predicate prefix or a prefix without a complete instruction.

Decode validity is checked even when the predicate is false. A valid
instruction with a false predicate does not access data memory and does not
raise a data-dependent fault.
