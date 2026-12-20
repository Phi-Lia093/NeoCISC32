# Appendix A — Flag-Setting Rules {#flag-setting-rules}

This appendix defines the flag calculations referenced by the instruction
entries. All results are architectural. NeoCISC32 has no undefined flag
outputs; an entry that says a flag is unchanged means that it retains its
previous value.

## Notation and common predicates

Let `N` be the operand width in bits, either 8 or 32, and let
`M = 2^N`. Treat `&` as bitwise AND, `|` as OR, and `^` as XOR.

```text
LowByte(x)        = x AND FFH
SignBit(x)        = Bit(x, N−1)
SignedN(x)        = x interpreted as an N-bit two's-complement integer
Signed8(x)        = x AND FFH, interpreted as an 8-bit two's-complement integer
Signed32(x)       = x, interpreted as a 32-bit two's-complement integer
Signed64(x)       = x interpreted as a 64-bit two's-complement value
Widen32to64(s)    = sign-extend a signed 32-bit integer s to a signed 64-bit integer
EvenParity(b)     = 1 if the number of one bits in b is even, otherwise 0
```

The operation blocks also use these helper functions:

- `Bit(x, i)` returns bit `i` of `x`, with bit 0 the least significant bit.
  `MostSignificantBit(x)` means `Bit(x, N−1)`, and
  `LeastSignificantBit(x)` means `Bit(x, 0)`.
- `Width` is the operand width `N`, and `WidthMask` is `2^N − 1`.
- `LowWidth(x)` is `AL` for a byte operation and `EAX` for a dword
  operation, as named in the relevant string entry.
- `Low32(x)`, `High32(x)`, and `Low64(x)` select bits 31:0, 63:32, and
  63:0 of a wider intermediate value. `ZeroExtend32(x)` and
  `ZeroExtend64(x)` zero-pad a value to 32 or 64 bits.
