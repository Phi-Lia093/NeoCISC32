# Instruction Set Overview

The NeoCISC32 base integer instruction set has 65 instruction families.
This chapter summarizes them by function and defines the behavior shared
by the string instructions. The alphabetical reference in the next chapter
is authoritative for encodings and detailed results.

## Functional groups

| Group | Instructions | Operand widths |
|:---|:---|:---|
| Data movement | `MOV`, `MOVZX`, `MOVSX`, `LEA`, `XCHG`, `BSWAP` | byte/dword as listed; `MOVZX` and `MOVSX` read a byte and write a dword |
| Stack | `PUSH`, `POP`, `PUSHAD`, `POPAD`, `PUSHFD`, `POPFD`, `LEAVE` | dword |
| Signed-extension helper | `CDQ` | dword |
| Addition and subtraction | `ADD`, `ADC`, `SUB`, `SBB`, `CMP`, `INC`, `DEC`, `NEG` | byte and dword |
| Multiplication and division | `MUL`, `IMUL`, `DIV`, `IDIV` | dword only |
| Logical | `AND`, `OR`, `XOR`, `NOT`, `TEST` | byte and dword |
| Shifts and rotates | `SHL` (alias `SAL`), `SHR`, `SAR`, `ROL`, `ROR`, `RCL`, `RCR` | byte and dword |
| Bit operations | `BT`, `BTS`, `BTR`, `BTC`, `BSF`, `BSR` | dword only |
| Conditional operations | `Jcc`, `SETcc`, `CMOVcc` | `Jcc` uses a 32-bit target displacement; `CMOVcc` is dword; `SETcc` is byte |
| Unconditional control transfer | `JMP`, `CALL`, `RET` | dword addresses; `CALL`/`JMP` have relative and indirect forms |
| Loop control | `LOOP`, `LOOPE`, `LOOPNE`, `JECXZ` | dword `ECX`; `rel32` targets |
| String operations | `MOVS`, `STOS`, `LODS`, `SCAS`, `CMPS` | byte and dword |
| Flag control | `CLC`, `STC`, `CMC`, `CLD`, `STD` | one-bit flag operations |
| Miscellaneous | `NOP` | none |

