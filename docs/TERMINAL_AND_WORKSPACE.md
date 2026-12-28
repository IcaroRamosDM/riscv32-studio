# Terminal, panels and debugging tools

## Hello World and interactive input

1. In the advanced workspace, choose **Help → Tutorials and examples** and
   open the editable input example. In the classic workspace, create a project
   from the **Hello World and interactive input** template under **File**.
2. Select **Build & load** and then **Run** (**F5**).
3. Read the output in the **Terminal** tab at the bottom. Press **Ctrl+Alt+J**
   to reopen it.
4. Enter your name in the bottom field and press **Enter**. Enter an integer
   and press **Enter** again. The terminal appends a newline by default.
5. In the classic template, open the graphical display from **View** with
   **Ctrl+Alt+D** to see the greeting. It also appears on the virtual bench.

**Build log** contains compiler diagnostics. **Terminal** displays output
from `printf`, `puts` and `putchar`. The graphical display has its own buffer
in RAM. Use `<rv_display.h>` to configure text or a monochrome bitmap.
Writing to stdout leaves that buffer unchanged. Guest programs cannot open
arbitrary windows through host graphics libraries.

### A minimal C example

```c
#include <stdio.h>

int main(void)
{
    int number = 0;

    puts("Hello World!");
    printf("Enter an integer: ");
    fflush(stdout);
    if (scanf("%d", &number) == 1) {
        printf("Received: %d\n", number);
    }
    return 0;
}
```

### Waiting for input

When the queue is empty, blocking input in the classic workspace waits without
attempting another instruction, changing history, advancing clocks or consuming
the execution budget. Studio opens the terminal and focuses its input field.
If **Run** started execution, submitting input resumes it. After **Step**, input
is queued for the next step. **Pause** cancels automatic continuation. In the
classic multi-hart model, a wait on the selected hart pauses joint execution.
See the [advanced runtime](ADVANCED_C17_RUNTIME.md) for hosted threads.

Input consists of UTF-8 bytes. Each text display cell holds one Latin-1
character. **Back** and **Replay** restore input consumption, output and the
lookahead character from `scanf`. **Reset** reuses recorded input. With
history disabled, the terminal still works without reversible edits.

Version 1.7 introduced the [C17 standard library](C_STANDARD_LIBRARY.md),
including formatted I/O, floating point, `FILE`, RAM files, dynamic memory,
strings, Unicode and real and complex math. The **C17 standard library**
template demonstrates these features. Open **Program files** with
**Ctrl+Alt+F** in the classic workspace to inspect and export files.

Use **EOF** or **Ctrl+D** in the terminal to end input. Pending text goes
first. Call `clearerr(stdin)` to resume reading. Bound string input, for
example with `char name[32]; scanf("%31s", name);`. To check ranges, use
`fgets` with `strtol` or `strtod` and inspect `endptr` and `errno`. Standard
formatted input does not retain the minimal SDK's special overflow handling.
The nonblocking `rv_getchar` returns -1 when no input is available.

Teaching mode uses ECALL `0x102` for blocking input. Firmware uses a word
read at `0xffff00a0`. The earlier nonblocking read remains at `0xffff000c`.
An enabled pending interrupt takes priority over waiting. Exported executable
C reports `waiting-input`. Its runner accepts `--input file.txt`. The API
can append input and resume `studio_run`.

## Moving and detaching panels

Main and auxiliary panels have **…**, **↗** and **×** controls. They take
18–24 logical pixels and follow display scaling. Drag the title bar to move
or dock a panel. Use **↗** to detach it and move it to another monitor.
**…** offers detach and close. **×** closes the panel while preserving its
contents and program state. **View** shows which panels are visible.

Projects and preferences store position, size, tab groups, visibility and
detached windows. The classic Essential and Complete modes keep independent
layouts. Compact mode groups the five main areas and docked terminal into
tabs. **Ctrl+Alt+J** opens the input field directly. When a monitor disappears,
layout restoration brings off-screen windows back to the available displays.
Older preferences migrate to the current layout.

## Tracing a value to its source

