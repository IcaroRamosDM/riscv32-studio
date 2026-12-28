# C17 in the advanced workspace

The workspace includes GCC and Clang for RISC-V, medlow and medany SDKs,
and GDB 17.1 for inspecting thread-local variables. SDK variants with Annex K
have their own directories.

## Execution and terminal

Choose the C execution model in the build settings.

- **C17 hosted threads** calls `main(argc, argv)` once and provides
  `threads.h`. Other harts run threads created with `thrd_create`.
- **Parallel main on each hart** keeps the earlier extension. With multiple
  harts, each calls `main(hart, count)`. With one hart, `main` receives
  `argc=1`, `argv[0]="program"` and `argv[1]=NULL`.

Assembly programs control their own startup. C initialization is manual in
assembly, and the C model selector is disabled while assembly is selected.

The **Terminal** panel at the bottom displays stdout and stderr and accepts
stdin. Reopen it from **View → Panels → Terminal**. While one thread blocks
in `scanf` or `getchar`, another can write to stdout. Waiting for input does
not repeat the instruction. EOF is an explicit terminal event.

The visible window contains the most recent 64 KiB. **Save output** exports
all bytes retained in the log, up to 64 MiB.

## Threads, atomics and waits

The 25 `threads.h` APIs cover creation, join, detach, plain, recursive and
timed mutexes, condition variables, `call_once`, sleep, yield and thread-specific
storage with destructors. Each reused hart gets fresh TLS and inherits the
creator's floating-point environment. Constructors can also start and join threads.

| Resource | Limit |
| --- | --- |
| Harts | 4, with one running thread per hart |
| Thread records awaiting a join | 32 |
| TSS keys | 32 |
| Mutexes | 256 |
| Condition variables | 256 |

With no free hart, `thrd_create` returns `thrd_nomem`. Object IDs include a
generation so that a stale handle cannot refer to a newly created object.

Returning from `main` terminates the process with its result. `thrd_exit` ends
only the calling thread, even when called by the initial thread. When the last
thread exits this way, the process terminates normally with `EXIT_SUCCESS`.
TSS destructors run for up to four passes. Normal process exit skips them.

Platform revision 5 added C17 atomics to I/E profiles without A. Model services
execute each operation indivisibly while keeping the selected ISA unchanged.
Scalar operations support 1, 2, 4, 8 and 16 bytes. Generic operations on
aggregates are limited by available RAM. Interference invalidates the LR/SC
reservations of affected harts.

Revision 6 adds cooperative waits for changes to words, virtual deadlines and
enabled interrupts. Registration rechecks the conditions to avoid missed
wakeups. When all harts wait for a future event, virtual time advances
without executing CPU instructions. History, projects and replay preserve
that advance. To interrupt a wait while debugging, use the command to wake
the selected hart in the execution menu.

## Files in RAM

Open **View → Panels → Program files** to see names, sizes and open
descriptors in the virtual C filesystem. Text and hex previews show up to
4 KiB. **Save file** exports the complete contents in bounded chunks, including
NUL bytes and binary data. The operation protects source files, headers,
captured libraries and project files from overwrites.

Buffered writes appear after `fflush` or `fclose`. Inspecting the panel leaves
the simulated machine unchanged and never opens host files. The panel relies
on the SDK symbol `__rv_fs_nodes`. It cannot infer the same filesystem
layout from an arbitrary ELF without that symbol.

The bundled libc31 uses recursive locks per `FILE`. The file registry has
its own lock. The `fflush(NULL)` scanner uses a try-lock and releases the list
lock during callbacks. Ownership of the `FILE` keeps the node alive until the
scanner reacquires the list lock. The panel bounds reads of malformed names
and pointers and treats names and previews as plain text.

Build recipe 25 adds buffered block I/O and preserves append positions even
for direct `fwrite`. The SDK defaults to `-O2` independently of the optimization
level you choose for your own program.

## Compiler selection

**Automatic (recommended)** normally uses GCC. It switches to the verified
bundled Clang when GCC rejects a valid vector target without M/Zmmul. The
requested profile gains no extra instructions. Selecting GCC explicitly
explains that limitation. Raw assembly goes straight to GNU `as`, while
`.S` files use the selected front end.

Clang 21 must preserve the frame pointer in E-profile vector frames. The SDK
disables auto-vectorization in its internal helpers to avoid a reproducible
RV32/VLEN65536 problem. Intrinsics and auto-vectorization remain available
to user programs. Build manifests record the decisions and flags.

## TLS, debugging and conversions

Each hart initializes static TLS before constructors run. GDB can inspect
`_Thread_local` variables in 32-bit and 64-bit I/E profiles built with GCC or
Clang across the supported harts. Queries leave state and history intact.
Studio rejects an ELF inconsistent with its TLS template before replacing
the loaded program. The reserved `p_paddr` field of `PT_TLS` is distinct from
the load address of `PT_LOAD`.

The I/O adapters optimize decimal division by 1e9, preserve the floating-point
environment and retain an exact integer fallback. The Clang helper preserves
intermediate assembly bytes, including non-UTF-8 comments emitted by LLVM.
