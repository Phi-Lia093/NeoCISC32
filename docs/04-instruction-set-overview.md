# Instruction Set Overview

The NeoCISC32 revision 0.3.0 base integer instruction set has **47
instruction families**. Every explicit operand in this chapter uses the
uniform tagged format. The alphabetical reference in the next chapter is
authoritative for operand roles, widths, encodings, and results.

## Functional groups

| Group | Instructions | Operand widths and arity |
|:---|:---|:---|
| Binary arithmetic and logic | `ADD`, `ADC`, `SUB`, `SBB`, `AND`, `OR`, `XOR` | Byte or dword; non-destructive `src1,src2,dst` |
| Multiplication | `MUL`, `IMUL`, `MULH`, `IMULH` | Dword only; `src1,src2,dst` |
| Division and remainder | `DIV`, `REM`, `IDIV`, `IREM` | Dword only; `dividend,divisor,dst` |
| Shifts and rotates | `SHL` (alias `SAL`), `SHR`, `SAR`, `ROL`, `ROR` | Byte or dword data; `value,count,dst`; count is a width-neutral control value |
| Bit modification | `BTS`, `BTR`, `BTC` | Dword base and destination; `bitBase,bitIndex,dst`; index is a control value |
| Bit test (flags only) | `BT` | `bitBase,bitIndex`, no result destination |
| Bit scan | `BSF`, `BSR` | Dword only; `source,dst` |
| Data movement | `MOV`, `MOVSX`, `MOVZX` | `src,dst`; `MOV` accepts byte or dword; `MOVSX`/`MOVZX` read byte and write dword |
| Address calculation | `LEA` | `EA,dst`; destination is `reg32` |
| Unary operations | `BSWAP`, `INC`, `DEC`, `NEG`, `NOT` | `src,dst`; non-destructive; `BSWAP` is dword-only |
| Flag transfer and masks | `MOV` with `EFLAGS`, `CLF`, `STF`, `RVF` | Dword accesses |
| Stack | `PUSH`, `POP` | Dword; `r2/rSP` implicit |
| Control transfer | `JMP`, `CALL`, `RET` | Target or stack data; `RET` has no operand or `imm32` |
| Atomic exchange | `CMPXCHG` | Dword only; `rExpected,newSrc,dst` |
| Miscellaneous | `NOP` | No operands |
| Conditional execution | one optional 8-bit predicate prefix | Applies to any instruction |

The 47 families contain **23 three-operand data-processing families**:
`ADD`, `ADC`, `SUB`, `SBB`, `AND`, `OR`, `XOR`, `MUL`, `IMUL`, `MULH`,
`IMULH`, `DIV`, `REM`, `IDIV`, `IREM`, `SHL`/`SAL`, `SHR`, `SAR`, `ROL`,
`ROR`, `BTS`, `BTR`, and `BTC`. `CMPXCHG` is a dedicated three-operand
instruction with read-write `rExpected`. There are no old two-operand forms
of the 23 converted families.

There are no condition-suffixed instructions. `CMP`, `TEST`, and `BT`
produce flags without a normal result destination. `BSF` and `BSR` keep
their non-destructive two-operand form. `BSWAP`, `INC`, `DEC`, `NEG`, and
`NOT` use non-destructive two-operand `src,dst` forms.

## Width rules

Byte operations use `reg8`/`mem8`/`imm8` operands and write a byte register
or byte memory destination. The byte registers are the low-byte aliases
`r0L`–`r31L`; a write to a byte alias changes only bits 7:0.

Dword operations use `reg32`, `mem32`, and `imm32` operands. An `imm8`
source is also permitted as a sign-extended short dword scalar when the
schema allows an immediate source. In a byte operation, `imm8` is an
eight-bit value and `imm32` is invalid.

The dword-only families are `MUL`, `IMUL`, `MULH`, `IMULH`, `DIV`, `REM`,
`IDIV`, `IREM`, `BT`, `BTS`, `BTR`, `BTC`, `BSF`, `BSR`, `BSWAP`,
`CMPXCHG`, `PUSH`, `POP`, `CALL`, `JMP`, `LEA`, `CLF`, `STF`, `RVF`, and
`RET imm32`. A `reg8` or `mem8` data operand on these schemas raises `#UD`, even
when a predicate prefix would be false. `MOVSX` and `MOVZX` are the fixed
byte-source/dword-destination exceptions.

## Source-first operands and explicit in-place operations

Every instruction that produces a result uses destination-last order:

```text
ADD src1,src2,dst
SHL value,count,dst
BTS bitBase,bitIndex,dst
CMPXCHG rExpected,newSrc,dst
MOV src,dst
```

To perform an in-place operation, repeat the destination as a source:

```text
ADD r5,r6,r5
SHL r5,r6,r5
BTS r5,r6,r5
ADD [EA],rS,[EA]           ; explicit in-place memory operation
```

The repeated memory address still occupies two memory operand slots. It is
two accesses: a source read and a later destination write. Ordinary
multi-memory instructions are not atomic.

## Memory operands

Every memory operand uses the same `mem8` or `mem32` tag and the same 16-bit
address descriptor. Base and index presence are independent bits, so all 32
registers can be a base or an index. There is no no-index sentinel and no
unavailable register.

An instruction may have at most **two explicit memory operand slots**:

```text
ADD [memA],[memB],rD       ; permitted: two source slots
ADD [memA],rS,[memA]       ; permitted: source and destination slots
ADD [memA],[memB],[memC]   ; forbidden: #UD
```

`LEA`'s address expression is not a memory access. Implicit stack accesses
are not explicit operand slots; `PUSH [mem]`, `POP [mem]`, and `CALL [mem]`
are permitted stack forms.

## Predicate prefix in practice

A predicate prefix is one byte `1111cccc` and precedes any instruction.
`cccc` selects one of the sixteen conditions in
[Condition Codes](03-instruction-encoding.md#condition-codes). The
documentation notation remains `PRED cc instruction`.

```text
CMP r5,r6
PRED E JMP target          ; conditional branch
PRED NE MOV r8,r9          ; r9 ← r8 if ZF = 0
PRED L MOV 0,r9            ; r9 ← 0 if signed less
MOV 0,r12
PRED G MOV 1,r12           ; materialize a boolean byte/dword
```

The predicate is evaluated from the EFLAGS value before the instruction. If
false, the instruction is a NOP and cannot raise a data-dependent fault. If
true, it executes with its ordinary semantics. The prefix is counted in the
instruction length and in relative target calculations.

## Removed instruction classes

Revision 0.3.0 contains no `CLC`, `STC`, `CMC`, `CLD`, `STD`, `PUSHAD`,
`POPAD`, `PUSHFD`, `POPFD`, `LEAVE`, `CDQ`, `RCL`, `RCR`, `LOOP`, `LOOPE`,
`LOOPNE`, `JECXZ`, or `XCHG`. It also contains no `MOVS`, `STOS`, `LODS`,
`SCAS`, `CMPS`, repeat prefix, string-control byte, `REP`, `REPE`, or
`REPNE` form. There are no BCD instructions and no bit-string forms that
cross dword boundaries.

It also contains no RX byte, ModR/M byte, SIB byte, R3 byte, direction bit,
or old v0.2 instruction encoding. There is no two-operand form for any of
the 23 three-operand families and no single-operand in-place form for the
unary operations.

## Instruction timing

No latency, throughput, pipeline behavior, or serialization rule is
specified in this edition beyond the sequential consistency and locked
`CMPXCHG` rules. An implementation MUST produce the same architectural
state and exception behavior as the sequential operation definitions, but
may do so using any internal organization that preserves the memory model.