Select a register, a scalar memory region or a variable, then use the value
origin command on the panel or context menu. The tree shows the latest
recorded write and follows its operands through earlier dependencies.
The analysis checks partial RAM writes byte by byte and includes writes
from other harts. It marks manual edits, input and device reads as boundaries.
Save the report as JSON to keep a copy.

The analysis leaves the machine unchanged. It covers only retained events
already applied through the current cursor. Initial state, discarded events,
unrecorded values, vector operations and search limits can leave gaps. The
report marks these explicitly. It cannot reconstruct control dependencies or
establish program-wide causality. Node count, depth and event scans are bounded.
Composite, computed or optimized-out variables may have no traceable origin.

## Finding the first difference between builds

Pause both machines in the comparison window. Reset both first to search from
the beginning. Choose **Comparison → Find first divergence**. The search
runs on isolated copies of the paused states and preserves the originals.

- **Terminal bytes** — Compare the first byte, then the second, and so on,
  even if the builds execute different instruction counts.
- **Semantic marker** — Choose a scalar expression such as a global
  `volatile unsigned stage`, incremented after each meaningful operation.
  Successive values must match across both builds and strictly increase.

Observations can include expressions, `$stdout`, `$exit`, `$display`, `$leds`,
`$buttons`, `$uart` and `$peripherals`. The default comparison uses output
and exit status. It compares `$exit` only after both programs finish.
Instruction counts never align optimized builds.

The report identifies the first observed difference, with the PC, hart,
available file and line, and attempts on each side. The comparison and JSON
report retain the result. **Pause both** cancels the search. Missing input,
unavailable observations, ambiguous markers, exceptions or exhausted limits
produce an inconclusive result. A match applies only to the selected observations
and checkpoints. It cannot establish full program equivalence.

## Virtual bench

Open **View → Virtual bench**. Use **Add component** to connect a component
to a channel or register. Drag cards by the **⠿** handle. The **…** menu
lets you rename, position by coordinates or remove a card. Projects and
preferences store the configuration. Restoring the layout rebuilds the
default cards without resetting devices.

| Component | Connection |
| --- | --- |
| LED | GPIO output bit 0–7 |
| Button | GPIO input bit 0–7, held or momentary |
| ADC potentiometer | Input 0–3, integer level 0–4095 |
| PWM indicator | Duty cycle, period and channel level |
| SPI sensor | Virtual target response byte |
| I²C sensor | One of the target's 16 one-byte registers |
| Display | Program-configured text or bitmap buffer in RAM |

Press **Enter** or leave a numeric field to confirm. The potentiometer also
accepts dragging and keyboard input. Changes enter history. **Back** undoes
them and **Replay** restores them. A busy transfer can reject target edits.
The bench supports up to 32 cards with valid connections. Electrical wiring,
voltages, noise and commercial device behavior are outside the model.

## Peripheral interrupts

The **ADC, SPI and I2C interrupts** template configures an M-mode handler
and receives four completions, including an I²C NACK. The **Completion IRQs**
tab in the peripherals panel shows masks, pending flags and the destination
hart. See the [register map](PERIPHERALS.md#sdk-and-register-map).

Masked events remain pending. The SDK exposes `rv_peripheral_irq_enable`,
`rv_peripheral_irq_pending`, `rv_peripheral_irq_ack` and `rv_peripheral_irq_route`.
Firmware receives the enabled combination as an external MEIP interrupt,
cause 11. Configure `mtvec`, `mie.MEIE` and `mstatus.MIE`, and acknowledge
the flags in the handler. Teaching mode exposes the flags without firmware traps.

## Restoring the workspace

**View → Restore default layout** docks panels and restores default positions
and visibility for the current mode. In Essential mode, tabs and collapsed
settings remain. Complete mode adapts to window size. The loaded program,
editor text, RAM and execution history stay intact. Undo the layout reset
under **View** to recover the immediately preceding layout. Switching modes
ends this undo option. The restored layout becomes the preference for that mode.

**View → Panels** and **View → Toolbars** reopen closed or hidden elements.
**↗** detaches a panel and **↙** docks it again. Detached windows follow normal
activation order and minimize with the main window. Menus and confirmation
dialogs can receive focus in front of them.
