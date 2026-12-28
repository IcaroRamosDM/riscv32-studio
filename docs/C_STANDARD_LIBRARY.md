# The C17 standard library in RISC-V Studio

The [advanced workspace](ADVANCED_PLATFORM.md) has its own SDK with eight
ABIs, thread-local storage and locks for multiple harts. Its
[C17 runtime](ADVANCED_C17_RUNTIME.md) implements `threads.h` in hosted
mode and provides atomics even on I/E profiles without A.

The walkthrough below covers the **classic workspace**. Since version 1.7,
Studio has used Picolibc 1.8.12 in place of the original minimal stdio.
The distribution includes sources, licenses, reproducible build instructions
and hashes. GCC and Clang use this guest library with ILP32 on RV32 or
LP64 on RV64. No separate libc installation is required.

## Try the library

1. Under **File**, create a project from the **C17 standard library** template.
2. Select **Build & load**, then **Run**. Enter a decimal number using a period.
3. The example reads a `double` with `scanf` and uses `sqrt`, `fabs`, `snprintf`,
   `malloc`, `free`, strings and the file operations `fopen`, `fputs`, `fgets` and `fclose`.
4. Open **View → Program files** with **Ctrl+Alt+F**. Select the file and
   choose **Save virtual file** to export its bytes.

The **… / ↗ / ×** panel controls use 18–24 logical pixels with compact spacing.
System display scaling still applies.

**Run** starts at maximum speed. Use **Step** or a slower speed to follow
individual instructions. The initial limit is one million instructions.
Choose **Run** again to continue from that point.

New projects start with **256 KiB of RAM and a 16 KiB stack**. Existing
projects retain their settings. If the compiler reports an overlap between
code or data and the stack, increase RAM in machine settings and rebuild.
The stack has no guard region. Allow enough space for recursion and local arrays.

## Library coverage

| Header | Functions and facilities |
| --- | --- |
| `stdio.h` | `printf`, `fprintf`, `snprintf` and `va_list` variants, `scanf`, `fscanf`, `sscanf` and variants, `FILE`, standard streams, reading, writing, buffering, positioning, EOF and errors |
| `stdlib.h` | `malloc`, `calloc`, `realloc`, `free`, `aligned_alloc`, integer and real conversions, `qsort`, `bsearch`, `rand`, `srand`, `exit`, `atexit`, `quick_exit`, `at_quick_exit`, `_Exit`, `abort`, environment and multibyte conversions |
| `string.h`, `ctype.h` | Memory, strings, search, comparison, character classification and conversion |
| `math.h`, `tgmath.h` | Real functions for `float`, `double` and `long double`, classification and type-generic selection |
| `complex.h` | Complex functions for all three real types |
| `fenv.h` | Floating-point environment, subject to the ISA and limits below |
| `inttypes.h` | Conversions and format macros for fixed-width integers |
| `wchar.h`, `wctype.h`, `uchar.h` | Wide strings and I/O, classification, multibyte, UTF-16 and UTF-32 |
| `locale.h` | Selection and queries for C/POSIX and C.UTF-8 |
| `time.h` | Calendar, conversion, formatting, `clock`, `time`, `difftime` and `timespec_get` |
| `setjmp.h`, `signal.h` | `setjmp`, `longjmp`, `signal`, `raise` and C signals |
| `stdatomic.h` | C11/C17 atomics on profiles with A, including an LLVM fallback for wide and aggregate types |
| Other C17 headers | `assert`, limits, types, `bool`, `alignas`, `alignof`, `va_list`, `va_copy`, `noreturn` and alternative operators |

Derived SDKs provide the 68 optional Annex K interfaces. Thread APIs depend
on advanced hosted mode. Declaration, linking and runtime behavior are checked
separately. For example, `setjmp` can be a macro and is tested by execution.
These checks do not establish formal ISO certification.

## Terminal and formatted I/O

Open **Terminal** with **Ctrl+Alt+J**. Standard output and error share the
display area and keep separate `FILE` objects. `printf` supports flags, width,
precision, length modifiers, wide integers, floating point, hexadecimal
floating point, wide characters and strings, and `%n`. The `scanf` family
includes `float`, `double`, `long double`, scansets (`%[...]`), widths,
assignment suppression and `%n`.

When stdin needs data, the machine waits without consuming instructions,
virtual time or history. Sending input resumes the waiting program. Press
**EOF** or **Ctrl+D** in the terminal to end input. The console queues EOT
(`0x04`), which stdio interprets as EOF. Use `clearerr(stdin)` to read again.
The low-level `rv_getchar` and `rv_service` functions still see raw bytes.

Use `fgets` to bound input length. For numeric range checks, follow it with
`strtol`, `strtoll` or `strtod` and inspect `endptr` and `errno`. Standard `scanf`
does not guarantee the old minimal SDK's special overflow rejection. Set field
widths for `%s` and scansets to fit the destination and its terminating NUL.

## Files and memory

`fopen` uses the simulated RAM filesystem. It has up to 64 file slots and 61
file descriptors in addition to stdin, stdout and stderr. RAM also limits
lengths and counts. Supported operations include `r`, `w` and `a` with the
applicable `+`, `b` and `x` modifiers, truncation, append, seeking, positioning,
removal, renaming, temporary files, buffering and error handling.

