# Instruction Set Reference

This chapter is the alphabetical dictionary of the base integer
instruction set. Each entry has the standard sequence described in
[How to Read the Instruction Reference](03-instruction-encoding.md#how-to-read-the-instruction-reference).
Mnemonics appear in alphabetical order; `cc` families are entered under
their family name. The byte and dword string forms share one entry per
family because they differ only in width, opcode row, and implicit
operand size.

Unless an entry says otherwise, a register-only form has no data-memory
exception, and a form containing `r/m` or `m` can raise `#PF` on any
memory operand. Every entry can raise `#UD` for a reserved or illegal
encoding as described in [Instruction Encoding](03-instruction-encoding.md#instruction-encoding).
The exception section of each entry states these conditions compactly.

All arithmetic in `Operation` sections is modulo the operand width unless
the text says otherwise. The shared flag equations are given in
[Flag-Setting Rules](appendix-a-flag-rules.md#flag-setting-rules). In the operation algorithms,
`EA(operand)` denotes effective-address computation without a memory
access, and `[address]` denotes a data access at that virtual address.
