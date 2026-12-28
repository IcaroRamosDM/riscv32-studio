# Virtual peripherals for PWM, ADC, SPI and I²C

Create a project from the **PWM, ADC, SPI and I2C** template, build it and
open the peripherals panel under virtual I/O. You can also open
`demos/c/peripherals.c`. Expect ADC 3072, SPI 165, I²C 90, a NACK for a
missing target, the output `OK` and exit code zero.

Each device has its own page with current values, configuration fields and
controls to apply settings or start a transfer. Manual edits are reversible
events. Use **Step** or **Run** to advance after configuration. Transfer and
configuration controls are disabled during an active operation. Pages scroll
in small windows and at large font sizes.

## Timing and shared state

- Devices advance one tick per completed simulated instruction. A teaching
  ECALL, manual edit, trap or IRQ entry does not advance them. Firmware
  `mtime` uses a separate clock with one tick per attempt or IRQ entry.
- Harts share devices and access them in execution order. Concurrent programs
  must synchronize configuration, readiness checks and transfers. The SDK
  provides no atomicity across these sequences.
- **Back** and **Replay** restore settings, latched input, SPI lines, I²C phase,
  results and counters. **Reset** clears all devices, including ADC inputs and
  the I²C target. Saved projects preserve in-flight operations, future events
  and retained history even after earlier events have been discarded.
- A write to a disabled or busy device or an invalid write leaves state
  unchanged. Teaching calls report failure. Invalid MMIO writes raise the
  corresponding store exception. SDK argument and availability checks still
  require synchronization in concurrent firmware.
- All accesses use aligned 32-bit words. Reads and inspection leave flags and
  results intact. Starting the next operation clears DONE and NACK. Reconfiguring
  a controller resets progress and counters while preserving input and fixture
  values. Counters saturate at `UINT32_MAX`.
- These teaching models omit physical frequency, analog noise, voltage and
  real bus performance. They do not emulate a particular commercial MCU.
  ADC, SPI and I²C expose completion flags and an optional firmware external IRQ.

## Completion interrupts

Open the **ADC, SPI and I2C interrupts** template or
`demos/c/peripheral_interrupts.c`. An ADC completion sets bit mask 1, the
last SPI edge sets 2 and an I²C STOP sets 4. A NACK also completes the I²C
transaction and sets its flag. Repeated events coalesce. Read the device
counters when you need the number of completions.

Flags stay pending even while masked. Writing 1 to a bit in IRQ PENDING
acknowledges and clears only that bit (W1C). Reading it, disabling a mask or
reconfiguring a device retains older flags. Reset clears masks and flags and
selects hart zero.

Use `rv_peripheral_irq_enable(mask)`, `rv_peripheral_irq_pending()`,
`rv_peripheral_irq_ack(mask)` and `rv_peripheral_irq_route(hart)`. Select an
existing hart. In firmware, `enable & pending` combines with the target hart's
manual external IRQ in MEIP, cause 11. Set `mtvec`, `mie.MEIE` and `mstatus.MIE`,
then acknowledge flags in the handler before MRET. The teaching environment
exposes flags without firmware traps.

Masks, pending flags, routing and derived CSRs follow history, saved projects
and exported executable C. Pause execution with history enabled to inspect
and edit these registers on the **Completion IRQs** tab.

## Devices

### PWM

One channel supports periods of 1–65535 ticks and high times from zero through
the period. The output is high when the phase is less than the high time.
Configuration resets the phase and counter. A setting of 0/0 disables PWM.
Zero and full duty cycles produce constant levels.

### ADC

The four 12-bit inputs take integers from 0 through 4095. START samples the
selected channel. Subsequent changes leave that sample intact. After 1–65535
ticks, RESULT and DONE update. The previous result stays readable during BUSY.
Zero conversion time disables the ADC.

### SPI

Transfers are 8-bit, MSB first, with four CPOL/CPHA modes and one virtual
target. Each of 16 edges occurs after 1–65535 ticks. CPHA=0 samples on leading
edges and CPHA=1 on trailing edges. CPOL sets the idle level. Loopback receives
MOSI. Otherwise, the transfer latches the target's configured byte at start.
There is no queue, multi-target support or electrical select signal. The clock
returns to idle on completion. CONFIG=0 disables the device with mode zero and
loopback off.

### I²C

One controller communicates with a single 7-bit target between 0x08 and 0x77.
The target has 16 one-byte registers. Each phase lasts the configured number
of ticks.

- **Write** — START → address+W → register index → DATA → STOP.
- **Read** — START → address+W → index → repeated START → address+R → DATA → STOP.
  The normal controller NACK at the end of a read belongs to the data phase
  and does not count as an error.

