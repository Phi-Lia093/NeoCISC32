# Appendix D — Worked Encodings and Glossary {#appendix-d}

This appendix gives additional byte-level examples and a compact glossary.
The examples are normative consequences of the encoding rules and
instruction entries. They are not an assembler grammar.

## Worked encodings

In the assembly column, `BYTE PTR` and `DWORD PTR` are size qualifiers
used only when the mnemonic and the other operand do not already make
the width clear. They are not encoded as separate bits. Hexadecimal
bytes are in memory order; the space and byte grouping are explanatory.

| Assembly syntax | Encoding | Derivation |
|:---|:---|:---|
| `MOV ECX, 12345678H` | `45 C1 78 56 34 12` | `45 /0`; ModR/M `C1` has `mod=11`, `reg=/0`, `r/m=ECX`; imm32 is little-endian |
| `XOR EAX, EAX` | `19 C0` | `XOR r/m32,r32`; `C0` has `mod=11`, `reg=EAX`, `r/m=EAX` |
| `SUB ESP, 16` | `22 EC 10` | immediate ALU `22 /5`; `EC` selects `reg=/5`, `r/m=ESP`; imm8 `10H` |
| `PUSH −1` | `4F FF` | `PUSH imm8`; `FFH` sign-extends to `FFFFFFFFH` |
| `MOVZX EAX, BL` | `47 C3` | `47`; `C3` has register-direct `reg=EAX`, `r/m=EBX` |
| `MOVSX EDX, BYTE PTR [EAX]` | `48 10` | `48`; `10` has `mod=00`, `reg=EDX`, `r/m=EAX` |
| `LEA EDX, [EAX+EBX*4+10H]` | `49 54 98 10` | `49`; `54` has `mod=01`, `reg=EDX`, `r/m=SIB`; `98` is `ss=10`, `index=EBX`, `base=EAX`; disp8 `10H` |
| `CALL EAX` | `93 C0` | indirect near call `/0`; `C0` selects register `EAX` |
| `RET 8` | `95 08 00 00 00` | dword return-pop followed by `imm32=8` |
| `JNE −5` | `65 FB FF FF FF` | condition `5` selects opcode `65H`; `rel32=FFFFFFFBH` = −5 |
| `SETNE AL` | `75 C0` | condition `5` selects `75H`; `/0`, `mod=11`, `r/m=AL` |
| `CMOVB EAX, [ECX+8]` | `82 41 08` | condition `2` selects `82H`; `mod=01`, `reg=EAX`, `r/m=ECX`; disp8 `08H` |
| `BT EAX, ECX` | `2C C8` | `2C` is `BT r/m32,r32`; `C8` has `reg=ECX` as index and `r/m=EAX` as tested dword |
| `BTS DWORD PTR [EDI], 3` | `34 0F 03` | immediate bit-test group `/1`; ModR/M `0F` has `mod=00`, `reg=/1`, `r/m=EDI`; imm8 `03H` |
| `BSWAP ECX` | `39` | base opcode `38H` plus register code 1 |
| `REPNE SCASB` | `AA 33` | string group; `SCB=33H` is repeat `11`, byte width, scan operation `011` |

The immediate bit index and the register bit index are both masked with
`AND 31`. The bit test instruction addresses one dword; it never
implicitly extends a memory bit offset beyond that dword.

## Selected semantic test vectors

The following vectors are useful when checking an independent model.
Flags not named are not claimed to change; the listed values are the
ones that the instruction defines.