**Program files** shows names, sizes and text or byte previews. Buffered
writes reach storage after `fflush` or `fclose`. Export saves every byte even
if the preview is shorter. Files, cursors, `FILE` objects, heap and buffers
live in RAM. Saved projects preserve them, **Back** and **Replay** traverse
the retained history, and **Reset** restores the initial state.

The heap lies between the loaded image and the reserved stacks. Allocation
failure returns `NULL` and sets `errno`. RAM, visible output (64 KiB), history
and instruction limits still apply.

## Classic environment and limits

- On one hart, `main` receives `argc=1` and `argv[0]="program"`. Returning
  passes through `exit`, callbacks and stream finalization. Multiple harts
  use the earlier `main(hart, count)` extension with per-hart exit.
- The guest environment supplies `LANG=C.UTF-8`, `TZ=UTC0` and `RISCV_STUDIO=1`.
  Programs start in the C locale. `setlocale(LC_ALL, "")` selects the virtual
  environment. The decimal separator is a period. Other locales may fail.
- Virtual time starts at 2000-01-01 UTC. Each retired instruction advances
  the clock one simulated microsecond. Calendar functions and `clock` use it.
- `system(NULL)` reports no command processor. `system(command)` returns
  `-1` with `ENOSYS`. Signals come from `raise`, independently of host signals.
- Without D, `double` uses 64-bit software operations. With D, the compiler
  can emit binary64 instructions. `long double` uses 128-bit software.
  Prebuilt math libraries preserve the soft-float ABI and may use software
  internally. F-enabled libc variants use binary32 operations. `rint`,
  `nearbyint`, `lrint` and `llrint` follow the advertised rounding direction
  even for software types. The library makes no claim of full IEC 60559
  Annex F/G conformance or dynamic rounding across every compiler-generated
  soft-float operation.
- Classic atomics require A. Other profiles define `__STDC_NO_ATOMICS__`.
  The wide fallback uses locks in simulated RAM without host threads.
- The classic workspace defines `__STDC_NO_THREADS__=1`. Its virtual harts
  have shared library state, so programs must synchronize calls that share
  it. C11 threads and TLS are available in advanced hosted mode.
- The reference is ISO C17. POSIX, WinAPI, `conio.h`, host graphics libraries
  and other standards have separate interfaces. Use `rv_display.h` and
  **View → Graphic display** for the simulator's display.

## Optional Annex K interfaces

Define `__STDC_WANT_LIB_EXT1__` as 1 before including headers and keep the
value consistent across all inclusions. The IDE compiler advertises
`__STDC_LIB_EXT1__=201112L`. `RSIZE_MAX` limits accepted sizes.

```c
#define __STDC_WANT_LIB_EXT1__ 1
#include <stdio.h>

int main(void)
{
    char name[32];

    printf_s("Your name: ");
    fflush(stdout);
    if (scanf_s("%31s", name, (rsize_t)sizeof(name)) != 1) {
        puts("No name was read.");
        return 1;
    }

    printf_s("Hello, %s!\n", name);
    return 0;
}
```

For every unsuppressed `%c`, `%s` or `%[` conversion, pass `scanf_s` a pointer
followed immediately by the actual destination capacity as `rsize_t`.
Insufficient space causes a matching failure. For `wchar_t`, count elements
rather than bytes. These APIs rely on the caller to supply the correct size.

`snprintf_s` and `snwprintf_s` allow truncation and return the required length.
`sprintf_s` and `swprintf_s` treat insufficient space as a constraint violation.
Annex K formatted output prohibits `%n`. Input still permits it, and `%%n`
represents literal text.

Copying, concatenation, tokenization, memory, multibyte conversions, time,
environment, sorting and file functions follow the Annex K contracts. The
ISO C17 signatures `gmtime_s(timer, result)` and `localtime_s(timer, result)`
return `struct tm *`.

On a violation, the implementation performs the required destination cleanup,
releases internal locks and calls the handler registered with
`set_constraint_handler_s`. The default terminates the guest. Use
`ignore_handler_s` to inspect return values or `abort_handler_s` to request
termination. A handler may return or use `longjmp`.

Files remain in the guest's isolated virtual filesystem. The `u` mode modifier
is accepted without creating operating system accounts or permissions. Prefer
`tmpfile_s` over creating a file later with a name obtained from `tmpnam_s`.
Other guest code may use that name in the interval.

## Library sources and compatibility

Earlier libraries and SDKs captured in projects are preserved. New interfaces
live in `runtime/annex_k` and the build tool is `tools/prepare_annex_k.py`.
The inventory and reports identify the finite test cases performed.

The source distribution includes `third_party/picolibc/`,
`third_party/compiler-rt/`, `tools/prepare_libc.py`, `tools/prepare_atomics.py`
and the manifests in `runtime/libc`. Normal use is offline. The build recipe
fixes flush and append handling, reserves space for internal callbacks and
corrects the `I` macro for strict Clang C17. The guest layer handles dynamic
rounding for software floating-point types and implements the virtual machine
services.