A missing target, address mismatch or index ≥16 produces NACK and STOP without
a write. The transaction counter includes requests rejected by the target.
The target configuration is locked during BUSY. DATA completes the read or write
before STOP.

The model excludes SDA/SCL line behavior, electrical timing, controller
arbitration, clock stretching, 10-bit addressing, general call and arbitrary byte
sequences. Target layout and phase duration are simulator conventions. The
transaction order follows sections 3.1.4–3.1.6 and 3.1.10 of
[NXP UM10204](https://www.nxp.com/docs/en/user-guide/UM10204.pdf).

## SDK and register map

Include `<rv_peripherals.h>` in RV32 or RV64 C programs with GCC or Clang.
The calls are nonblocking. Check `rv_adc_status`, `rv_spi_status` and
`rv_i2c_status` for BUSY=1, DONE=2 and NACK=4. Use `rv_i2c_start(..., read=1)`
to read a register with a repeated START. Configure virtual sources and
targets with `rv_adc_input`, `rv_spi_reply` and `rv_i2c_target[_register]`.

Teaching ECALL 0x150 reads the offset in a0. ECALL 0x151 writes a1 to the offset
in a0, returning zero on success or all XLEN bits set on failure. Firmware
uses MMIO base **0xffff0100** without sign extension on RV64. Unlisted offsets
are invalid. The Timer/MMIO table shows actual addresses and copies expressions.
Use `periph32(offset)` in either environment or `io32(address)` in firmware.

| Offset | Register | Fields and access |
| --- | --- | --- |
| 0x00 | PWM CONFIG | Period bits 0–15, high time 16–31 (R/W) |
| 0x04 | PWM STATUS | Phase 0–15, output 16, enabled 17 (R) |
| 0x08 | PWM CYCLES | Complete periods (R) |
| 0x0c | IRQ ENABLE | ADC=1, SPI=2, I²C=4 mask (R/W) |
| 0x10 | ADC TICKS | Duration (R/W) |
| 0x14 | ADC START | Channel 0–3, write to start, read last channel |
| 0x18 | ADC STATUS | Flags 0–1, channel 8–9 (R) |
| 0x1c | ADC RESULT | Last conversion (R) |
| 0x20–0x2c | ADC INPUT0–3 | 4-byte stride, 12-bit values (R/W) |
| 0x30 | ADC COUNT | Conversions (R) |
| 0x34 | IRQ PENDING | Completion flags (R / W1C) |
| 0x38 | IRQ HART | Target from 0 through harts−1 (R/W) |
| 0x40 | SPI CONFIG | Ticks 0–15, mode 16–17, loopback 18 (R/W) |
| 0x44 | SPI TRANSFER | Write to start a byte, read last TX |
| 0x48 | SPI STATUS | Flags 0–1, CLK 8, MOSI 9, MISO 10, edges 16–20 (R) |
| 0x4c | SPI RX | Last byte received (R) |
| 0x50 | SPI REPLY | Target byte (R/W) |
| 0x54 | SPI COUNT | Transfers (R) |
| 0x60 | I2C TICKS | Duration per phase (R/W) |
| 0x64 | I2C TARGET | Address 0–6, present 8 (R/W) |
| 0x68 | I2C REQUEST | Address 0–6, index 8–15, byte 16–23, read 31. Write to start, read last request |
| 0x6c | I2C STATUS | Flags 0–2, phase 8–10 (1–7, zero idle) (R) |
| 0x70 | I2C RX | Last byte read (R) |
| 0x74 / 0x78 | I2C COUNT / NACKS | Transactions / target NACKs (R) |
| 0x80–0xbc | I2C REGISTER0–15 | 4-byte stride, 8-bit values (R/W) |

## Persistence, comparison and executable C

Older projects may omit `peripherals`, which defaults to zero. Format v2 stores
exactly 29 canonical decimal words and validates limits, phases, counts, progress
and IRQs before replacing the session. It stores no padding or host addresses.
Each state occupies 116 bytes in the core. Version 1 projects with 26 words
remain compatible. New registers start at zero, and retained history reconstructs
pending flags without changing the original 26 words or enabling new interrupts.

`$peripherals` compares complete state, including timing. Builds at `-O0` and
`-O2` can produce different PWM phases or timings with identical final results.
To compare only the results, use `periph32(0x1c)`, `periph32(0x4c)` and
`periph32(0x70)`. Each comparison pane has its own machine. CLI JSON and
comparison reports include complete state.

Exported executable C uses the same standalone public module,
`runtime/linked/studio_peripherals.[ch]`. Private core sources stay separate.
The executable backend supports RV32, RV64 and multiple harts, including
firmware completion IRQs and v2 peripheral state.
