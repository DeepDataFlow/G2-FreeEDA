# G2-FreeEDA

Open-source EDA tools, prebuilt for [G2](https://github.com/DeepDataFlow/G2), the
AI-assisted chip design workflow from DeepDataFlow. One tarball per release
(`G2-FreeEDA-<version>.tar.gz`, under [Releases](../../releases)), unpacked next to G2
as `free/`. Every tool is self-contained: its shared libraries are in its own `lib/`,
nothing has to be installed on the host.

## Install

Use the G2 installer (see the G2 release's `INSTALL.txt`), or by hand:

    sha256sum -c G2-FreeEDA-2026.11.1.tar.gz.sha256
    tar -C <install dir>/G2 -xzf G2-FreeEDA-2026.11.1.tar.gz      # -> <install dir>/G2/free

Host: Linux x86-64, glibc 2.35 or newer (Ubuntu 22.04+, RHEL 10). Per-tool details:
`free/SUPPORTED_PLATFORMS.html`. KLayout (GDS stream-out) is not included: install it
from your distribution (`apt install klayout`) or [klayout.de](https://www.klayout.de/build.html).

## Contents of 2026.11.1

| Tool | Version | Upstream | License | G2 changes |
|---|---|---|---|---|
| OpenROAD | 3a1ed87041 | [The-OpenROAD-Project/OpenROAD](https://github.com/The-OpenROAD-Project/OpenROAD) | BSD-3-Clause; the binary contains OpenSTA, so as a whole GPL-3.0 | 13 commits on upstream b1e05d782f (2026-11-08) |
| OpenSTA | 3.1.0 (aed634c0) | [The-OpenROAD-Project/OpenSTA](https://github.com/The-OpenROAD-Project/OpenSTA) | GPL-3.0 | 3 commits on upstream 49b86c95 (2026-10-15) |
| Yosys | 0.70+G2 (c98f7e5cd) | [YosysHQ/yosys](https://github.com/YosysHQ/yosys) | ISC (binary linked with GNU readline: GPL-3.0) | 4 commits on v0.70: `autoname -maxlen`, `g2_legal_ports`, sv-elab |
| Verilator | 5.050 | [verilator/verilator](https://github.com/verilator/verilator) | LGPL-3.0 or Artistic-2.0 | none |
| Magic | 8.3.669 | [RTimothyEdwards/magic](https://github.com/RTimothyEdwards/magic) | BSD-style (Regents of the University of California) | relocatable start scripts |
| Netgen | 1.5.322 (e1528a7) | [RTimothyEdwards/netgen](https://github.com/RTimothyEdwards/netgen) | GPL-1.0 | relocatable start scripts |

Bundled libraries (in each tool's `lib/`) keep their own licenses: GNU readline 8.0
(GPL-3.0), Tcl/Tk 8.6 (BSD-style), ncurses, libedit, libffi, zlib, X11 / xcb, freetype,
fontconfig and others (MIT / BSD / zlib style). License texts: `licenses/` in this
repository and the `LICENSE` / `COPYING` file in each tool's directory.

## Source code

For the GPL and LGPL parts, the corresponding source of every binary in a release is
attached to that release as `G2-FreeEDA-<version>-src.tar.gz`: the exact source tree
of each tool including the G2 changes (also as patch files on the upstream commit),
and the source of the bundled GPL libraries. It is kept for at least three years after
the release. Questions: york.wu@deepdataflow.com.

## License

This repository and its releases are a collection; each tool keeps its own license
(table above, `licenses/`). There is no license for the collection as a whole.
G2 itself is a separate download with its own terms.
