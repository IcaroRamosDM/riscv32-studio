# ISA profile limits

RISC-V Studio uses a functional model to execute programs, inspect machine
state and replay history. The selected extensions determine which instructions
and registers are available to the program.

## Timing, memory and resources

- **Zkt and Zvkt** describe data-independent execution timing for specific
  instructions. Studio counts virtual steps. Wall-clock time on the host
  also depends on its operating system and libraries.
- **RVWMO and Ztso** describe memory ordering. The scheduler runs harts
  serially, so you can inspect fences, atomic operations and reservations.
  Hardware with write buffers and speculative reordering can produce other
  sequences.
- **Ssqosid** exposes the resource identifiers in `srmcfg`. The model excludes
  bandwidth contention and external QoS controllers.
- **Zicbop, Zihintntl and Zihintpause** allow the model to process hints
  without affecting cache state or power consumption. A spurious wakeup
  can end a **Zawrs** wait immediately.

## Pointers and seeds

On RV64, **Sspm and Supm** use `Smnpm` and `menvcfg.PMM` for S/HS, and
`Ssnpm` and `senvcfg.PMM` for U. In an MU system, `menvcfg.PMM` also
controls U. The `henvcfg.PMM` field controls VS. Software saves and restores
the `senvcfg` context for VU. There is no `vsenvcfg` CSR at `0x20a`. Pointer
masking depends on the enabled mechanism and is available only on RV64.

**Zkr** samples the host system. Studio applies the ES16 format and USEED/SSEED
permissions. History records each effective read so that stepping back,
replaying or reopening a project reproduces the original value. This
simulation cannot measure the entropy of a physical generator.

## Counters, permissions and history

Unimplemented HPM counters may read as zero (WARL). OF bits expose the overflow
interface. Unimplemented indirect selectors can trap in cases the architecture
reserves or leaves unspecified.

Before modifying RAM, `cbo.zero` checks permissions across the entire block.
The ISA leaves some mixed PMP permission cases undefined. If a change in
semantics prevents replay, open the project with the engine version that
recorded it. Studio preserves the original file.

## References

See the RISC-V specifications for
[scalar cryptography](https://docs.riscv.org/reference/isa/v20260120/unpriv/scalar-crypto.html),
[vector cryptography](https://docs.riscv.org/reference/isa/v20260120/unpriv/vector-crypto.html),
[RVWMO](https://docs.riscv.org/reference/isa/v20260120/unpriv/rvwmo.html),
[Ztso](https://docs.riscv.org/reference/isa/v20260120/unpriv/ztso-st-ext.html),
[pointer masking](https://docs.riscv.org/reference/isa/v20260120/priv/zpm.html),
[the hypervisor extension](https://docs.riscv.org/reference/isa/v20260120/priv/hypervisor.html)
and [indirect CSRs](https://docs.riscv.org/reference/isa/v20260120/priv/indirect-csr.html).
