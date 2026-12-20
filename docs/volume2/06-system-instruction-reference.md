# System Instruction Reference

This chapter defines the five system instruction families and the `BP`
debug instruction in Volume 2. All operands use the uniform tagged format of
Volume 1. These instructions do not modify EFLAGS. Opcodes `30H`–`35H` and
`E0H` extend the map without changing the 47 base integer opcodes
`00H`–`2FH`.

## BP — Breakpoint

| Opcode | Instruction | Description |
|:---|:---|:---|
| `E0` | `BP` | One-byte software breakpoint; vector 5 |

**Operation**

```text
IF predicate is false THEN
    perform no trap;
ELSE
    (* identical gate checks and trap state to INT with vector 5 *)
    IF gate[5].ENABLE = 0 OR CPL > gate[5].DPL
       OR gate[5].TARGET_CPL > CPL THEN
        raise #GP;
    FI;
    TRAP_EIP     ← EIP + length(BP instruction);
    CMS.RET_CPL  ← CPL;
    CMS.SAVED_GIE ← GIE;
    CMS.CPL      ← gate[5].TARGET_CPL;
    CMS.GIE      ← 0;
    TRAP_CAUSE   ← 5;
    DBG_STATUS   ← 0;
    EIP          ← INT_HANDLER(5);
FI;
```

**Description**

`BP` has no operands. It occupies one byte (`E0H`), or two bytes with a
predicate prefix. In normal execution it is the short form of `INT 5`:
software vector 5 with `TRAP_EIP` pointing to the next instruction and error
code zero. It uses gate 5 under the software `INT` rules (`ENABLE`, `DPL`,
`TARGET_CPL`), not the synchronous-exception rule. A failed gate check
raises `#GP`.

`CMS.DBG_EN` does not disable `BP`; it remains a software trap subject to
gate 5 even when hardware single-step and breakpoints are disabled. A false
predicate suppresses the trap. Delivery of `BP` writes zero to `DBG_STATUS`.
`BP` does not itself cause a single-step `#DB`.

**Flags Affected**

None.

**Exceptions**

`#GP` if the gate is disabled, the DPL check fails, or `TARGET_CPL > current
CPL`. `BP` performs no memory access. A false predicate suppresses the trap
and the gate check.

## LDCR — Load Control Register

| Opcode | Instruction | Description |
|:---|:---|:---|
| `30` | `LDCR crIndex,dst` | Read a control register into a GPR32 |

`crIndex` accepts only `imm32` or `reg32`. `dst` accepts only `reg32`.
Memory, byte, `EA`, and other operands are invalid. The source-first order
is register index first, destination GPR last.

**Operation**

```text
index ← CRIndex;                  (* snapshot before writing dst *)
value ← ReadControlRegister(index);
DST ← value;
```

**Description**

`LDCR` reads the selected 32-bit control register into `dst`. If the index
and destination are the same register, the old register value is used as
the index and the control-register value then replaces it. `CPUID0`–`CPUID31`,
the debug registers `28H`–`38H`, and the vector control registers `39H`–`41H`
are readable at any CPL. `VFP_CSR` and `VMASK` reads are available only when
`CMS.SIMD_EN=1`; when SIMD is disabled, an actual access raises `#VC`. All
other assigned control registers require CPL0.

An unassigned control-register index raises `#UD`; an assigned register
whose read privilege is not met raises `#GP`; a vector-control read when
`SIMD_EN=0` raises `#VC`. `LDCR` does not access memory and does not change
EFLAGS. A false predicate suppresses the access, including `#VC`.

An unassigned index encoded as `imm32` is a decode-time `#UD` and is not
suppressed by a false predicate. For a `reg32` index, the value is checked
when the instruction executes; a false predicate suppresses the
unassigned-index `#UD` and the read-privilege `#GP`.

**Flags Affected**

None.

**Exceptions**

