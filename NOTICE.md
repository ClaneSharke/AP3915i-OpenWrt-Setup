# Third-party components

The app's own code is proprietary (see `LICENSE`). The following third-party components are included in
the built `AP3915i Setup.exe` and its packages. Each keeps its own licence; the licence text is inside
each wheel (`*.dist-info`) or at the linked project. This summary is for convenience only.

## OpenWrt firmware images (`firmware/`)

| File | Original file name |
|------|--------------------|
| `ram.itb` | `openwrt-25.12.6-ipq40xx-generic-extreme-networks_ws-ap391x-initramfs-uImage.itb` |
| `sysupgrade.bin` | `openwrt-25.12.6-ipq40xx-generic-extreme-networks_ws-ap391x-squashfs-sysupgrade.bin` |

Unmodified official release files from the OpenWrt project, redistributed under the terms of their licences
(mainly the GNU GPL version 2; the images contain many components, each under its own licence).

- Download location and checksums: https://downloads.openwrt.org/releases/25.12.6/targets/ipq40xx/generic/
- Complete corresponding source code: https://git.openwrt.org/openwrt/openwrt.git (release `v25.12.6`)
  and the OpenWrt package feeds for that release
- Licensing information: https://openwrt.org/license

The SHA-256 of both images is pinned in `setup_ap.py` and checked before every run (see `firmware/SOURCES.txt`).

## Python packages (`wheels/`, bundled in the exe)

| Package | Version | Licence |
|---------|---------|---------|
| paramiko | 4.0.0 | LGPL-2.1 |
| cryptography | 50.0.2 | Apache-2.0 or BSD-3-Clause |
| bcrypt | 5.0.0 | Apache-2.0 |
| PyNaCl | 1.6.2 | Apache-2.0 |
| cffi | 2.1.1 | MIT |
| pycparser | 3.12 | BSD-3-Clause |
| invoke | 3.0.3 | BSD-2-Clause |

## Build tools (`build/wheels/`, used to build the exe)

| Package | Version | Licence |
|---------|---------|---------|
| PyInstaller | 6.22.3 | GPL-2.0 with a bootloader exception that permits distributing built programs under any licence |
| pyinstaller-hooks-contrib | 2026.10 | Apache-2.0 / GPL-2.0 |
| altgraph | 0.17.5 | MIT |
| pefile | 2024.8.26 | MIT |
| packaging | 26.3 | Apache-2.0 or BSD-2-Clause |
| pywin32-ctypes | 0.2.3 | BSD-3-Clause |
| setuptools | 84.2.1 | MIT |

## Runtime bundled in the exe

- Python (https://www.python.org) - Python Software Foundation License
- Tcl/Tk (https://www.tcl.tk) - BSD-style licence

paramiko is LGPL-2.1. Its unmodified source is available from https://github.com/paramiko/paramiko (tag 4.0.0)
and on request from the author, together with what is needed to use the application with a modified paramiko.

## Trademarks

Extreme Networks and AP3915i are trademarks of Extreme Networks, Inc. OpenWrt is a trademark of the OpenWrt
project / Software Freedom Conservancy. They are used only to identify compatible hardware and software.
This project is not affiliated with either.
