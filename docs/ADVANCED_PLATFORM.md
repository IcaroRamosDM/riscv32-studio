# Advanced workspace platform

Studio opens the advanced workspace by default. You can also start the
launcher with `--advanced`. This workspace runs an isolated Spike model.
The classic workspace retains its own projects and library.

## Inspect a hart and its devices

In **Registers**, choose the hardware thread (hart) to inspect. **All harts**
alternates between cores. To run just one, limit scheduling to the selected
hart. **Step** advances the inspected hart. **Back** and **Replay next**
follow global history, including RAM, I/O and peripherals. The project stores
the scheduling preference.

Use **View → Panels** to open **Terminal**, **Display**, **UART** or
**Peripherals**. Each panel has detach and close controls. You can restore
the default layout and undo that change. The display appears when the
program configures a framebuffer. Use `<rv_display.h>` for text and bitmaps.

**Terminal** receives `printf` and `puts` output, accepts input for `scanf`
and `getchar`, and supports EOF, reversible clearing and export of retained
output. **UART** is a separate device. Configure it with `<rv_uart.h>`, pause,
queue bytes in the panel and resume to transmit frames. You can enter hex
bytes and inject parity or stop-bit errors. The FIFOs, line levels and counters
follow execution history.

`<rv_peripherals.h>` provides PWM, ADC, SPI, I²C and completion interrupts.
The panel displays registers. You can edit writable registers while paused.
A 32-bit mask represents virtual buttons, and the LEDs appear in hexadecimal.
These deterministic teaching models simulate device behavior. Actual hardware
measurements require a physical device.

## Running C on multiple harts

Choose the execution model before building.

- **C17 hosted threads** calls `main(argc, argv)` once. Other harts run
  functions started with `thrd_create`. The runtime supports thread creation,
  join, detach, mutexes, condition variables, `call_once`, sleep, yield and
  thread-specific storage. Reusing a hart resets TLS and the floating-point
  environment. Up to four threads can run concurrently, one per hart.
  With no free hart, creation returns `thrd_nomem`.
- **Parallel main on each hart** retains `main(hart, count)` for earlier
  parallel projects. Returning from `main` or calling `rv_hart_exit` ends one
  hart. `exit` and `_Exit` terminate the process. For a single hart, startup
  uses `argc=1` and `argv[0]="program"`.

The project stores this choice. Each hart has its own stack and ELF TLS.
Hosted mode provides all 25 `threads.h` APIs. Parallel mode is a Studio
extension. See the [C17 runtime](ADVANCED_C17_RUNTIME.md) for terminal
behavior, atomics, process termination and other limits.

## Shared resources

The libc25 runtime uses TLS for `errno` and library state, recursive locks
per `FILE` and a short-lived lock on the stream list. `fflush(NULL)` releases
the list lock during callbacks and avoids holding unowned pointers to files
that might close. A blocked `scanf` on stdin therefore lets another thread
write to stdout. Block I/O preserves append positioning even for direct `fwrite`.

Platform revision 5 implements scalar and generic atomics on I/E profiles
without A through indivisible model services. The selected ISA stays unchanged.
Revision 6 adds cooperative waits on words, virtual deadlines or interrupts.
A waiting hart yields execution and history records virtual deadline advances.
Use the wake command in the execution menu to interrupt a wait while debugging.

**View → Panels → Program files** shows files in guest RAM. Preview text or
hex bytes and export the complete binary. Data appears after a flush or close.
The panel also identifies files that remain open after removal. It has no
access to host operating system files.

The advanced C clock reads a 64-bit counter without shared rollover state.
Virtual time starts at 2000-01-01 UTC and advances one microsecond per model
step. It is independent of wall time and hardware performance.

## Project and SDK compatibility

Each project records the platform revision. Older projects retain their
semantics. Revision 4 compresses scheduled steps using a mask of eligible harts,
so a million switches can fit without one record per instruction. RAM,
payload and event limits still apply. Replay reconstructs each step and checks
RAM, registers, devices and the retained future.

To validate a separate SDK, set `RV32_STUDIO_RUNTIME_ROOT` to the directory
containing `runtime/`. The compiler checks the manifests and records the root
in the build. Portable projects preserve user inputs and rebuild with the
selected SDK without copying internal files from an earlier installation.
