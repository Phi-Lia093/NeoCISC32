# Appendix A — Flag-Setting Rules {#flag-setting-rules}

This appendix defines the flag calculations referenced by the instruction
entries. All results are architectural. No flag output is undefined; an entry
that says a flag is unchanged means that it retains its previous value.

## Register and mask

`EFLAGS` is an independent 32-bit register. Its defined bits are:

| Bit | Flag |
|:---:|:---|
| 0 | `CF` |
| 1 | `PF` |
| 2 | `ZF` |
| 3 | `SF` |
| 4 | `OF` |

All other bits are reserved, read as zero, and ignore writes. The mask of
defined flags is:

```text
DEFINED_FLAGS_MASK = 0000001FH
```

`CLF mask`, `STF mask`, and `RVF mask` apply only `mask AND
DEFINED_FLAGS_MASK`:

```text
CLF:  EFLAGS ← EFLAGS AND NOT (mask AND 0000001FH)
STF:  EFLAGS ← EFLAGS OR       (mask AND 0000001FH)
RVF:  EFLAGS ← EFLAGS XOR      (mask AND 0000001FH)
```

`MOV src, EFLAGS` (source-first syntax) replaces EFLAGS with
`source AND 0000001FH` and performs no automatic flag update. The source is
a dword register, memory, or immediate. `MOV EFLAGS, dst` copies the
defined bits to a dword register or memory and zero-extends them to 32 bits.

## Notation and common predicates

Let `N` be the operand width in bits, either 8 or 32, and let
`M = 2^N`. Treat `&` as bitwise AND, `|` as OR, and `^` as XOR.

```text
LowByte(x)        = x AND FFH
SignBit(x)        = Bit(x, N−1)
SignedN(x)        = x interpreted as an N-bit two's-complement integer
Signed8(x)        = x AND FFH, interpreted as an 8-bit two's-complement integer
Signed32(x)       = x, interpreted as a 32-bit two's-complement integer
Signed64(x)       = x interpreted as a 64-bit two's-complement integer
Widen32to64(s)    = sign-extend a signed 32-bit integer s to a signed 64-bit integer
EvenParity(b)     = 1 if the number of one bits in b is even, otherwise 0
```

The operation blocks also use these helper functions:

- `Bit(x, i)` returns bit `i` of `x`, with bit 0 the least significant bit.
  `MostSignificantBit(x)` is `Bit(x, N−1)`, and
  `LeastSignificantBit(x)` is `Bit(x, 0)`.
- `Width` is `N`; `WidthMask` is `2^N − 1`.
- `Low32(x)`, `High32(x)`, and `Low64(x)` select bits 31:0, 63:32, and
  63:0 of a wider intermediate value. `ZeroExtend32(x)` and `ZeroExtend64(x)`
  zero-pad a value to 32 or 64 bits.