`#UD` for an unsupported operand tag or unassigned control-register index;
`#GP` for insufficient privilege; `#VC` for an actual read of `VFP_CSR` or a
vector mask register while `SIMD_EN=0`. No data page fault is produced by
the instruction itself.

## STCR — Store Control Register

| Opcode | Instruction | Description |
|:---|:---|:---|
| `31` | `STCR src,crIndex` | Write a control register from a dword source |

`src` accepts only `imm32` or `reg32`. `crIndex` accepts only `imm32` or
`reg32`. Memory and byte operands are invalid. `src` is first and the
control-register index is last.

**Operation**

```text
value ← SRC;
index ← CRIndex;                  (* snapshot both before any write *)
WriteControlRegister(index, value);
```

**Description**

`STCR` writes the 32-bit source value to the selected control register.
If a register is both source and index, both old values are read before the
write. Assigned writable registers of the caller's privilege are updated;
reserved bits inside a writable control register read zero and ignore
writes unless the entry says otherwise. Writing an entirely read-only
register raises `#GP` before any state changes.

`CMS.CPL` is read-only; writing it has no effect. A write to `CMS` invalidates
the entire TLB only when the value of `PE` changes; a write that leaves `PE`
unchanged does not invalidate the TLB. Any write to `PT_BASE` invalidates the
entire TLB, as defined in [Memory Management](03-memory-management.md#memory-management).
Writing `TIMER_CTRL_STATUS` with `IRQ_ENABLE=1` and `VECTOR<16` raises
`#GP` and leaves the register unchanged.

`DBG_CTRL` (`28H`) and `DBG_ADDR0`–`DBG_ADDR14` (`29H`–`37H`) are writable at
all CPL. `DBG_STATUS` (`38H`) is read-only; a write raises `#GP`. The vector
control registers `VFP_CSR` and `VMASK0_LO`–`VMASK3_HI` (`39H`–`41H`) are
writable at all CPL when `SIMD_EN=1`; an actual write while disabled raises
`#VC`. All other assigned writable control registers require CPL0.

`STCR` does not access memory or change EFLAGS. A false predicate suppresses
the write and permission checks.

An unassigned index encoded as `imm32` is a decode-time `#UD` even under a
false predicate. For a `reg32` index, a false predicate suppresses the
unassigned-index `#UD` and write-privilege `#GP`.

**Flags Affected**

None.

**Exceptions**

`#UD` for an unsupported operand tag or unassigned control-register index;
`#GP` for insufficient privilege, a write to a read-only register, or an
invalid timer-control combination; `#VC` for an actual write of a vector
control register while `SIMD_EN=0`.

## INT — Software Interrupt

| Opcode | Instruction | Description |
|:---|:---|:---|
| `32` | `INT vector` | Invoke a configured interrupt gate |

`vector` uses the uniform readable source format. The vector number is the
low eight bits of the source value; upper bits are ignored. `INT` ignores
`GIE`, but the selected gate must be enabled and permit the current CPL.

**Operation**

```text
v ← SRC AND FFH;                  (* read source before the trap *)
IF v = 6 THEN raise #GP; FI;
IF gate[v].ENABLE = 0 OR CPL > gate[v].DPL
   OR gate[v].TARGET_CPL > CPL THEN
    raise #GP;                    (* original INT is the faulting instruction *)
FI;
(* deliver trap with vector v and error code 0 *)
TRAP_EIP ← EIP + length(INT instruction);
CMS.RET_CPL ← CPL;
CMS.SAVED_GIE ← GIE;
CMS.CPL ← gate[v].TARGET_CPL;
CMS.GIE ← 0;
TRAP_CAUSE ← v;
IF v = 5 THEN DBG_STATUS ← 0; FI;
EIP ← INT_HANDLER(v);
```

**Description**

`INT` is a software trap. Vectors 0–255 are representable by the low eight
bits except that vector 6 is forbidden: `INT 6` raises `#GP` and never enters
the vector-6 handler. An operating system may configure a gate at vectors
0–15 other than 6 for software invocation with a sufficient DPL. For the
usual user-callable kernel gate, set `DPL=3` and a compatible `TARGET_CPL`
such as 0.

The return `TRAP_EIP` is the instruction after `INT`; `TRAP_CAUSE` receives
vector `v` and error code zero. If `v=5`, `DBG_STATUS` is cleared to zero.
Software `INT 5` is not gated by `CMS.DBG_EN`. The instruction saves no
general register, stack pointer, or EFLAGS. It clears `GIE` after saving its
old value in `SAVED_GIE`. A memory source is read before the trap; a
page fault on that read is an ordinary precise exception. Invalid encoding
or unsupported source operands raise `#UD`. A failed gate check raises
`#GP` and does not partially enter the handler.

**Flags Affected**

None.

**Exceptions**

`#UD` for an unsupported operand encoding or invalid source width/role;
`#PF` if a memory vector source cannot be read; `#GP` if the vector is 6,
the gate is disabled, the DPL check fails, or `TARGET_CPL > current CPL`.
The #GP itself is delivered through gate 2; if that gate cannot be entered,
the processor enters fatal stop.

## IRET — Interrupt Return

| Opcode | Instruction | Description |
|:---|:---|:---|
| `33` | `IRET` | Return using TRAP_EIP, RET_CPL, and SAVED_GIE |

`IRET` has no operands. It does not pop a stack and does not restore general
registers, `rSP`, or EFLAGS.

**Operation**

```text
IF CMS.RET_CPL < CPL THEN raise #GP; FI;
EIP ← TRAP_EIP;
CPL ← CMS.RET_CPL;
GIE ← CMS.SAVED_GIE;
(* rSP, EFLAGS, GPRs, and all other control registers are unchanged *)
```

**Description**

`IRET` returns to the instruction saved in `TRAP_EIP` and the privilege
saved in `CMS.RET_CPL`. It restores the global interrupt-enable state from
`CMS.SAVED_GIE` and does not modify EFLAGS. The OS must restore EFLAGS,
`rSP`, and general registers itself before `IRET`.

`IRET` can never raise privilege: if the saved CPL would be more privileged
than the current CPL (numerically smaller), it raises `#GP`. Kernel software
can create a new user context by setting `TRAP_EIP`, `CMS.RET_CPL`, and
`CMS.SAVED_GIE` before `IRET`. `IRET` performs no gate lookup.

**Flags Affected**

None directly; it does not restore EFLAGS. Kernel software restores EFLAGS
with a `MOV` before `IRET` if needed.

**Exceptions**

`#GP` if `CMS.RET_CPL < current CPL`. A false predicate suppresses the
entire return.

## TLBINV — Invalidate TLB

| Opcode | Instruction | Description |
|:---|:---|:---|
| `34` | `TLBINV` | Invalidate all TLB entries |
| `35` | `TLBINV va` | Invalidate translations covering a virtual address |

The no-operand form invalidates all translations. In the second form, `va`
accepts only `imm32` or `reg32`; byte, memory, and other tag classes raise
`#UD`. Both forms are Kernel-only.

**Operation**

```text
(* opcode 34 *)
IF CPL ≠ 0 THEN raise #GP; FI;
InvalidateAllTLBEntries();

(* opcode 35 *)
IF CPL ≠ 0 THEN raise #GP; FI;
InvalidateTLBEntriesCovering(SRC);
```

**Description**

`TLBINV` removes cached translations so subsequent address translation sees
updated page tables. The address form invalidates every cached translation
covering the virtual address, including a cached 4 MB translation when one
covers that address. Any `STCR` to `PT_BASE`, or a write to `CMS` that changes
`PE`, already causes a full invalidation. A `CMS` write that leaves `PE`
unchanged does not.

`TLBINV` does not modify page tables, memory, or EFLAGS and cannot raise a
page fault by itself. A false predicate suppresses the invalidation and the
privilege check.

**Flags Affected**

None.

**Exceptions**

`#UD` for an unsupported operand of the address form; `#GP` if CPL is not 0.