The `cc` in `Jcc`, `SETcc`, and `CMOVcc` is any of the sixteen condition
codes in [Condition Codes](03-instruction-encoding.md#condition-codes). The aliases in that table
do not create additional opcodes.

## Width rules

Byte operations use only the low-byte aliases `AL`, `CL`, `DL`, `BL`,
`SPL`, `BPL`, `SIL`, and `DIL`. Writing a byte alias modifies only bits
7:0 of its dword register. There is no byte operation that addresses the
second byte of a general register.

Dword operations use the full general registers. The four one-operand
multiplication and division instructions and all bit-test and bit-scan
instructions accept dword operands only in this edition. `MOVZX` and
`MOVSX` have a byte source and a dword destination. `SETcc` writes a byte.

The `B` and `D` suffixes of the string mnemonics select byte and dword
width. `MOVSB` and `MOVSD` are separate instructions; they are not
assembler size overrides for a single polymorphic opcode. The same rule
applies to `STOS`, `LODS`, `SCAS`, and `CMPS`.

## String Operations

Every string instruction reads or writes memory only through the implicit
address registers. There is no ModR/M operand. `ESI` is the source index
for `MOVS`, `LODS`, and `CMPS`; `EDI` is the destination or scan index
for `MOVS`, `STOS`, `SCAS`, and `CMPS`. Both are ordinary 32-bit general
registers and may also be used by other instructions.

Let `W` be 1 for a byte string operation and 4 for a dword operation.
Before each iteration, define:

```text
delta = +W  when DF = 0
delta = −W  when DF = 1
```

One *primitive iteration* performs the operation selected by the string
opcode and then adds `delta` modulo 2^32 to each index register named
below:

| Mnemonic | Primitive action | Index registers updated |
|:---|:---|:---|
| `MOVSB`, `MOVSD` | `[EDI] ← [ESI]` | `ESI` and `EDI` |
| `STOSB`, `STOSD` | `[EDI] ← AL` or `[EDI] ← EAX` | `EDI` |
| `LODSB`, `LODSD` | `AL ← [ESI]` or `EAX ← [ESI]` | `ESI` |
| `SCASB`, `SCASD` | set flags from `AL − [EDI]` or `EAX − [EDI]` | `EDI` |
| `CMPSB`, `CMPSD` | set flags from `[ESI] − [EDI]` | `ESI` and `EDI` |

The subtraction in `SCAS` and `CMPS` is significant. `CMPS` computes
source memory minus destination memory, `[ESI] − [EDI]`. `SCAS` computes
accumulator minus scanned memory, `AL − [EDI]` or `EAX − [EDI]`. In both
cases the subtraction uses the ordinary subtraction flag rules in
[Flag-Setting Rules](appendix-a-flag-rules.md#flag-setting-rules), and the result is discarded.
`SCAS` and `CMPS` leave the accumulator and memory unchanged.

When there is no repeat mode, exactly one primitive iteration is
executed. A repeat mode uses `ECX` as a 32-bit down-counter. Before each
possible iteration, if `ECX = 0`, the instruction performs no memory
access, changes no flags, and leaves the index registers unchanged.
Otherwise it performs a primitive iteration, decrements `ECX` by one
modulo 2^32, and then decides whether to continue:

| Mode | Instructions accepted | Continue after an iteration when |
|:---|:---|:---|
| none | all string operations | never; exactly one iteration |
| `REP` | `MOVS`, `STOS`, `LODS` | `ECX ≠ 0` |
| `REP` | `SCAS`, `CMPS` | `ECX ≠ 0` AND `ZF = 1` (same as `REPE`) |
| `REPE`/`REPZ` | `SCAS`, `CMPS` | `ECX ≠ 0` AND `ZF = 1` |
| `REPNE`/`REPNZ` | `SCAS`, `CMPS` | `ECX ≠ 0` AND `ZF = 0` |

Equivalently, in `REPE` mode a zero `ZF` after an iteration stops the
instruction; in `REPNE` mode a one `ZF` stops it. The stopping comparison
is always made after `ECX` has been decremented. For the unconditional
modes, only reaching `ECX = 0` stops the repetition.

`REPE` and `REPZ` are aliases, as are `REPNE` and `REPNZ`. The `REP`
spelling with `SCAS` or `CMPS` has the same architectural behavior as
`REPE`. `REPE` and `REPNE` encodings are invalid with `MOVS`, `STOS`, or
`LODS` and raise `#UD`.

### Restart behavior

A repeated string instruction is interruptible between primitive
iterations. If an iteration raises `#PF`, every earlier iteration is
complete and observable: its memory store, index updates, `ECX`
decrements, and comparison flags have committed. The faulting iteration
has no partial effect on architectural registers, flags, or memory. The
saved `EIP` identifies the string instruction itself.

After the fault is resolved, retrying the same instruction resumes from
the current `ECX`, `ESI`, `EDI`, and comparison flags. This naturally
continues with the next element. For `REPE` or `REPNE`, the preserved
`ZF` is the result of the last completed comparison; if no iteration
completed, it is the value from before the instruction. A non-repeated
string instruction that faults has no partial architectural effect,
consistent with the non-string fault rule.

When a repeated store instruction completes normally with `ECX = 0`,
`ECX` is zero. When a comparison repeat terminates because its zero-flag
condition became false, `ECX` holds the number of iterations remaining
after the terminating comparison. The terminating iteration's comparison
is included in the flags and index updates.

Software is responsible for initializing `ECX`, `ESI`, `EDI`, and `DF`
before using a string operation with repeats. The instruction does not
save them and does not restore them after completion. Source/destination
overlap is not resolved automatically: a forward `MOVS` can overwrite
unread source elements when the ranges overlap in the unsafe direction.
Software selects the direction with `DF` when overlap is possible.

## Instruction timing

No latency, throughput, pipeline behavior, or serialization rule is
specified in this edition. An implementation MUST produce the same
architectural state and exception behavior as the sequential operation
definitions, but may do so using any internal organization.
