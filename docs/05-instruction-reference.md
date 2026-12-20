# Instruction Set Reference

This chapter is the alphabetical dictionary of the 47 base integer
instruction families. Each entry follows the sequence described in
[How to Read the Instruction Reference](03-instruction-encoding.md#how-to-read-the-instruction-reference).

There are no `Jcc`, `SETcc`, or `CMOVcc` entries. Conditional execution is
provided by the optional predicate prefix defined in
[Predicate Prefix](03-instruction-encoding.md#predicate-prefix):
`PRED cc instruction` means that the prefix byte `F0H + cc` precedes the
listed instruction.

All explicit operands use the uniform operand tags of
[Instruction Encoding](03-instruction-encoding.md#instruction-encoding).
There are no RX, ModR/M, SIB, or R3 bytes. The operand order is source-first:

```text
OP src1,src2,dst
OP src,dst
```

The destination is last. A destination repeated as a source is an explicit
in-place operand, not a special alias. `CMPXCHG` is the sole read-write
named operand: `rExpected` is updated on comparison failure. `CMP`, `TEST`,
and `BT` have no result destination.

At most two explicit memory operand slots are permitted. A third memory
operand raises `#UD`. A repeated memory address counts as two slots.
Ordinary multi-memory instructions are not atomic. Only a memory-destination
`CMPXCHG` is locked. Width legality and operand examples are defined in
[Instruction Encoding](03-instruction-encoding.md#instruction-encoding); the
entries below state the width-specific rules for each family.

Every entry can raise `#UD` for an illegal encoding, invalid width, invalid
operand role, or too many memory operands. A form with a memory operand can
raise `#PF`; the locked memory `CMPXCHG` can raise `#GP`; divide and
remainder forms can raise `#DE`. The shared flag equations are in
[Flag-Setting Rules](appendix-a-flag-rules.md#flag-setting-rules).

In operation algorithms, `EA(operand)` denotes effective-address computation
without a memory access, and `[address]` denotes a data access at that
virtual address. `EFLAGS` is the independent flags register; the general
registers are `r0`–`r31`.
