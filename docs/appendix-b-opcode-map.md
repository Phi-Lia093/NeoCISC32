# Appendix B — Opcode Map {#appendix-b}

Every instruction begins with one primary opcode byte. This appendix is
the complete allocation of those 256 byte values and of the ModR/M
extensions used by opcode groups. An em dash (`—`) denotes a reserved
entry: executing it raises `#UD`. No prefix or escape byte is implied by
the tables.

## Primary opcode map

For readability the map is split into two tables. The first table lists
low-nibble columns `0` through `7`; the second lists columns `8` through
`F`. The row label gives the high hexadecimal digit, so row `20`, column
`1` is opcode `21H` and row `20`, column `C` is opcode `2CH`. Cells such
as `Jcc` represent sixteen individually defined opcodes selected by the
low nibble; see [Condition Codes](03-instruction-encoding.md#condition-codes).

| High | `0` | `1` | `2` | `3` | `4` | `5` | `6` | `7` |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| `00` | ADD | ADD | ADD | ADD | OR | OR | OR | OR |
| `10` | AND | AND | AND | AND | SUB | SUB | SUB | SUB |
| `20` | ALU | ALU | ALU | TEST | TEST | TEST | TEST | — |
| `30` | ROT/SH | ROT/SH | ROT/SH | ROT/SH | BT | — | BSF | BSR |
| `40` | MOV | MOV | MOV | MOV | MOV | MOV | — | MOVZX |
| `50` | PUSHAD | POPAD | PUSHFD | POPFD | LEAVE | CDQ | — | — |
| `60` | Jcc | Jcc | Jcc | Jcc | Jcc | Jcc | Jcc | Jcc |
| `70` | SETcc | SETcc | SETcc | SETcc | SETcc | SETcc | SETcc | SETcc |
| `80` | CMOVcc | CMOVcc | CMOVcc | CMOVcc | CMOVcc | CMOVcc | CMOVcc | CMOVcc |
| `90` | JMP | JMP | CALL | CALL | RET | RET | LOOP | LOOPE |
| `A0` | — | — | — | — | — | — | — | — |
| `B0` | STD | — | — | — | — | — | — | — |
| `C0` | MUL/DIV | IMUL | IMUL | IMUL | — | — | — | — |
| `D0` | — | — | — | — | — | — | — | — |
| `E0` | — | — | — | — | — | — | — | — |
| `F0` | — | — | — | — | — | — | — | — |

| High | `8` | `9` | `A` | `B` | `C` | `D` | `E` | `F` |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| `00` | ADC | ADC | ADC | ADC | SBB | SBB | SBB | SBB |
| `10` | XOR | XOR | XOR | XOR | CMP | CMP | CMP | CMP |
| `20` | UNARY | UNARY | — | — | BT | BTS | BTR | BTC |
| `30` | BSWAP | BSWAP | BSWAP | BSWAP | BSWAP | BSWAP | BSWAP | BSWAP |
| `40` | MOVSX | LEA | XCHG | XCHG | PUSH | POP | PUSH | PUSH |
| `50` | — | — | — | — | — | — | — | — |
| `60` | Jcc | Jcc | Jcc | Jcc | Jcc | Jcc | Jcc | Jcc |
| `70` | SETcc | SETcc | SETcc | SETcc | SETcc | SETcc | SETcc | SETcc |
| `80` | CMOVcc | CMOVcc | CMOVcc | CMOVcc | CMOVcc | CMOVcc | CMOVcc | CMOVcc |
| `90` | LOOPNE | JECXZ | — | — | — | — | — | — |
| `A0` | — | — | STRING | NOP | CLC | STC | CMC | CLD |
| `B0` | — | — | — | — | — | — | — | — |
| `C0` | — | — | — | — | — | — | — | — |
| `D0` | — | — | — | — | — | — | — | — |
| `E0` | — | — | — | — | — | — | — | — |
| `F0` | — | — | — | — | — | — | — | — |

## ALU selection for opcodes `00H`–`22H`

For primary opcodes `00H` through `1FH`, bits 4:2 select the arithmetic or
logical operation and bits 1:0 select direction and width:

| `op` (bits 4:2) | Operation | `op` (bits 4:2) | Operation |
|:---:|:---|:---:|:---|
| 0 | `ADD` | 4 | `AND` |
| 1 | `OR` | 5 | `SUB` |
| 2 | `ADC` | 6 | `XOR` |
| 3 | `SBB` | 7 | `CMP` |

The two low bits of these opcodes are:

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

| Range or opcode | Instruction form | ModR/M use |
|:---|:---|:---|
| `00`–`1F` | ALU register/memory family | `reg` is source or destination per direction bit |
| `20`–`22` | ALU immediate family | `reg = /op`, where `/op` is 0–7 |
| `23`, `24` | `TEST r/m8, r8`, `TEST r/m32, r32` | `reg` and `r/m` name the two tested operands (the AND is symmetric) |
| `25`, `26` | `TEST r/m8, imm8`, `TEST r/m32, imm32` | `reg = /0` reserved |
| `27` | reserved | — |
| `28`, `29` | Unary byte/dword group | `/0 NOT`, `/1 NEG`, `/2 INC`, `/3 DEC`; `/4`–`/7` reserved |
| `2A`–`2B` | reserved | — |
| `2C` | `BT r/m32, r32` | `reg` = index register, `r/m` = tested dword |
| `2D` | `BTS r/m32, r32` | `reg` = index register, `r/m` = tested dword |
| `2E` | `BTR r/m32, r32` | `reg` = index register, `r/m` = tested dword |
| `2F` | `BTC r/m32, r32` | `reg` = index register, `r/m` = tested dword |
| `30`, `31` | Rotate/shift byte/dword by `imm8` | `/0 ROL`, `/1 ROR`, `/2 RCL`, `/3 RCR`, `/4 SHL`/`SAL`, `/5 SHR`, `/7 SAR`; `/6` reserved |
| `32`, `33` | Rotate/shift byte/dword by `CL` | Same extensions as `30`, `31` |
| `34` | Immediate-indexed `BT` family: `r/m32, imm8` | `/0 BT`, `/1 BTS`, `/2 BTR`, `/3 BTC`; `/4`–`/7` reserved |
| `35` | reserved | — |
| `36`, `37` | `BSF`, `BSR` | `reg` = destination dword register |
| `38`–`3F` | `BSWAP` + `rd` | no ModR/M; low opcode bits are register code |
| `40`–`45` | `MOV` register/memory and immediate forms | per instruction entry; `44`, `45` require `/0` |
| `46` | reserved | — |
| `47`, `48` | `MOVZX`, `MOVSX` | `reg` = destination dword register |
| `49` | `LEA` | `reg` = destination dword register; `mod ≠ 11` |
| `4A`, `4B` | `XCHG` byte/dword | `reg` and `r/m` are exchanged |
| `4C`, `4D` | `PUSH r/m32`, `POP r/m32` | `reg = /0` reserved |
| `4E`, `4F` | `PUSH imm32`, `PUSH imm8` | no ModR/M |
| `50`–`55` | `PUSHAD`, `POPAD`, `PUSHFD`, `POPFD`, `LEAVE`, `CDQ` | no ModR/M |
| `56`–`5F` | reserved | — |
| `60`–`6F` | `Jcc rel32` | no ModR/M; low nibble is `cc` |
| `70`–`7F` | `SETcc r/m8` | `reg = /0` reserved; low nibble is `cc` |
| `80`–`8F` | `CMOVcc r32, r/m32` | `reg` = destination; low nibble is `cc` |
| `90`, `92` | `JMP rel32`, `CALL rel32` | no ModR/M |
| `91`, `93` | `JMP r/m32`, `CALL r/m32` | `reg = /0` reserved |
| `94`, `95` | `RET`, `RET imm32` | no ModR/M |
| `96`–`99` | `LOOP`, `LOOPE`, `LOOPNE`, `JECXZ` relative forms | no ModR/M |
| `9A`–`A9` | reserved | — |
| `AA` | string group | one `SCB` byte follows |
| `AB` | `NOP` | no ModR/M |
| `AC`–`B0` | `CLC`, `STC`, `CMC`, `CLD`, `STD` | no ModR/M |
| `B1`–`BF` | reserved | — |
| `C0` | `MUL`/`IMUL`/`DIV`/`IDIV` dword group | `/0 MUL`, `/1 IMUL`, `/2 DIV`, `/3 IDIV`; `/4`–`/7` reserved |
| `C1` | `IMUL r32, r/m32` | `reg` = destination |
| `C2` | `IMUL r32, r/m32, imm8` | `reg` = destination |
| `C3` | `IMUL r32, r/m32, imm32` | `reg` = destination |
| `C4`–`FF` | reserved | — |

## String-control byte values

The valid `SCB` values following primary opcode `AAH` are listed by
operation. A cell shows `SCB` in hexadecimal followed by the mnemonic.
All other `SCB` values are reserved and raise `#UD`.

| Operation | No repeat | `REP` | `REPE`/`REPZ` | `REPNE`/`REPNZ` |
|:---|:---|:---|:---|:---|
| `MOVS` | `00` `MOVSB`; `08` `MOVSD` | `10` `REP MOVSB`; `18` `REP MOVSD` | invalid | invalid |
| `STOS` | `01` `STOSB`; `09` `STOSD` | `11` `REP STOSB`; `19` `REP STOSD` | invalid | invalid |
| `LODS` | `02` `LODSB`; `0A` `LODSD` | `12` `REP LODSB`; `1A` `REP LODSD` | invalid | invalid |
| `SCAS` | `03` `SCASB`; `0B` `SCASD` | `13` `REP SCASB`; `1B` `REP SCASD` | `23` `REPE SCASB`; `2B` `REPE SCASD` | `33` `REPNE SCASB`; `3B` `REPNE SCASD` |
| `CMPS` | `04` `CMPSB`; `0C` `CMPSD` | `14` `REP CMPSB`; `1C` `REP CMPSD` | `24` `REPE CMPSB`; `2C` `REPE CMPSD` | `34` `REPNE CMPSB`; `3C` `REPNE CMPSD` |

For `SCAS` and `CMPS`, the `REP` row has the same repeat-while-equal
behavior as `REPE`. The `REP` spelling is a synonym there, not a third
comparison rule. The aliases `REPZ` and `REPNZ` have the same values as
`REPE` and `REPNE`.

## Reserved and illegal encodings

The following cases raise `#UD` and do not access data memory:

- an em dash cell in the primary map;
- a ModR/M `reg` value listed as reserved for a group opcode or `/0`
  opcode, or a register value in a reserved extension;
- `LEA` with ModR/M `mod = 11`;
- an `SCB` with nonzero bits 7:6, an operation code above 4, or an
  invalid repeat/operation combination.

All ModR/M and SIB register codes not explicitly listed as unavailable
are defined. In particular, `r/m = 100` with `mod ≠ 11` always means SIB,
and `index = 100` always means no index. An implementation MUST check
reserved encodings before changing architectural state.
