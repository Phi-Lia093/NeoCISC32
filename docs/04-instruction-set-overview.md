# Instruction Set Overview

The NeoCISC32 revision 0.2.0 base integer instruction set has **47
instruction families**. This chapter groups them by purpose. The
alphabetical reference in the next chapter is authoritative for encodings
and detailed results.

## Functional groups

| Group | Instructions | Operand widths |
|:---|:---|:---|
| Data movement | `MOV`, `MOVZX`, `MOVSX`, `LEA`, `BSWAP` | byte and dword as listed; `MOVZX` and `MOVSX` read a byte and write a dword |
| Flag transfer | `MOV` forms with `EFLAGS`, `CLF`, `STF`, `RVF` | dword |
| Stack | `PUSH`, `POP` | dword |
| Addition and subtraction | `ADD`, `ADC`, `SUB`, `SBB`, `CMP`, `INC`, `DEC`, `NEG` | byte and dword |
| Multiplication | `MUL`, `IMUL`, `MULH`, `IMULH` | dword only |
| Division and remainder | `DIV`, `REM`, `IDIV`, `IREM` | dword only |
| Logical | `AND`, `OR`, `XOR`, `NOT`, `TEST` | byte and dword |
| Shifts and rotates | `SHL` (alias `SAL`), `SHR`, `SAR`, `ROL`, `ROR` | byte and dword |
| Bit operations | `BT`, `BTS`, `BTR`, `BTC`, `BSF`, `BSR` | dword only |
| Control transfer | `JMP`, `CALL`, `RET` | dword addresses; `JMP` and `CALL` have relative and indirect forms |
| Atomic exchange | `CMPXCHG` | dword only |
| Miscellaneous | `NOP` | none |
| Conditional execution | one optional 8-bit predicate prefix | applies to any instruction |

The 47 families do not include condition-suffixed instructions. There is
no `Jcc`, `SETcc`, or `CMOVcc` family. A conditional branch is a predicated
`JMP`; a conditional move is a predicated `MOV`; every other instruction
can carry the same predicate prefix. The prefix is defined in
[Instruction Encoding](03-instruction-encoding.md#predicate-prefix).

## Width rules

Byte operations use the low-byte aliases `r0L` through `r31L`. Writing a
byte alias modifies only bits 7:0 of its register. There is no byte
operation that addresses the second, third, or fourth byte of a general
register.

Dword operations use the full registers `r0` through `r31`. Multiplication,
division, remainder, `CMPXCHG`, and all bit-test and bit-scan instructions
accept dword operands only in this edition. `MOVZX` and `MOVSX` have a byte
source and a dword destination. Flag-vector instructions use dword masks
and update defined bits of the independent EFLAGS register.

## Explicit operands and one implicit stack register

Shift and rotate counts are either an 8-bit immediate or an `rXL` register
operand. They are not implicitly supplied by any fixed register.

Multiplication and division use explicit two-address operands. The first
operand is the destination and one source; the second operand is the other
source. There is no fixed accumulator and no implicit high-half register.
`MULH` and `IMULH` return the high halves of the products; `DIV` and `IDIV`
return quotients, and `REM` and `IREM` return remainders.

`CMPXCHG` names three explicit registers: the destination is first, the
expected-value register is second, and the replacement-value register is
third. Its memory destination is always locked.

The only implicit general register is `r2`, also named `rSP`, which
`PUSH`, `POP`, `CALL`, and `RET` use as the stack pointer. `EIP` remains
implicit. Arithmetic instructions continue to update EFLAGS, and predicate
prefixes test it; EFLAGS is nevertheless an independent register.

## Predicate prefix in practice

A predicate prefix is one byte `1111cccc` and consumes no separate
instruction slot. `cccc` selects one of the sixteen conditions in
[Condition Codes](03-instruction-encoding.md#condition-codes). The
following examples use the documentation notation `PRED cc instruction`:

```text
CMP r5, r6
PRED E JMP target          ; conditional branch
PRED NE MOV r7, r8         ; conditional move
PRED L MOV r9, 0           ; conditional store of a constant
PRED E MOV r10, r11

MOV r12, 0
PRED G MOV r12, 1          ; materialize a boolean byte/dword
```

The predicate is evaluated before the instruction. If it is false, the
instruction is a no-op and cannot raise a data-dependent fault. If it is
true, the instruction executes with its ordinary semantics. There is no
predicated store variant separate from ordinary `MOV`/`PUSH`/`POP`.

## Removed instruction classes

Revision 0.2.0 contains no `CLC`, `STC`, `CMC`, `CLD`, `STD`, `PUSHAD`,
`POPAD`, `PUSHFD`, `POPFD`, `LEAVE`, `CDQ`, `RCL`, `RCR`, `LOOP`, `LOOPE`,
`LOOPNE`, `JECXZ`, or `XCHG`. It also contains no `MOVS`, `STOS`, `LODS`,
`SCAS`, `CMPS`, repeat prefix, string-control byte, `REP`, `REPE`, or
`REPNE` form. There are no BCD instructions and no bit string forms that
cross dword boundaries.

## Instruction timing

No latency, throughput, pipeline behavior, or serialization rule is
specified in this edition beyond the sequential consistency and locked
`CMPXCHG` rules. An implementation MUST produce the same architectural
state and exception behavior as the sequential operation definitions, but
may do so using any internal organization that preserves the memory model.