- `SignExtensionOf(bit)` produces a 32-bit value all of whose bits equal
  `bit`. `SignExtend8(x)` and `SignExtend32(x)` are defined in
  [Instruction Encoding](03-instruction-encoding.md#instruction-encoding).
- `CountSource` is `CL` or the immediate byte supplied to a shift or
  rotate before the `AND 31` mask.
- `Read32(address)` and `Write32(address, value)` read or write the dword
  at a virtual address. `memW[address]` denotes the byte or dword of
  width `W` at that address.

`PF` is always `EvenParity(LowByte(result))`. The sign flag `SF` is always
`Bit(result, N−1)` for an N-bit result. The zero flag `ZF` is always
`(result = 0)` for an N-bit result. These definitions apply whenever an
entry says that `PF`, `SF`, or `ZF` is set from the result.

## Addition flags

`ADD_FLAGS(a, b, cin)` is used by `ADD`, `ADC`, and, with a modified carry
rule, by `INC`. It returns:

```text
full   = a + b + cin;             (* ordinary nonnegative integer sum *)
result = full MOD M;              (* N-bit result stored in DEST *)
CF     = 1 if full ≥ M else 0;
AF     = 1 if (a MOD 16) + (b MOD 16) + cin ≥ 16 else 0;
OF     = 1 if SignedN(a) + SignedN(b) + cin
             < −2^(N−1) OR > 2^(N−1)−1 else 0;
PF     = EvenParity(LowByte(result));
ZF     = (result = 0);
SF     = SignBit(result);
```

Here `SignedN(x)` interprets the N-bit bit pattern as a two's-complement
integer. `cin` is zero for `ADD`; it is the old `CF` for `ADC`. For `INC`,
the input is `ADD_FLAGS(DEST, 1, 0)` and `CF` is left unchanged instead
of being assigned from `full`.

Examples: adding `7FH` and `01H` in a byte produces `80H`, sets `CF = 0`,
sets `OF = 1` (127 + 1 overflows signed 8-bit), clears `ZF`, and sets
`SF = 1`. Adding `FFH` and `01H` produces `00H`, sets `CF = 1`, `ZF = 1`,
`PF = 1`, and `OF = 0`.

## Subtraction flags

`SUB_FLAGS(a, b, bin)` is used by `SUB`, `SBB`, `CMP`, and, with `bin = 0`,
by `DEC` and `NEG`. It returns:

```text
full   = a − b − bin;             (* ordinary integer difference *)
result = full MOD M;              (* N-bit result stored only by non-CMP *)
CF     = 1 if a < b + bin else 0; (* unsigned comparison *)
AF     = 1 if (a MOD 16) < (b MOD 16) + bin else 0;
OF     = 1 if SignedN(a) − SignedN(b) − bin
             < −2^(N−1) OR > 2^(N−1)−1 else 0;
PF     = EvenParity(LowByte(result));
ZF     = (result = 0);
SF     = SignBit(result);
```

`bin` is zero for `SUB`, `CMP`, `DEC`, and `NEG`; it is the old `CF` for
`SBB`. `CMP` discards `result` but assigns all other outputs. For `DEC`,
the input is `SUB_FLAGS(DEST, 1, 0)` and `CF` is not assigned. For `NEG`,
the input is `SUB_FLAGS(0, DEST, 0)`, so `CF` is one exactly when the
original operand is nonzero and `OF` is one exactly when negation
produces the most negative value of the width.

`CF` is the unsigned borrow out of the operation. The signed overflow
condition can be recognized equivalently as the xor of the operands'
sign relationship with the result sign, as implied by the range equation
above.

## Logical flags

For `AND`, `OR`, `XOR`, and `TEST`:

```text
result = DEST AND SRC;            (* or OR/XOR; TEST uses AND *)
CF = 0;  OF = 0;  AF = 0;
PF = EvenParity(LowByte(result));
ZF = (result = 0);
SF = SignBit(result);
```

`TEST` computes the same values from its AND result and writes no result
to a register or memory. Logical instructions always clear `AF` in this
architecture; it is not left undefined.

## Multiplication flags

The arithmetic and flag result depends on the `IMUL` form.

| Form | Status flags |
|:---|:---|
| `MUL r/m32` | `CF = OF = (EDX ≠ 0)`; `SF = EAX[31]`; `ZF = (EAX = 0)`; `PF = EvenParity(LowByte(EAX))`; `AF = 0` |
| One-operand `IMUL r/m32` | `CF = OF = (EDX ≠ (FFFFFFFFH if EAX[31]=1 else 00000000H))`; `SF = EAX[31]`; `ZF = (EAX = 0)`; `PF = EvenParity(LowByte(EAX))`; `AF = 0` |
| Two- or three-operand `IMUL` | `CF = OF = 1` if the full signed product cannot be represented in the 32-bit destination, else 0; `SF = DEST[31]`; `ZF = (DEST = 0)`; `PF = EvenParity(LowByte(DEST))`; `AF = 0` |

For the one-operand signed form, the high half is a proper sign extension
of the low half exactly when `EDX = FFFFFFFFH` for a negative `EAX` or
`EDX = 00000000H` for a nonnegative `EAX`. In the two- and three-operand
forms, the full product is compared against the signed 64-bit extension
of the truncated dword result. The low dwords are written to `EDX:EAX` or
the destination regardless of whether `CF` and `OF` report overflow.

## Division flags

On a successful `DIV` or `IDIV`, all six status flags are cleared:

```text
CF = 0;  PF = 0;  AF = 0;  ZF = 0;  SF = 0;  OF = 0;
```

On `#DE`, no flag is changed because the instruction has no completed
result. The division result itself is defined in the `DIV` and `IDIV`
entries. `DIV` raises `#DE` when the divisor is zero or the unsigned
quotient exceeds `FFFFFFFFH`; `IDIV` raises `#DE` when the divisor is
zero or the signed quotient lies outside `[−2^31, 2^31−1]`.

## Shift and rotate flags

The shift and rotate count is always the source (`CL` or `imm8`) reduced
to its low five bits: `count = source AND 31`. If `count = 0`, the
destination is unchanged and no flag is changed.

For `SHL`/`SAL`, `SHR`, and `SAR` with nonzero count:

- `CF` is the last bit shifted out of the most or least significant end
  as appropriate. The iterative operation in each entry defines the
  result for counts larger than the width as well.
- `PF`, `ZF`, and `SF` describe the final result (for `SHR`, `SF` is zero;
  for `SAR`, `SF` equals the original sign).
- `AF` is cleared.
- `OF` is defined for every count: for count one, `SHL` uses
  `MSB(result) XOR CF`, `SHR` uses the original `MSB`, and `SAR` uses
  zero. For any larger nonzero count, `OF` is zero.

For `ROL`, `ROR`, `RCL`, and `RCR` with nonzero count:

- `CF` is the final bit rotated out of the destination for `ROL`/`ROR`,
  or the final carry bit for the through-carry forms.
- `OF` is defined for every count: for count one it is the single-bit
  rotate rule in the entry; for any larger nonzero count it is zero.
- `AF`, `SF`, `ZF`, and `PF` are never changed by a rotate.

The exact shift/rotate operations and all special cases for count zero or
counts at least as large as the operand width are in the respective
instruction entries. No shift or rotate result is undefined.

## Bit-test and bit-scan flags

For `BT`, `BTS`, `BTR`, and `BTC`:

- `CF` receives the selected old bit.
- `OF`, `SF`, `AF`, and `PF` are cleared.
- `ZF` is unchanged.

For `BSF` and `BSR`:

- `ZF = 1` and the destination is unchanged when the source is zero.
- `ZF = 0` and the destination receives the bit index when the source is
  nonzero.
- `CF`, `PF`, `AF`, `SF`, and `OF` are unchanged.

## Summary table

In this table, `A` means affected according to the rules in this appendix
or the instruction entry, `0` means cleared, and `—` means unchanged.
Every affected output is defined.

| Instruction(s) | CF | PF | AF | ZF | SF | OF |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|
| `ADD`, `ADC`, `SUB`, `SBB`, `CMP`, `NEG` | A | A | A | A | A | A |
| `INC`, `DEC` | — | A | A | A | A | A |
| `AND`, `OR`, `XOR`, `TEST` | 0 | A | 0 | A | A | 0 |
| `MUL`, `IMUL` (all forms) | A | A | 0 | A | A | A |
| `DIV`, `IDIV` (success) | 0 | 0 | 0 | 0 | 0 | 0 |
| `SHL`/`SAL`, `SHR`, `SAR` (count ≠ 0) | A | A | 0 | A | A | A |
| `ROL`, `ROR`, `RCL`, `RCR` (count ≠ 0) | A | — | — | — | — | A |
| `BT`, `BTS`, `BTR`, `BTC` | A | 0 | 0 | — | 0 | 0 |
| `BSF`, `BSR` | — | — | — | A | — | — |
| `POPFD` | A | A | A | A | A | A |
| `CLC`, `STC`, `CMC` | A | — | — | — | — | — |

`DF` is changed only by `CLD` (cleared), `STD` (set), and `POPFD` (loaded
from bit 10 of the popped dword). `PUSHFD` and every other instruction in
this edition leave `DF` unchanged. No instruction in the base integer
set has an undefined flag result.
