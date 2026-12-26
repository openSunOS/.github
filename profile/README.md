<p align="center">
  <img src="https://raw.githubusercontent.com/openSunOS/.github/main/assets/opensun-wordmark.png" alt="OpenSun" width="720">
</p>

<p align="center"><b>An independent operating system, forged from illumos.</b></p>

<p align="center">
  <a href="https://opensunos.github.io">Website</a> ·
  <a href="https://opensunos.github.io/#status">Status</a>
</p>

---

OpenSun is an open source operating system built on the **illumos** kernel and userland, the open descendant of
the OpenSolaris code base. It is **not a Linux distribution**. Every OpenSun system package is compiled from a
pinned illumos-gate commit by our own build pipeline and published by the `opensun` IPS publisher.

### 🔥 Where we are

| | Milestone |
| --- | --- |
| ✅ | illumos compiles from source: clean nightly build, no build, ABI or packaging errors |
| ✅ | OpenSun package repository: 559 packages, publisher `opensun`, version 2026.1.0.0 |
| 🔨 | First installation ISO (Distribution Constructor) |
| ⏳ | Boot, install and reboot testing on QEMU/KVM |

There are no downloads yet: the first ISO is still being built and tested.

### Built with

ZFS · DTrace · zones · IPS · the illumos loader. Project tooling is written in Shell, Rust, C++ and Zig.

---

<sub>OpenSun is built on <a href="https://illumos.org">illumos</a> (CDDL and other open source licenses; upstream
copyright notices are preserved). It is an independent project, not affiliated with Oracle Corporation, the former
Sun Microsystems, the illumos project or OpenIndiana.</sub>