| Initial state and instruction | Architectural result |
|:---|:---|
| `EAX = 7FFFFFFFH`; `ADD EAX, 1` | `EAX = 80000000H`; `CF=0`, `OF=1`, `SF=1`, `ZF=0`, `AF=1`, `PF=1` |
| `AL = 81H`; `ROL AL, 8` | `AL = 81H`; `CF=1`; `OF=0`; all other flags unchanged |
| `AL = 80H`; `SAR AL, 9` | `AL = FFH`; `CF=1`, `OF=0`, `AF=0`, `SF=1`, `ZF=0`, `PF=1` |
| `EAX = FFFFFFFFH`; `MUL` with source `2` | `EDX=00000001H`, `EAX=FFFFFFFEH`; `CF=1`, `OF=1`, `AF=0`, `SF=1`, `ZF=0`, `PF=0` |
| `EDX:EAX = FFFFFFFFFFFFFFF9H` (−7), source `2`; `IDIV` | `EAX=FFFFFFFDH` (−3); `EDX=FFFFFFFFH` (−1); all six status flags cleared |
| `EAX = 0`, `ECX = 1`; `BT EAX, ECX` | `CF=0`; `ZF` unchanged; `OF=SF=AF=PF=0` |
| `ECX = 0`; `BSR EAX, EDX` with `EDX=0` | `ZF=1`; `EAX` unchanged; other flags unchanged |
| `ESP=1000H`, dword at `[1000H] = 2000H`; `POP ESP` | final `ESP=2000H` |
| `ESP=1000H`, `EAX=1000H`; `PUSH ESP` | final `ESP=0FFCH`; dword at `[0FFCH]` is `1000H` |
| `ECX=0`, `EAX=12345678H`; `REP MOVSD` | no memory access or pointer change; `ECX` remains zero; all flags unchanged |

The rotate and shift vectors follow the repeated single-bit definitions:
the count is first reduced to five bits, and `OF` is cleared for a
nonzero count other than one. In the `SAR` example, nine shifts of an
8-bit sign-extended value leave `FFH` and the last bit shifted out is
one, which gives `CF=1`.

For a multi-register stack example, suppose `ESP=1000H` before `PUSHAD`,
with `EAX=1`, `ECX=2`, `EDX=3`, `EBX=4`, `EBP=5`, `ESI=6`, `EDI=7`.
After `PUSHAD`, `ESP=0FE0H` and the dwords at offsets `+0`, `+4`, `+8`,
`+12`, `+16`, `+20`, `+24`, `+28` are respectively `7`, `6`, `5`,
`1000H`, `4`, `3`, `2`, `1`. A following `POPAD` restores the seven
registers except that `ESP` becomes `0FE0H + 32 = 1000H`; it does not
load the saved `1000H` value from offset `+12`.

## Glossary

**Architectural state.** The registers, flags, memory-visible state,
and privilege state whose values software can observe or depend on.

**`cc`.** The four-bit condition-code selector used by `Jcc`, `SETcc`,
and `CMOVcc`.

**Dword.** A 32-bit data value, four bytes in memory.

**Effective address (EA).** The 32-bit virtual address computed from a
ModR/M and optional SIB expression before the page translation stage.

**Fault.** A synchronous exception reported with `EIP` identifying the
faulting instruction or instruction fetch. A fault's architectural
effects are described in [Appendix C](appendix-c-exception-model.md#appendix-c).

**`EFLAGS`.** The 32-bit base flags register defined in
[Flags register](02-programming-model.md#flags-register).

**`EIP`.** The 32-bit instruction pointer.

**Little-endian.** Byte order in which the least significant byte of a
multi-byte field or memory value is at the lowest address.

**ModR/M.** The byte selecting a register-direct operand or a memory
addressing form and supplying the `reg` field.

**Near transfer.** A control transfer that changes only `EIP`; no
selector or privilege-level change is part of the transfer.

**Reserved.** Not available for use by software in this revision. A
reserved instruction encoding raises `#UD`; a reserved `EFLAGS` bit is
ignored on write and reads zero.

**`SCB`.** The string-control byte following opcode `AAH`.

**SIB.** The Scale-Index-Base byte that completes a memory operand
selected by ModR/M.

**Vector.** The numeric identifier of an exception in the base
exception table. The delivery layout is reserved for the system volume.

## Conformance surface

An implementation of revision 0.1.0 conforms to this volume only if it:

1. implements every defined form in the 256-entry primary map, including
   every condition code and every string-control combination not marked
   reserved;
2. decodes the complete ModR/M and SIB mechanism with 32-bit addressing
   and byte or dword data as specified;
3. produces the defined flag result for every instruction, including the
   zero-count, large-count, zero-source, sign-extension, wrap, and
   aliasing cases in the entries;
4. raises `#UD`, `#DE`, and `#PF` with the precision and priority in
   [Appendix C](appendix-c-exception-model.md#appendix-c); and
5. exposes no segment, real-mode, virtual-8086, decimal, floating-point,
   coprocessor, or 16-bit operand state through the base instructions.

Cycle timing and internal structures are outside this conformance
surface. An implementation may add privileged facilities only when a
later volume defines them without changing the results of the base
instructions in this volume.
