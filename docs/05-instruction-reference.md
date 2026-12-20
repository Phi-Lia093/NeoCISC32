# Instruction Set Reference

This chapter is the alphabetical dictionary of the 47 base integer
instruction families. Each entry follows the sequence described in
[How to Read the Instruction Reference](03-instruction-encoding.md#how-to-read-the-instruction-reference).

There are no `Jcc`, `SETcc`, or `CMOVcc` entries. Conditional execution is
provided by the optional predicate prefix defined in
[Predicate Prefix](03-instruction-encoding.md#predicate-prefix):
`PRED cc instruction` means that the prefix byte `F0H + cc` precedes the
listed instruction. The prefix may apply to every instruction in this
chapter, including stack, copy, flag, and atomic instructions. It is not
shown in individual opcode tables.

Unless an entry says otherwise, an instruction form with a ModR/M operand
also has the mandatory RX extension byte immediately after its opcode; RX
is omitted from the tables. Only `CMPXCHG` additionally has the R3 byte.
Instructions with immediate-only or relative-only forms have no RX.

Unless an entry says otherwise, a register-only form has no data-memory
exception, and a form containing `r/m` or `m` can raise `#PF` on a memory
operand. Every entry can raise `#UD` for a reserved or illegal encoding.
`CMPXCHG` memory forms can also raise `#GP` when not naturally aligned.
The exception section of each entry states these conditions compactly.

All arithmetic in `Operation` sections is modulo the operand width unless
the text says otherwise. The shared flag equations are given in
[Flag-Setting Rules](appendix-a-flag-rules.md#flag-setting-rules). In the
operation algorithms, `EA(operand)` denotes effective-address computation
without a memory access, and `[address]` denotes a data access at that
virtual address. `EFLAGS` is the independent flags register; the other
registers are `r0`–`r31`.
