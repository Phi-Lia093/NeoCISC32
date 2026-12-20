# Appendix B — Opcode Map {#appendix-b}

Every instruction begins with an optional predicate prefix followed by one
primary opcode byte. This appendix is the complete allocation of the 256
byte values. An em dash (`—`) denotes a reserved primary opcode: using it
as an opcode raises `#UD`. The prefix bytes `F0H`–`FFH` are not primary
opcodes.

## Primary opcode map

For readability the map is split into two tables. The first table lists
low-nibble columns `0` through `7`; the second lists columns `8` through
`F`. The row label gives the high hexadecimal digit, so row `20`, column
`1` is opcode `21H`. `PRED` cells in row `F0` are predicate prefixes whose
low nibble is the condition code; they are not opcodes.

| High | `0` | `1` | `2` | `3` | `4` | `5` | `6` | `7` |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| `00` | ADD | ADD | ADD | ADD | OR | OR | OR | OR |
| `10` | AND | AND | AND | AND | SUB | SUB | SUB | SUB |
| `20` | ALU | ALU | ALU | TEST | TEST | TEST | TEST | — |
| `30` | SHIFT | SHIFT | — | — | BIT | — | BSF | BSR |
| `40` | MOV | MOV | MOV | MOV | MOV | MOV | — | MOVZX |
| `50` | — | — | — | — | — | — | — | — |
| `60` | ROL | ROL | ROR | ROR | SHL | SHL | SHR | SHR |
| `70` | MOVF | MOVF | MOVF | — | — | — | — | — |
| `80` | — | — | — | — | — | — | — | — |
| `90` | JMP | JMP | CALL | CALL | RET | RET | — | — |
| `A0` | — | — | — | — | — | — | — | — |
| `B0` | — | — | — | — | — | — | — | — |
| `C0` | MUL | IMUL | IMUL | IMUL | MULH | IMULH | DIV | REM |
| `D0` | — | — | — | — | — | — | — | — |
| `E0` | — | — | — | — | — | — | — | — |
| `F0` | PRED | PRED | PRED | PRED | PRED | PRED | PRED | PRED |

| High | `8` | `9` | `A` | `B` | `C` | `D` | `E` | `F` |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| `00` | ADC | ADC | ADC | ADC | SBB | SBB | SBB | SBB |
| `10` | XOR | XOR | XOR | XOR | CMP | CMP | CMP | CMP |
| `20` | UNARY | UNARY | — | — | BT | BTS | BTR | BTC |
| `30` | — | — | — | — | — | — | — | — |
| `40` | MOVSX | LEA | CMPXCHG | — | PUSH | POP | PUSH | PUSH |
| `50` | — | — | — | — | — | — | — | — |
| `60` | SAR | SAR | CLF | STF | RVF | CLF | STF | RVF |
| `70` | — | — | — | — | — | — | — | — |
| `80` | — | — | — | — | — | — | — | — |
| `90` | — | — | — | — | — | — | — | — |
| `A0` | — | — | — | NOP | — | — | — | — |
| `B0` | — | — | — | — | — | — | — | — |
| `C0` | IDIV | IREM | BSWAP | — | — | — | — | — |
| `D0` | — | — | — | — | — | — | — | — |
| `E0` | — | — | — | — | — | — | — | — |
| `F0` | PRED | PRED | PRED | PRED | PRED | PRED | PRED | PRED |

There are **101 defined non-prefix primary opcodes**, **139 reserved
non-prefix primary opcodes**, and **16 predicate-prefix bytes** (`F0H`–
`FFH`), accounting for all 256 byte values.

## Predicate prefixes

A prefix byte is:

```text
bits 7..4 = 1111
bits 3..0 = cc (0–F)
byte      = F0H + cc
```

