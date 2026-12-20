## LEA — Load Effective Address

| Opcode | Instruction | Description |
|:---|:---|:---|
| `49` | `LEA r32, m` | Load effective address of memory operand into register |

**Operation**

```text
DEST ← EA(SRC);                   (* modulo 2^32; no memory access *)
```

**Description**

`LEA` computes the 32-bit effective address of its memory operand and
writes that value into the destination register. ModR/M `reg` selects the
destination and the `r/m` field must specify a memory form with
`mod ≠ 11`. Every valid addressing expression in
[Instruction Encoding](03-instruction-encoding.md#instruction-encoding) is accepted, including a
base, scaled index, 8-bit or 32-bit displacement, or a no-base indexed
form. The calculation wraps modulo 2^32.

`LEA` is an arithmetic instruction for address expressions, not a load.
It does not read the memory at the computed address and therefore cannot
raise `#PF` by itself. It can compute a linear combination such as
`EAX + ECX*4 + 8` or obtain the address of a stack object without using a
pointer-sized addition sequence. A `mod = 11` register form is illegal
and raises `#UD`.

**Flags Affected**

None.

**Exceptions**

`#UD` if the ModR/M byte selects a register operand (`mod = 11`) or uses a
reserved encoding. `#PF` is not raised because `LEA` performs no data
access.

## LEAVE — Leave Stack Frame

| Opcode | Instruction | Description |
|:---|:---|:---|
| `54` | `LEAVE` | Restore ESP from EBP and pop the saved EBP |

**Operation**

```text
saved_EBP ← Read32(EBP);
new_ESP ← EBP + 4;                (* modulo 2^32 *)
EBP ← saved_EBP;
ESP ← new_ESP;
```

**Description**

`LEAVE` removes a stack frame constructed with `EBP` as the frame pointer.
It reads the dword at the address held in `EBP`, sets `ESP` to `EBP + 4`,
and loads that dword into `EBP`. The operations are atomic with respect
to faults: if the read raises `#PF`, neither register is changed. The
instruction has no operands. A typical sequence is to save the caller's
`EBP` with `PUSH EBP`, set `EBP ← ESP`, allocate local storage from
`ESP`, and later execute `LEAVE` followed by `RET`.

`LEAVE` does not pop a return address and does not change the privilege
level. It can be used regardless of how the frame was constructed, and
it does not require the 80386 `ENTER` instruction, which is not part of
this edition.

**Flags Affected**

None.

**Exceptions**

`#PF` if the dword at `[EBP]` cannot be read.

## LODS — Load String

| Opcode | Instruction | Description |
|:---|:---|:---|
| `AA 02` | `LODSB` | Load AL from byte [ESI] and update ESI |
| `AA 0A` | `LODSD` | Load EAX from dword [ESI] and update ESI |
| `AA 12` | `REP LODSB` | Repeat byte load from [ESI] into AL |
| `AA 1A` | `REP LODSD` | Repeat dword load from [ESI] into EAX |

The string-control encoding and valid repeat modes are defined in
[String Operations](04-instruction-set-overview.md#string-operations). `REPE` and `REPNE` encodings
with `LODS` are reserved.

**Operation**

```text
(* One primitive iteration; W = 1 for B, W = 4 for D *)
DEST ← memW[ESI];
ESI ← ESI + (DF ? −W : +W);       (* modulo 2^32 *)
```

Without a repeat mode, the primitive iteration runs exactly once. With
`REP`, `ECX` is the down-counter: if it is zero no load or pointer update
occurs; otherwise each loaded element overwrites the same destination
(`AL` or `EAX`) and `ECX` is decremented. The instruction stops when
`ECX = 0`. The full loop and restart rule is given in
[String Operations](04-instruction-set-overview.md#string-operations).

**Description**

`LODSB` loads one byte from the virtual address in `ESI` into `AL`.
`LODSD` loads four bytes from the virtual address in `ESI` into `EAX`.
`ESI` is then incremented by one or four when `DF = 0`, or decremented by
that amount when `DF = 1`. There is no destination memory write and no
source index other than `ESI`.

The common `REP LODS` form processes a block but leaves only the last
loaded element in the accumulator; it is normally used when only the final
value is wanted. To inspect every loaded element, software uses a loop
without `REP`.

**Flags Affected**

None. `DF` controls the pointer direction but is not changed.

**Exceptions**

`#UD` for a reserved string-control encoding or invalid repeat mode.
`#PF` if the source memory operand cannot be read. For a repeated
instruction, completed iterations remain committed and a faulting
iteration has no partial architectural effect.

## LOOP — Loop while ECX is Nonzero

| Opcode | Instruction | Description |
|:---|:---|:---|
| `96` | `LOOP rel32` | Decrement ECX and branch if nonzero |

**Operation**

```text
nextEIP ← EIP + 5;
ECX ← ECX − 1;                    (* modulo 2^32; flags unchanged *)
IF ECX ≠ 0 THEN
    EIP ← nextEIP + SignExtend32(rel32);
ELSE
    EIP ← nextEIP;
FI;
```

**Description**

`LOOP` decrements the full dword `ECX` by one without changing flags, then
branches to the relative target if the new value is nonzero. It is a
single-instruction counted loop. The count is 32 bits: there is no `CX`
or `LOOPW` form. If `ECX` is zero on entry, the decrement produces
`FFFFFFFFH` and the branch is taken; software that needs a zero-trip
bypass uses `JECXZ` before the loop.

The target is a signed 32-bit displacement from the next instruction and
control remains within the current privilege level and address space.
`LOOP` tests only the decremented count, not `ZF`.

**Flags Affected**

None. `ECX` is written, but no flag is changed.

**Exceptions**

None for a defined encoding. `#PF` can occur when fetching the target
after a taken branch.

## LOOPE — Loop while Equal

| Opcode | Instruction | Description |
|:---|:---|:---|
| `97` | `LOOPE rel32` | Decrement ECX; branch if nonzero and ZF=1 |

**Operation**

```text
nextEIP ← EIP + 5;
ECX ← ECX − 1;
IF ECX ≠ 0 AND ZF = 1 THEN
    EIP ← nextEIP + SignExtend32(rel32);
ELSE
    EIP ← nextEIP;
FI;
```

**Description**

`LOOPE` combines a decrement of `ECX` with a branch that requires both a
nonzero new count and `ZF = 1`. It is the usual loop tail for a search
that continues while compared values are equal. The decrement does not
change flags. The condition is evaluated using the `ZF` value that was
already present on entry to `LOOPE`. `LOOPE` and `LOOPZ` are aliases.

**Flags Affected**

None. `ECX` is written, but no flag is changed.

**Exceptions**

None for a defined encoding. `#PF` can occur when fetching the target
after a taken branch.

## LOOPNE — Loop while Not Equal

| Opcode | Instruction | Description |
|:---|:---|:---|
| `98` | `LOOPNE rel32` | Decrement ECX; branch if nonzero and ZF=0 |

**Operation**

```text
nextEIP ← EIP + 5;
ECX ← ECX − 1;
IF ECX ≠ 0 AND ZF = 0 THEN
    EIP ← nextEIP + SignExtend32(rel32);
ELSE
    EIP ← nextEIP;
FI;
```

**Description**

`LOOPNE` is the complementary counted loop. It decrements `ECX`, then
branches only when the new count is nonzero and the existing `ZF` is
zero. It does not write a flag. `LOOPNE` and `LOOPNZ` are aliases. The
count wraps as a 32-bit value, and the branch target is relative to the
next instruction.

**Flags Affected**

None. `ECX` is written, but no flag is changed.

**Exceptions**

None for a defined encoding. `#PF` can occur when fetching the target
after a taken branch.

## MOV — Move Data

| Opcode | Instruction | Description |
|:---|:---|:---|
| `40` | `MOV r/m8, r8` | Copy byte register to r/m8 |
| `41` | `MOV r/m32, r32` | Copy dword register to r/m32 |
| `42` | `MOV r8, r/m8` | Copy r/m8 to byte register |
| `43` | `MOV r32, r/m32` | Copy r/m32 to dword register |
| `44 /0` | `MOV r/m8, imm8` | Copy immediate byte to r/m8 |
| `45 /0` | `MOV r/m32, imm32` | Copy immediate dword to r/m32 |

**Operation**

```text
DEST ← SRC;                       (* register, memory, or immediate *)
```

**Description**

`MOV` copies a byte or dword between a register and memory, between two
registers, from memory to a register, or from an immediate to a register
or memory. The destination is not read as an operand; a memory
destination is written without a preceding read of its old value. A
dword move copies all 32 bits. A byte move to a register alias updates
only bits 7:0, leaving bits 31:8 unchanged. A byte move to memory writes
exactly one byte. The immediate forms use the `r/m` field for the
destination and require ModR/M `reg = 000` (`/0`).

`MOV` does not set flags. It has no forms for segment, control, or debug
registers, and no moffs or accumulator-special forms. Every memory address
uses the common ModR/M and SIB mechanism. To zero-extend a byte, use
`MOVZX`; to load a sign-extended byte, use `MOVSX`.

**Flags Affected**

None.

**Exceptions**

`#UD` for an illegal ModR/M extension or other reserved encoding. `#PF`
if a memory source cannot be read or a memory destination cannot be
written. A fault leaves architectural state unchanged.

## MOVS — Move String

| Opcode | Instruction | Description |
|:---|:---|:---|
| `AA 00` | `MOVSB` | Copy byte [ESI] to [EDI], update both indexes |
| `AA 08` | `MOVSD` | Copy dword [ESI] to [EDI], update both indexes |
| `AA 10` | `REP MOVSB` | Repeat byte copy from [ESI] to [EDI] |
| `AA 18` | `REP MOVSD` | Repeat dword copy from [ESI] to [EDI] |

The repeat-controlled forms use the string-control encoding and rules in
[String Operations](04-instruction-set-overview.md#string-operations). `REPE` and `REPNE` are invalid
with `MOVS`.

**Operation**

```text
(* One primitive iteration; W = 1 for B, W = 4 for D *)
temp ← memW[ESI];
memW[EDI] ← temp;
ESI ← ESI + (DF ? −W : +W);       (* modulo 2^32 *)
EDI ← EDI + (DF ? −W : +W);       (* modulo 2^32 *)
```

Without a repeat mode, exactly one primitive iteration runs. With `REP`,
the iteration runs while `ECX ≠ 0`; each completed iteration decrements
`ECX`. If `ECX = 0` on entry to a repeated form, no access or update
occurs. The loop and fault-restart rules are defined in
[String Operations](04-instruction-set-overview.md#string-operations).

**Description**

`MOVSB` copies one byte from the virtual address in `ESI` to the virtual
address in `EDI`. `MOVSD` copies one dword using little-endian byte order.
Both index registers are then adjusted by `+1`/`+4` when `DF = 0` or by
`−1`/`−4` when `DF = 1`. There are no segment registers or segment
overrides and no explicit operands.

Overlapping source and destination ranges require attention. With
`DF = 0` both pointers increase; if `EDI > ESI` and destination overlaps
unread source bytes, a forward copy can overwrite source bytes before
they are read. Set `DF = 1` for a backward copy in that case, or choose a
non-overlapping buffer. The hardware does not detect overlap.

**Flags Affected**

None. `DF` controls pointer direction but is unchanged.

**Exceptions**

`#UD` for a reserved string-control encoding or invalid repeat mode.
`#PF` if the source read or destination write cannot be completed. In a
repeated instruction, completed iterations remain committed; the
faulting iteration has no partial architectural effect.

## MOVSX — Move with Sign Extension

| Opcode | Instruction | Description |
|:---|:---|:---|
| `48` | `MOVSX r32, r/m8` | Sign-extend byte source to dword register |

**Operation**

```text
DEST ← SignExtend8(SRC);
```

**Description**

`MOVSX` reads a byte source, copies its sign bit (bit 7) into bits 31:8
of the destination, and writes the resulting dword. The source may be a
low-byte register alias or a memory byte. This is the instruction for
converting a signed byte to a signed dword without changing the arithmetic
flags. ModR/M `reg` selects the dword destination and `r/m` selects the
byte source. There is no 16-bit sign-extension form in this edition.

**Flags Affected**

None.

**Exceptions**

`#UD` for an illegal encoding. `#PF` if the byte source is in memory and
cannot be read.

## MOVZX — Move with Zero Extension

| Opcode | Instruction | Description |
|:---|:---|:---|
| `47` | `MOVZX r32, r/m8` | Zero-extend byte source to dword register |

**Operation**

```text
DEST ← ZeroExtend8(SRC);
```

**Description**

`MOVZX` reads a byte source, writes that byte into bits 7:0 of the
destination, and clears bits 31:8. The source may be a low-byte register
alias or a memory byte. It is commonly used after a byte load because
the byte load itself changes only the low byte of its destination
register. ModR/M `reg` selects the dword destination and `r/m` selects the
byte source. There is no 16-bit zero-extension form in this edition.

**Flags Affected**

None.

**Exceptions**

`#UD` for an illegal encoding. `#PF` if the byte source is in memory and
cannot be read.

## MUL — Unsigned Multiply

| Opcode | Instruction | Description |
|:---|:---|:---|
| `C0 /0` | `MUL r/m32` | Unsigned multiply EAX by r/m32, result in EDX:EAX |

**Operation**

```text
a ← ZeroExtend64(EAX);
b ← ZeroExtend64(SRC);
product ← a × b;                  (* unsigned 64-bit product *)
EDX ← High32(product);
EAX ← Low32(product);
CF ← OF ← (EDX ≠ 0);
AF ← 0;
SF ← EAX[31];  ZF ← (EAX = 0);  PF ← EvenParity(LowByte(EAX));
```

**Description**

`MUL` multiplies `EAX` by the unsigned 32-bit source and writes the full
64-bit unsigned product to `EDX:EAX`, with `EDX` as the high half. `CF`
and `OF` are both set if the product needs more than 32 bits (`EDX ≠ 0`)
and both cleared otherwise. The other status flags describe the low
dword in `EAX` and are fully defined; `AF` is cleared. Only the dword
form exists in this edition.

**Flags Affected**

`CF` and `OF` report whether the product fits in 32 bits. `SF`, `ZF`, and
`PF` are set from `EAX`; `AF` is cleared. `DF` is unchanged.

**Exceptions**

`#UD` for an illegal ModR/M extension or other reserved encoding. `#PF`
if the source memory operand cannot be read. `#DE` cannot be raised.

## NEG — Two's Complement Negate

| Opcode | Instruction | Description |
|:---|:---|:---|
| `28 /1` | `NEG r/m8` | Negate r/m8 |
| `29 /1` | `NEG r/m32` | Negate r/m32 |

**Operation**

```text
(result, CF, PF, AF, ZF, SF, OF) ← SUB_FLAGS(0, DEST, 0);
DEST ← result;
```

**Description**

`NEG` replaces its operand by its two's-complement negation, which is
equivalent to subtracting it from zero. A nonzero operand produces a
set `CF` and a zero operand clears `CF`. The most negative signed value
of the operand width is unchanged by negation, and `OF` is set for that
case. The operand may be a byte or dword register or memory location.

**Flags Affected**

`CF`, `PF`, `AF`, `ZF`, `SF`, and `OF` are set by `SUB_FLAGS(0, DEST, 0)`.
In particular, `CF` is zero when the original operand was zero and one
otherwise. `DF` is unchanged.

**Exceptions**

`#UD` for an illegal ModR/M extension or other reserved encoding. `#PF`
if a memory operand cannot be read or written.

## NOP — No Operation

| Opcode | Instruction | Description |
|:---|:---|:---|
| `AB` | `NOP` | Perform no operation |

**Operation**

```text
(* no architectural state change *)
```

**Description**

`NOP` advances `EIP` past its single opcode byte without changing any
other architectural state. It is not an alias for another instruction's
encoding; the one-byte opcode `ABH` is its only form.

**Flags Affected**

None.

**Exceptions**

None.

## NOT — One's Complement

| Opcode | Instruction | Description |
|:---|:---|:---|
| `28 /0` | `NOT r/m8` | Complement all bits of r/m8 |
| `29 /0` | `NOT r/m32` | Complement all bits of r/m32 |

**Operation**

```text
DEST ← NOT DEST;
```

**Description**

`NOT` replaces every bit of its destination with its complement. It
behaves as a bitwise inversion and does not change any flag. The operand
may be a byte or dword register or memory location.

**Flags Affected**

None.

**Exceptions**

`#UD` for an illegal ModR/M extension or other reserved encoding. `#PF`
if a memory operand cannot be read or written.

## OR — Logical OR

| Opcode | Instruction | Description |
|:---|:---|:---|
| `04` | `OR r/m8, r8` | Bitwise OR byte register with r/m8 |
| `05` | `OR r/m32, r32` | Bitwise OR dword register with r/m32 |
| `06` | `OR r8, r/m8` | Bitwise OR r/m8 with byte register |
| `07` | `OR r32, r/m32` | Bitwise OR r/m32 with dword register |
| `20 /1` | `OR r/m8, imm8` | Bitwise OR r/m8 with immediate |
| `21 /1` | `OR r/m32, imm32` | Bitwise OR r/m32 with immediate dword |
| `22 /1` | `OR r/m32, imm8` | Bitwise OR r/m32 with sign-extended imm8 |

**Operation**

```text
result ← DEST OR SRC;
DEST ← result;
CF ← 0;  OF ← 0;  AF ← 0;
SF ← SignBit(result);
ZF ← (result = 0);
PF ← EvenParity(LowByte(result));
```

**Description**

`OR` performs a bitwise logical disjunction on every bit position. It is
typically used to set selected bits. Immediate operands are extended to
the destination width before the operation. The source is unchanged.

**Flags Affected**

`CF`, `OF`, and `AF` are cleared. `SF`, `ZF`, and `PF` are set from the
result. `DF` is unchanged.

**Exceptions**

`#UD` for an illegal encoding. `#PF` if a memory operand cannot be read or
written. A fault leaves architectural state unchanged.

## POP — Pop Stack

| Opcode | Instruction | Description |
|:---|:---|:---|
| `4D /0` | `POP r/m32` | Pop dword from stack into register or memory |

**Operation**

```text
value ← Read32(ESP);             (* old top of stack *)
newESP ← ESP + 4;                (* modulo 2^32 *)
IF destination is a register THEN
    destAddress ← none;
ELSE
    destAddress ← EA(DEST) computed with ESP replaced by newESP;
FI;
IF destination register is ESP THEN
    ESP ← value;                 (* popped value becomes the new ESP *)
ELSE
    ESP ← newESP;
    IF destination is memory THEN Write32(destAddress, value);
    ELSE DEST ← value;
    FI;
FI;
```

**Description**

`POP` reads the dword at the current top of stack and then advances `ESP`
by four. The destination is a dword register or a memory dword encoded
by ModR/M with `r/m` as the destination; `reg` is reserved as `/0`.
For a memory destination, the effective address is computed after the
stack-pointer increment. Thus an address based on `ESP` refers to the
new `ESP`, not the old top.

If the destination register is `ESP`, the loaded value replaces the
incremented stack pointer and becomes the final `ESP`. The old top slot
has still been consumed. A memory destination that overlaps the stack
slot is written after the slot has been read. These rules are
deterministic and apply equally to `POP` of `ESP` and to an addressing
expression that uses `ESP`.

**Flags Affected**

None.

**Exceptions**

`#UD` for an illegal ModR/M extension or other reserved encoding. `#PF`
if the stack read or destination memory write cannot be completed. A
fault leaves architectural state unchanged.

## POPAD — Pop All General Registers

| Opcode | Instruction | Description |
|:---|:---|:---|
| `51` | `POPAD` | Pop EDI, ESI, EBP, skip ESP slot, EBX, EDX, ECX, EAX |

**Operation**

```text
s ← ESP;
EDI ← Read32(s + 0);
ESI ← Read32(s + 4);
EBP ← Read32(s + 8);
(* dword at s + 12 is ignored *)
EBX ← Read32(s + 16);
EDX ← Read32(s + 20);
ECX ← Read32(s + 24);
EAX ← Read32(s + 28);
ESP ← s + 32;                     (* modulo 2^32 *)
```

All eight reads are treated as one instruction: if any read fault, no
register is changed. The pseudo-code loads temporaries before committing
the register file; the arithmetic on `s + k` is modulo 2^32.

**Description**

`POPAD` restores the seven general registers other than `ESP` from eight
consecutive dwords on the stack. The order is the inverse of `PUSHAD`.
The fourth dword read, corresponding to the saved original `ESP`, is
discarded; the new `ESP` is always the old `ESP + 32`, not the discarded
value. The mnemonic is the dword-only form; `POPA` is not defined because
there is no 16-bit register state.

**Flags Affected**

None.

**Exceptions**

`#PF` if any of the eight dwords cannot be read. A fault leaves all
architectural register state unchanged.

## POPFD — Pop Flags into EFLAGS

| Opcode | Instruction | Description |
|:---|:---|:---|
| `53` | `POPFD` | Pop dword from stack into EFLAGS |

**Operation**

```text
value ← Read32(ESP);
ESP ← ESP + 4;                    (* modulo 2^32 *)
EFLAGS ← value AND 00000CD5H;
```

**Description**

`POPFD` pops a dword from the stack and loads the defined `CF`, `PF`,
`AF`, `ZF`, `SF`, `DF`, and `OF` bits from it. All reserved bits and
undefined positions are ignored and read as zero; writable reserved bits
do not exist. If the popped dword has arbitrary other bits set, those
bits still do not become architectural state. `POPFD` has no operand and
does not change any general register except `ESP`. It is the privileged
interface-free way in this edition to restore all defined flags at once;
there is no interrupt-enable bit in `EFLAGS`.

**Flags Affected**

`CF`, `PF`, `AF`, `ZF`, `SF`, `DF`, and `OF` are written from the popped
value. All other flag bits remain zero.

**Exceptions**

`#PF` if the dword on the stack cannot be read. A fault leaves all
architectural state unchanged.

## PUSH — Push onto Stack

| Opcode | Instruction | Description |
|:---|:---|:---|
| `4C /0` | `PUSH r/m32` | Push dword register or memory operand |
| `4E` | `PUSH imm32` | Push immediate dword |
| `4F` | `PUSH imm8` | Push sign-extended immediate byte |

**Operation**

```text
IF opcode is 4EH THEN value ← imm32;
ELSE IF opcode is 4FH THEN value ← SignExtend8(imm8);
ELSE value ← SRC;                (* read before ESP is decremented *)
FI;
ESP ← ESP − 4;                    (* modulo 2^32 *)
Write32(ESP, value);
```

**Description**

`PUSH` decrements `ESP` by four and writes a dword at the new top of
stack. For a memory operand, the effective address is computed and the
dword read before `ESP` is decremented; an address using `ESP` therefore
uses the value from before the push. The register form `PUSH ESP` pushes
the value of `ESP` before the decrement. For the `r/m32` form, ModR/M
`reg` is reserved as `/0`.

`PUSH imm32` places the 32-bit immediate directly on the stack.
`PUSH imm8` sign-extends its byte operand to 32 bits first, so immediate
`FFH` pushes `FFFFFFFFH`. Only dword stack operands exist; there is no
16-bit push and no segment-register push. `PUSHFD` and `PUSHAD` are
separate instructions.

**Flags Affected**

None.

**Exceptions**

`#UD` for an illegal ModR/M extension or other reserved encoding. `#PF`
if a source memory operand cannot be read or the stack write cannot be
completed. A fault leaves `ESP` and all other architectural state
unchanged.

## PUSHAD — Push All General Registers

| Opcode | Instruction | Description |
|:---|:---|:---|
| `50` | `PUSHAD` | Push EAX, ECX, EDX, EBX, original ESP, EBP, ESI, EDI |

**Operation**

```text
s ← ESP;                         (* original stack pointer *)
Write32(s − 4,  EAX);
Write32(s − 8,  ECX);
Write32(s − 12, EDX);
Write32(s − 16, EBX);
Write32(s − 20, s);              (* original ESP, not the decremented ESP *)
Write32(s − 24, EBP);
Write32(s − 28, ESI);
Write32(s − 32, EDI);
ESP ← s − 32;                    (* modulo 2^32 *)
```

**Description**

`PUSHAD` saves all eight dword general registers in a fixed order. The
resulting stack layout, from the final top of stack upward, is:

| Offset from new ESP | Saved value |
|:---:|:---|
| +0 | `EDI` |
| +4 | `ESI` |
| +8 | `EBP` |
| +12 | Original `ESP` before `PUSHAD` |
| +16 | `EBX` |
| +20 | `EDX` |
| +24 | `ECX` |
| +28 | `EAX` |

The dword written for `ESP` is the original value `s`, not a value that
changes as the instruction pushes. `POPAD` can restore the seven other
registers but skips this saved `ESP` slot. The eight stores are atomic
with respect to architectural faults; if any raises `#PF`, the register
state and memory are unchanged. This dword-only mnemonic replaces the
16-bit `PUSHA` form, which does not exist in this architecture.

**Flags Affected**

None.

**Exceptions**

`#PF` if any of the eight stack stores cannot be completed. A fault
leaves architectural state unchanged.

## PUSHFD — Push EFLAGS

| Opcode | Instruction | Description |
|:---|:---|:---|
| `52` | `PUSHFD` | Push EFLAGS as a dword |

**Operation**

```text
ESP ← ESP − 4;                    (* modulo 2^32 *)
Write32(ESP, EFLAGS);
```

**Description**

`PUSHFD` pushes the complete 32-bit `EFLAGS` value onto the stack. The
reserved positions are zero, so the value written has nonzero bits only
in positions 0, 2, 4, 6, 7, 10, and 11. The instruction has no operand.
It is the dword-only flag-save instruction; `PUSHF` and `PUSHFD` are not
two widths in this edition. `PUSHFD` itself does not modify any flag.

**Flags Affected**

None.

**Exceptions**

`#PF` if the stack store cannot be completed. A fault leaves all
architectural state unchanged.
