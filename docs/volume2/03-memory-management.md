# Memory Management

## Addressing mode

`CMS.PE` is the paging enable bit. When `PE=0`, instruction fetch and data
accesses use 32-bit physical addresses directly. When `PE=1`, every
instruction fetch and data access uses the two-level paging translation
defined here.

The root physical base is `PT_BASE` at control-register index `27H`. `PT_BASE`
bits 31:12 are the 4 KB-aligned root-table physical base; bits 11:0 are
reserved, read zero, and ignore writes.

Any `STCR` to `CMS` (including a write that leaves `PE` unchanged) or to
`PT_BASE` invalidates the entire TLB.

## Two-level translation

A 32-bit virtual address is partitioned as:

```text
31          22 21          12 11           0
      10-bit PDE       10-bit PTE      12-bit offset
```

- `PT_BASE` points to the first-level page directory, 4 KB aligned;
- each page directory has 1024 4-byte PDEs;
- a non-large PDE points to a 4 KB-aligned second-level page table with 1024
  4-byte PTEs;
- a PTE addresses a 4 KB physical page;
- a large PDE with `PS=1` maps a 4 MB physical region directly.

Page-table walks use physical addresses and are not themselves subject to
ordinary page R/W/X/U checks. The 32-bit physical base fields are:

- non-large PDE or PTE: bits 31:12 contain the next-level table or page
  physical base;
- large PDE (`PS=1`): bits 31:22 contain the 4 MB physical base; bits 21:12
  MUST be zero.

## PDE and PTE format

Every entry uses the following low-bit format. The same V/R/W/X/U/A/D bits
apply to PDE and PTE; `PS` is a PDE-only bit.

| Bit | Name | Meaning |
|:---:|:---|:---|
| 0 | `V` | Entry is valid |
| 1 | `R` | Readable |
| 2 | `W` | Writable |
| 3 | `X` | Executable |
| 4 | `U` | Accessible from CPL 3; `0` is supervisor-only |
| 5 | `A` | Accessed; set by hardware |
| 6 | `D` | Dirty; set by hardware on a write |
| 7 | `PS` | PDE only: 1 = 4 MB large page. Must be zero in a PTE |
| 11:8 | Software | Ignored by hardware; available to the OS |
| 31:12 | Physical | Next-level table or 4 KB page base; large-page base uses 31:22 |

For a non-large PDE, bits 31:12 name the second-level table. For a large
PDE, bits 31:22 name the 4 MB page and bits 21:12 must be zero.

Every other bit not listed above is reserved for its entry class and MUST
be zero; a nonzero reserved field on a present table entry causes `#PF`
with the RSVD error indication.

Setting `PS=1` in a PTE is malformed and raises `#PF` with `P=0` and
`RSVD=1`. The same `P=0`, `RSVD=1` reporting applies to a present entry with
any other reserved field set. `P=1` denotes a permission violation on an
otherwise valid translation; a non-present entry also reports `P=0`.

## Permission checks

For a 4 KB mapping, effective permissions are the bitwise AND of the PDE
and PTE values:

```text
R_eff = PDE.R AND PTE.R
W_eff = PDE.W AND PTE.W
X_eff = PDE.X AND PTE.X
U_eff = PDE.U AND PTE.U
```

For a 4 MB mapping, the single large PDE supplies R/W/X/U.

- A data read requires `R_eff=1`.
- A data write requires `W_eff=1`.
- An instruction fetch requires `X_eff=1`.
- A data access or fetch at CPL 3 additionally requires `U_eff=1`.
- Accesses at CPL 0–2 treat the `U` bit as irrelevant.
- `R`, `W`, and `X` are independent. A write-only page (`W=1, R=0`) is a
  legitimate page; a write does not implicitly require `R`.
- An access fails with `#PF` when a required `V` is zero, a permission check
  fails, a reserved field is nonzero, or a large-page alignment is invalid.

There are no accessed/dirty software-enable controls. Hardware sets the leaf
`A` bit on a successful translation and sets leaf `D` on a successful write.
Page-table updates by the hardware bypass ordinary data-page write
permission. These A/D updates are page-walk metadata and are **not** rolled
back by a later exception: a faulting instruction may leave A and/or D set in
entries it translated before the fault, even though its general-register,
EFLAGS, and data-memory changes are suppressed. A false predicate performs
no translation and therefore sets no A/D bits.

## TLB and invalidation

A TLB may cache any translations, including 4 MB translations. Page-table
changes made through ordinary stores are not automatically observed by the
TLB. Before relying on an updated mapping, software MUST execute an
invalidation:

```text
TLBINV          ; invalidate all TLB entries
TLBINV va       ; invalidate entries covering virtual address va
```

Both forms are Kernel-only and leave EFLAGS unchanged. The source `va` of
the second form is `imm32` or `reg32`; other tag classes raise `#UD`.

The following events invalidate the entire TLB automatically:

- writing `PT_BASE`;
- any `STCR` to `CMS` (including one that leaves `PE` unchanged);
- a successful `TLBINV` with no operand.

There is no ASID or process-context identifier in this revision. Context
switches by changing `PT_BASE` therefore invalidate all translations.

## Page-fault reporting

A failing instruction fetch or data access raises `#PF`, vector 3. On
delivery of that exception:

- `TRAP_EIP` receives the faulting instruction address (including a prefix);
- `TRAP_CAUSE[7:0]` is 3;
- `TRAP_CAUSE[31:8]` contains the page-fault error bits:

| `TRAP_CAUSE` bit | Name | Meaning |
|:---:|:---|:---|
| 8 | P | 0 = not present/invalid; 1 = protection violation |
| 9 | W | 1 = write access; 0 = read or fetch |
| 10 | U | 1 = CPL 3 access |
| 11 | X | 1 = instruction fetch |
| 12 | RSVD | 1 = reserved-bit or malformed-entry violation |

- `PF_ADDR` receives the faulting virtual address.
- The exception is a fault. An operating system that repairs the mapping and
  returns with `IRET` retries the faulting instruction.
- If a handler chooses to skip the instruction, Kernel software can write
  `TRAP_EIP`; hardware does not change it automatically.

For a true-predicate memory-destination `CMPXCHG`, the destination dword must
be writable regardless of whether the comparison succeeds. A read-only
destination therefore raises `#PF` on either outcome. Natural-alignment
failure for that instruction remains `#GP` and is checked before paging, as
defined in Volume 1 and Appendix C.

A trap or interrupt does not switch `PT_BASE`. The handler and entry scratch
must be mapped with the appropriate supervisor/execute permissions in the
current address space. If a handler cannot be fetched because its page is
not present or executable, the resulting `#PF` is delivered through vector
3; if vector 3 itself cannot be entered, the processor enters fatal stop.

## Paging state and initialization

To enable paging, Kernel software:

1. creates a 4 KB-aligned root table and initial lower-level tables/large
   descriptors in physical memory;
2. writes the root physical base to `PT_BASE`;
3. builds kernel mappings needed by the entry code and handlers, including
   the target privilege levels;
4. writes `CMS` with `PE=1` (and the desired GIE/other fields).

The `STCR` that sets `PE` takes effect for instructions after that instruction;
it invalidates the TLB. A fault while fetching the next instruction is a
normal `#PF`. Disabling paging likewise takes effect for the next instruction
and invalidates the TLB.