The sixteen conditions and their aliases are defined in
[Condition Codes](03-instruction-encoding.md#condition-codes). At most one
prefix may precede an opcode. A prefix followed by another prefix byte
raises `#UD`. A maximum of one prefix is part of the instruction format;
prefixes never stack.

## RX field summary

RX follows every opcode that has ModR/M and is mandatory for that opcode:

| Bits | Field | Role |
|:---:|:---|:---|
| 7:6 | `R` | High two bits of `ModR/M.reg` |
| 5:4 | `X` | High two bits of `SIB.index` |
| 3:2 | `B` | High two bits of base or register-direct `r/m` |
| 1:0 | Reserved | MUST be `00` |

The low three bits remain in ModR/M or SIB. RX.R MUST be zero when the
`reg` field is an opcode extension or a reserved `/0` field. Extension
fields that do not correspond to a live selector MUST be zero. A nonzero
reserved or illegal extension field raises `#UD`.

SIB uses `index=100` with `RX.X=00` as the no-index escape; with nonzero
RX.X, codes `r12`, `r20`, and `r28` are real index registers. A
`base=101` with `mod=00` and `RX.B=00` is the no-base `disp32` form; with
nonzero RX.B, the base is `r13`, `r21`, or `r29`.

## R3 field summary

Opcode `4AH` (`CMPXCHG`) has an R3 byte immediately after RX and before
ModR/M. R3 bits 7:5 MUST be zero; bits 4:0 hold the complete expected
register code `rExpected`. ModR/M `reg` names `rNew`, and `r/m` names the
destination. No other opcode has R3.

## ALU selection for opcodes `00H`–`22H`

For primary opcodes `00H` through `1FH`, bits 4:2 select the operation and
bits 1:0 select direction and width:

| `op` (bits 4:2) | Operation | `op` (bits 4:2) | Operation |
|:---:|:---|:---:|:---|
| 0 | `ADD` | 4 | `AND` |
| 1 | `OR` | 5 | `SUB` |
| 2 | `ADC` | 6 | `XOR` |
| 3 | `SBB` | 7 | `CMP` |

| Bits 1:0 | Width | ModR/M role | Form |
|:---:|:---|:---|:---|
| `00` | byte | `reg` = source, `r/m` = destination | `op r/m8, r8` |
| `01` | dword | `reg` = source, `r/m` = destination | `op r/m32, r32` |
| `10` | byte | `reg` = destination, `r/m` = source | `op r8, r/m8` |
| `11` | dword | `reg` = destination, `r/m` = source | `op r32, r/m32` |

The three immediate group opcodes use `ModR/M.reg` to select the same
`op` index:

| Opcode | Form | Immediate |
|:---:|:---|:---|
| `20` | `op r/m8, imm8` | 8 bits |
| `21` | `op r/m32, imm32` | 32 bits |
| `22` | `op r/m32, imm8` | 8 bits, sign-extended to 32 |

## Opcode allocation by range

### Opcodes 00H–5FH

| Range or opcode | Instruction form | ModR/M use |
|:---|:---|:---|
| `00`–`1F` | ALU register/memory family | `reg` is source or destination per direction bit |
| `20`–`22` | ALU immediate family | `reg = /op`, where `/op` is 0–7 |
| `23`, `24` | `TEST r/m8, r8`, `TEST r/m32, r32` | `reg` is one source; AND is symmetric |
| `25`, `26` | `TEST r/m8, imm8`, `TEST r/m32, imm32` | `reg = /0` reserved |
| `27` | reserved | — |
| `28`, `29` | Unary byte/dword group | `/0 NOT`, `/1 NEG`, `/2 INC`, `/3 DEC`; `/4`–`/7` reserved |
| `2A`–`2B` | reserved | — |
| `2C` | `BT r/m32, r32` | `reg` = index register, `r/m` = tested dword |
| `2D` | `BTS r/m32, r32` | `reg` = index register, `r/m` = tested dword |
| `2E` | `BTR r/m32, r32` | `reg` = index register, `r/m` = tested dword |
| `2F` | `BTC r/m32, r32` | `reg` = index register, `r/m` = tested dword |
| `30`, `31` | Immediate shift/rotate byte/dword | `/0 ROL`, `/1 ROR`, `/4 SHL`/`SAL`, `/5 SHR`, `/7 SAR`; `/2`, `/3`, `/6` reserved |
| `32`–`33` | reserved | — |
| `34` | Immediate-indexed bit-test family | `/0 BT`, `/1 BTS`, `/2 BTR`, `/3 BTC`; `/4`–`/7` reserved |
| `35` | reserved | — |
| `36`, `37` | `BSF`, `BSR` | `reg` = destination dword register |
| `38`–`3F` | reserved | — |
| `40`–`45` | `MOV` register/memory and immediate forms | per instruction entry; `44`, `45` require `/0` |
| `46` | reserved | — |
| `47`, `48` | `MOVZX`, `MOVSX` | `reg` = destination dword register |
| `49` | `LEA` | `reg` = destination; `mod ≠ 11` |
| `4A` | `CMPXCHG r/m32, rExpected, rNew` | RX, R3 expected; `reg` = new, `r/m` = destination; memory form always locked |
| `4B` | reserved | — |
| `4C`, `4D` | `PUSH r/m32`, `POP r/m32` | `reg = /0`; stack pointer is `r2/rSP` |
| `4E`, `4F` | `PUSH imm32`, `PUSH imm8` | no ModR/M |
| `50`–`5F` | reserved | — |

### Opcodes 60H–FFH

| Range or opcode | Instruction form | ModR/M use |
|:---|:---|:---|
| `60`, `61` | `ROL r/m8, rXL`, `ROL r/m32, rXL` | `reg` = count `rXL`, `r/m` = destination |
| `62`, `63` | `ROR r/m8, rXL`, `ROR r/m32, rXL` | same |
| `64`, `65` | `SHL r/m8, rXL`, `SHL r/m32, rXL` | same |
| `66`, `67` | `SHR r/m8, rXL`, `SHR r/m32, rXL` | same |
| `68`, `69` | `SAR r/m8, rXL`, `SAR r/m32, rXL` | same |
| `6A`, `6B`, `6C` | `CLF`, `STF`, `RVF` with `imm32` | no ModR/M |
| `6D`, `6E`, `6F` | `CLF r32`, `STF r32`, `RVF r32` | `mod = 11`, `reg = /0`, `r/m` = mask register |
| `70`, `71` | `MOV r32, EFLAGS`, `MOV EFLAGS, r32` | `mod = 11`, `reg = /0`, `r/m` = GPR |
| `72` | `MOV EFLAGS, imm32` | no ModR/M |
| `73`–`8F` | reserved | — |
| `90`, `92` | `JMP rel32`, `CALL rel32` | no ModR/M |
| `91`, `93` | `JMP r/m32`, `CALL r/m32` | `reg = /0` |
| `94`, `95` | `RET`, `RET imm32` | no ModR/M; stack pointer is `r2/rSP` |
| `96`–`9F` | reserved | — |
| `A0`–`AA` | reserved | — |
| `AB` | `NOP` | no ModR/M |
| `AC`–`BF` | reserved | — |
| `C0` | `MUL r32, r/m32` | `reg` = first multiplicand and destination |
| `C1` | `IMUL r32, r/m32` | `reg` = destination and first multiplicand |
| `C2` | `IMUL r32, r/m32, imm8` | `reg` = destination; immediate is sign-extended |
| `C3` | `IMUL r32, r/m32, imm32` | `reg` = destination |
| `C4` | `MULH r32, r/m32` | `reg` = first multiplicand and destination |
| `C5` | `IMULH r32, r/m32` | `reg` = first multiplicand and destination |
| `C6` | `DIV r32, r/m32` | `reg` = dividend and quotient destination |
| `C7` | `REM r32, r/m32` | `reg` = dividend and remainder destination |
| `C8` | `IDIV r32, r/m32` | `reg` = dividend and quotient destination |
| `C9` | `IREM r32, r/m32` | `reg` = dividend and remainder destination |
| `CA` | `BSWAP r32` | `/0`, `mod = 11`; `r/m` = dword register, no memory form |
| `CB`–`EF` | reserved | — |
| `F0`–`FF` | Predicate prefix `1111cccc` | one prefix maximum; not primary opcodes |

## Reserved and illegal encodings

The following cases raise `#UD`:

- an em dash in the primary map, including a prefix byte used as an
  instruction opcode after another prefix;
- a ModR/M `reg` value reserved by a group opcode or `/0` form, or a
  register value not permitted by a dedicated form;
- `LEA` or `BSWAP` with a memory or register form outside its definition;
- a nonzero RX reserved bit or a nonzero extension field that has no live
  selector;
- a nonzero R3 reserved field;
- a second predicate prefix or a prefix without a complete instruction.

Decode validity is checked even when a predicate is false. A valid
instruction with a false predicate does not access data memory and does not
raise a data-dependent fault. Reserved encodings always raise `#UD` before
any architectural state changes.
