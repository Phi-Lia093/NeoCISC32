# Core Timer

Each processor core provides one core-local timer interrupt source. Its
registers are Kernel-only control registers. The timer is an internal
hardware interrupt source and therefore uses a vector in 16–255.

## Control registers

### 24H — `TIMER_COUNT`

A 32-bit counter. While the timer is enabled, the counter increments on
every core-timer tick and wraps modulo 2^32. Kernel software can read the
current count and can write a new value to restart or rebase the count.

### 25H — `TIMER_COMPARE`

The 32-bit compare value.

### 26H — `TIMER_CTRL_STATUS`

| Bit | Name | Access | Meaning |
|:---:|:---|:---|:---|
| 0 | `ENABLE` | RW | Timer counts while 1 |
| 1 | `PERIODIC` | RW | 0 = one-shot, 1 = periodic |
| 2 | `IRQ_ENABLE` | RW | Request an interrupt when PENDING |
| 7:3 | Reserved | — | Read zero; writes ignored |
| 15:8 | `VECTOR` | RW | Interrupt vector; must be 16–255 when IRQ_ENABLE is set |
| 30:16 | Reserved | — | Read zero; writes ignored |
| 31 | `PENDING` | RO/W1C | Set by a compare match; write 1 to clear |

A `STCR` to `TIMER_CTRL_STATUS` that would leave `IRQ_ENABLE=1` with
`VECTOR < 16` raises `#GP` and leaves the register unchanged. All other
reserved fields are ignored on writes. Writing 0 to `PENDING` has no effect;
writing 1 clears it. Hardware may set it again on a later compare match.

## Counting and compare behavior

While `ENABLE=1`, each core-timer tick increments `TIMER_COUNT` modulo
2^32.

When an enabled timer's new count equals `TIMER_COMPARE`:

- `PENDING` is set;
- in one-shot mode (`PERIODIC=0`), `ENABLE` is cleared and counting stops;
- in periodic mode (`PERIODIC=1`), the counter is reset to zero on that
  match and continues counting on subsequent ticks.

Writing `TIMER_COUNT` or `TIMER_COMPARE` immediately changes the value used
for future ticks/matches. When `ENABLE=0`, the count and pending state are
preserved, and the timer does not count.

## Interrupt request

A timer interrupt is requested while:

```text
TIMER_CTRL_STATUS.PENDING = 1
TIMER_CTRL_STATUS.IRQ_ENABLE = 1
TIMER_CTRL_STATUS.VECTOR is 16–255
```

The request uses ordinary hardware-interrupt delivery through the configured
vector gate:

- requires `CMS.GIE=1`;
- requires `INT_ATTR(vector).ENABLE=1`;
- requires `INT_ATTR(vector).TARGET_CPL ≤ current CPL`;
- when delivered, the normal trap entry saves return EIP and old CPL, saves
  GIE in `SAVED_GIE`, clears GIE, and enters the handler;
- delivery clears `PENDING`.

If the gate is disabled, the vector is not deliverable, or `GIE=0`, the
pending bit remains set and the interrupt is not delivered. Kernel software
can poll `TIMER_CTRL_STATUS.PENDING` or clear it by writing 1 to bit 31.

There is no interrupt priority field in this revision. If several hardware
interrupt sources are pending and deliverable at the same time, the
architecture selects the lowest vector number. External interrupt-source
integration and platform-level pending handling are outside Volume 2.

The timer vector MUST be in 16–255 for hardware delivery. Vectors 0–15 are
reserved for exceptions and future hardware exceptions; a timer is not a
mechanism for invoking them.

## Configuration sequence

To configure a periodic timer interrupt on vector `v` (16–255):

1. install `INT_HANDLER(v)` and set `INT_ATTR(v).ENABLE=1`, with a suitable
   `TARGET_CPL`;
2. write `TIMER_COUNT=0`, `TIMER_COMPARE=period`, and
   `TIMER_CTRL_STATUS = VECTOR<<8 | periodic | ENABLE | IRQ_ENABLE`;
3. save the handler's context as needed before returning to a context with
   `GIE=1`.

The time unit of one core-timer tick is implementation-defined and is not an
architectural clock frequency. Software determines a tick frequency from the
platform description or by calibration.