- `SignExtensionOf(bit)` produces a 32-bit value all of whose bits equal
  `bit`. `SignExtend8(x)` and `SignExtend32(x)` are defined in
  [Instruction Encoding](03-instruction-encoding.md#instruction-encoding).
- `CountSource` is the source operand of a shift or rotate. It may be any
  legal readable value mode; its low five bits are used with `AND 31`.
- `Read32(address)` and `Write32(address, value)` read or write the dword
  at a virtual address. `memW[address]` denotes a byte or dword of width
  `W` at that address.

`PF` is always `EvenParity(LowByte(result))`. The sign flag `SF` is always
`Bit(result, N−1)` for an N-bit result. The zero flag `ZF` is always
`(result = 0)` for an N-bit result.

## Addition flags

`ADD_FLAGS(a, b, cin)` is used by `ADD`, `ADC`, and, with a modified carry
rule, by `INC`. It returns:

```text
full   = a + b + cin;             (* ordinary nonnegative integer sum *)
result = full MOD M;              (* N-bit result stored in DST *)
CF     = 1 if full ≥ M else 0;
OF     = 1 if SignedN(a) + SignedN(b) + cin
             < −2^(N−1) OR > 2^(N−1)−1 else 0;
PF     = EvenParity(LowByte(result));
ZF     = (result = 0);
SF     = SignBit(result);
```

`SignedN(x)` interprets the N-bit bit pattern as a two's-complement
integer. `cin` is zero for `ADD`; it is the old `CF` for `ADC`. For `INC`,
the input is `ADD_FLAGS(SRC, 1, 0)` and `CF` is left unchanged instead of
being assigned from `full`. There is no auxiliary carry flag `AF` and no
half-carry calculation.

Examples: adding `7FH` and `01H` in a byte produces `80H`, sets `CF = 0`,
sets `OF = 1` (127 + 1 overflows signed 8-bit), clears `ZF`, and sets
`SF = 1`. Adding `FFH` and `01H` produces `00H`, sets `CF = 1`, `ZF = 1`,
`PF = 1`, and `OF = 0`.

## Subtraction flags

`SUB_FLAGS(a, b, bin)` is used by `SUB`, `SBB`, `CMP`, and, with `bin = 0`,
by `DEC` and `NEG`. It returns:

```text
full   = a − b − bin;             (* ordinary integer difference *)
result = full MOD M;              (* N-bit result stored only when a destination exists *)
CF     = 1 if a < b + bin else 0; (* unsigned comparison *)
OF     = 1 if SignedN(a) − SignedN(b) − bin
             < −2^(N−1) OR > 2^(N−1)−1 else 0;
PF     = EvenParity(LowByte(result));
ZF     = (result = 0);
SF     = SignBit(result);
```

`bin` is zero for `SUB`, `CMP`, `DEC`, and `NEG`; it is the old `CF` for
`SBB`. `CMP` discards `result` but assigns all other outputs. For `DEC`,
the input is `SUB_FLAGS(SRC, 1, 0)` and `CF` is not assigned. For `NEG`,
the input is `SUB_FLAGS(0, SRC, 0)`, so `CF` is one exactly when the
original operand is nonzero and `OF` is one exactly when negation produces
the most negative value of the width.

`CF` is the unsigned borrow out of the operation. The signed overflow
condition is the range condition shown above. There is no `AF` output.

## Logical flags

For `AND`, `OR`, `XOR`, and `TEST`:

```text
result = SRC1 AND SRC2;           (* or OR/XOR; TEST uses AND *)
CF = 0;  OF = 0;
PF = EvenParity(LowByte(result));
ZF = (result = 0);
SF = SignBit(result);
```

`TEST` computes the same values from its AND result and writes no result
to a register or memory. Logical instructions clear `CF` and `OF`; no
auxiliary carry flag exists.

## Multiplication flags

The arithmetic and flag result depends on the instruction and whether it
returns the low or high half of the 64-bit product.

| Form | Status flags |
|:---|:---|
| `MUL src1,src2,dst` | `CF = OF = (High32(full product) ≠ 0)`; `PF`, `ZF`, and `SF` from the low dword result |
| `IMUL` low-dword forms | `CF = OF = 1` if the full signed product is not the sign extension of the low dword result, else 0; `PF`, `ZF`, and `SF` from the low dword result |
| `MULH src1,src2,dst` | `CF = 0`, `OF = 0`; `PF`, `ZF`, and `SF` from the high dword result |
| `IMULH src1,src2,dst` | `CF = 0`, `OF = 0`; `PF`, `ZF`, and `SF` from the high dword result |

The low-half instructions compute the full 64-bit product internally for
their overflow flags and return the low dword. The high-half instructions
return the high dword and have no additional overflow signal. Each product
uses its two explicit operands; there is no accumulator or high-half
register.

## Division and remainder flags

On a successful `DIV`, `REM`, `IDIV`, or `IREM`, all five condition flags
are cleared:

```text
CF = 0;  PF = 0;  ZF = 0;  SF = 0;  OF = 0;
```

On `#DE`, no flag changes because the instruction has no completed result.

- `DIV` raises `#DE` when the divisor is zero. Its unsigned 32-bit
  quotient always fits in a dword.
- `REM` raises `#DE` when the divisor is zero.
- `IDIV` raises `#DE` when the divisor is zero or the signed quotient lies
  outside `[−2^31, 2^31−1]`.
- `IREM` raises `#DE` when the divisor is zero. It does not raise a
  quotient-overflow exception; `INT_MIN IREM −1` returns remainder zero.

## Shift and rotate flags

The shift and rotate count source is a width-neutral control operand: a
register, memory operand, or immediate of any legal value width. The value
is always reduced to its low five bits: `count = CountSource AND 31`. If
`count = 0`, the destination is unchanged and no flag is changed.

For `SHL`/`SAL`, `SHR`, and `SAR` with nonzero count:

- `CF` is the last bit shifted out at the appropriate end. The iterative
  operation in the entry defines counts larger than the width as well.
- `PF`, `ZF`, and `SF` describe the final result (`SHR` always has `SF = 0`;
  `SAR` has `SF` equal to the original sign).
- `OF` is defined for every count: for count one, `SHL` uses
  `MSB(result) XOR CF`, `SHR` uses the original `MSB`, and `SAR` uses zero.
  For any larger nonzero count, `OF` is zero.

For `ROL` and `ROR` with nonzero count:

- `CF` is the final bit rotated out of the source value or its rotated result.
- `OF` is defined for every count: for count one it is the single-bit
  rotate rule in the entry; for any larger nonzero count it is zero.
- `PF`, `ZF`, and `SF` are never changed by a rotate.

There is no `AF` update and no rotate-through-carry instruction. The count
source is read before the destination is written, so a count register may
alias the destination.

## Bit-test and bit-scan flags

For `BT`, `BTS`, `BTR`, and `BTC`:

- `CF` receives the selected old bit.
- `OF`, `SF`, and `PF` are cleared.
- `ZF` is unchanged.

For `BSF` and `BSR`:

- `ZF = 1` and the destination is unchanged when the source is zero.
- `ZF = 0` and the destination receives the bit index when the source is
  nonzero.
- `CF`, `PF`, and `SF` are unchanged.
- A memory destination is not written when the source is zero.

## `CMPXCHG` flags

`CMPXCHG` writes `CF`, `PF`, `ZF`, `SF`, and `OF` from
`SUB_FLAGS(old_expected, old_DEST, 0)`, where `old_expected` is the old
value of `rExpected` and `old_DEST` is the old destination value. The `ZF`
result is therefore one exactly on a successful exchange. All operands are
read before any write.

## Summary table

In this table, `A` means affected according to the rules in this appendix
or the instruction entry, `0` means cleared, and `—` means unchanged.
Every affected output is defined.

| Instruction(s) | CF | PF | ZF | SF | OF |
|:---|:---:|:---:|:---:|:---:|:---:|
| `ADD`, `ADC`, `SUB`, `SBB`, `CMP`, `NEG` | A | A | A | A | A |
| `INC`, `DEC` | — | A | A | A | A |
| `AND`, `OR`, `XOR`, `TEST` | 0 | A | A | A | 0 |
| `MUL`, `IMUL` (low dword) | A | A | A | A | A |
| `MULH`, `IMULH` (high dword) | 0 | A | A | A | 0 |
| `DIV`, `REM`, `IDIV`, `IREM` (success) | 0 | 0 | 0 | 0 | 0 |
| `SHL`/`SAL`, `SHR`, `SAR` (count ≠ 0) | A | A | A | A | A |
| `ROL`, `ROR` (count ≠ 0) | A | — | — | — | A |
| `BT`, `BTS`, `BTR`, `BTC` | A | 0 | — | 0 | 0 |
| `BSF`, `BSR` | — | — | A | — | — |
| `CMPXCHG` | A | A | A | A | A |
| `CLF`, `STF`, `RVF` | mask | mask | mask | mask | mask |
| `MOV src, EFLAGS` (any dword source) | data | data | data | data | data |

`MOV EFLAGS, dst` and every ordinary `MOV` leave flags unchanged. For
`CLF`, `STF`, `RVF`, and `MOV src,EFLAGS`, `mask` or `data` means only the
defined bits selected by the operand are affected. All other instructions
leave all status flags unchanged unless their own entry states otherwise.

## Vector floating-point flags

SIMD instructions do not modify EFLAGS. Vector floating-point status is in
`VFP_CSR` (`39H`):

- bits 1:0: `RND` — `00` round-to-nearest-even, `01` round-toward-zero,
  `10` round-toward-positive, `11` round-toward-negative;
- bit 3 `IE` (invalid), bit 4 `ZE` (divide-by-zero), bit 5 `OE` (overflow),
  bit 6 `UE` (underflow), and bit 7 `PE` (inexact) are sticky flags;
- bits 31:8 and bit 2 are reserved.

Floating-point exceptions set only these flags. There are no vector
floating-point traps and `#FP` at vector 4 remains reserved. A vector integer
division `#DE` is reported through vector 0 and does not modify EFLAGS or
`VFP_CSR`. Volume 3 defines the complete rounding, NaN, conversion, and flag
semantics.
