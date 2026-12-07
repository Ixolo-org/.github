<p align="center">
  <a href="https://www.ixolo.org">
    <img src="https://raw.githubusercontent.com/Ixolo-org/.github/main/profile/social-preview.png" alt="Ixolo — the OS that stays up when a part goes down" width="100%">
  </a>
</p>

<h1 align="center">Ixolo</h1>

<p align="center">
  <strong>A self-healing, Unix-like operating system built on a microkernel.</strong><br>
  Drivers and system services run as isolated user-space processes. If one fails, it is restarted in place — the rest of the system never notices.
</p>

<p align="center">
  <a href="https://www.ixolo.org">Website</a> ·
  <a href="https://www.ixolo.org/download">Download</a> ·
  <a href="https://www.ixolo.org/docs">Documentation</a> ·
  <a href="https://www.ixolo.org/project">Roadmap</a> ·
  <a href="https://www.ixolo.org/brand">Brand</a>
</p>

---

## Why Ixolo

| | |
|---|---|
| **Heals itself** | A Reincarnation Server watches every driver and service. When one crashes, it is brought back to life without a reboot. |
| **Small enough to read** | The microkernel is roughly 6,000 lines of executable code. You can audit it, teach it and reason about it end to end. |
| **Runs on today's hardware** | x86-64 with SMP, UEFI boot, NVMe with MSI-X, USB 2.0/3.0, 2.5 GbE Ethernet and NX memory protection. |
| **Keeps your data safe** | Metadata journaling in MFS v4: after a hard power-off the file system recovers at mount time, no full fsck required. |
| **Real POSIX** | `*at()` calls, POSIX and `flock` locking, `pread`/`pwrite`, full signal semantics. pjdfstest passes. LLVM/clang 22 toolchain. |
| **Tested on every change** | CI boots the system in QEMU/KVM, on one and two CPUs, and runs the full test suite as a quality gate. |

## Who it is for

- **Servers** that must tolerate driver failures without rebooting the machine.
- **Education**: a real, small, documented system for teaching operating systems with code you can read in full.
- **OS developers**: a modern microkernel lab with SMP, UEFI, QEMU-based CI and a design document for every major subsystem.
- **Desktop** (experimental): a native Wayland compositor with LXQt and Qt 6.

## Try it in five minutes

```sh
qemu-system-x86_64 -m 2G -smp 2 \
  -bios /path/to/OVMF.fd \
  -cdrom ixolo-[VERSION]-amd64.iso
```

Grab the latest ISO from the [download page](https://www.ixolo.org/download) and follow the [zero-to-login guide](https://www.ixolo.org/docs).

## Repositories

| Repository | What it is |
|---|---|
| [`ixolo`](https://github.com/Ixolo-org/ixolo) | The operating system: kernel, servers, drivers, userland and tests. |
| [`website`](https://github.com/Ixolo-org/website) | Source of [www.ixolo.org](https://www.ixolo.org). |
| [`docs`](https://github.com/Ixolo-org/docs) | User guide, admin guide, teaching track and design documents. |
| [`brand`](https://github.com/Ixolo-org/brand) | Logos, Xolo the mascot, colour palette and usage guidelines. |

## Contributing

Ixolo is developed in the open and every kind of contribution counts: code, tests on real hardware, documentation or teaching material.

1. Fork the repository and create a branch for your change.
2. Run the test suite in QEMU before submitting.
3. Open a pull request against `devel`. CI will validate it.
4. We review, iterate and merge.

Please read our [Code of Conduct](https://github.com/Ixolo-org/.github/blob/main/CODE_OF_CONDUCT.md) first. Bugs and ideas go to [Issues](https://github.com/Ixolo-org/ixolo/issues).

## About the name

**Ixolo** joins two ideas. The *-ix* ending belongs to the Unix family — the same one as MINIX and Linux. And *ixolo* comes from *axolotl*: a salamander that regrows limbs, gills and even parts of its heart, just as Ixolo restarts whatever fails.

*Axolotl* is a Nahuatl word. In Mexica mythology the axolotl was a form of **Xólotl**, god of fire and lightning, who transformed into this animal to escape death. Our mascot, **Xolo**, is named after him. [Read the full story →](https://www.ixolo.org/brand)

## Origin and license

Ixolo is derived from [MINIX 3](https://www.minix3.org), the microkernel operating system created by Andrew S. Tanenbaum, and carries that work forward to modern hardware: an x86-64 port, multiprocessor support, UEFI, new drivers and a security audit of the whole tree.

Ixolo is an independent project and is not affiliated with the Stichting MINIX Research Foundation. MINIX and its mascot belong to their respective owners.

The source code is released under the **BSD license**. See [`LICENSE`](https://github.com/Ixolo-org/ixolo/blob/main/LICENSE).
