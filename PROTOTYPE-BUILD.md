# ARM64 DLS prototype

This source snapshot contains the earlier opt-in DLS implementation.
It predates the next-based implementation in pull request #91.

Modifications documented 2026-12-19 by the contributor
- README.md and doc/dablin.1 describe the CLI Dynamic Label option.
- src/CMakeLists.txt includes the PAD decoder for the CLI.
- src/dablin.cpp and src/dablin.h add `-T` and print DLS updates to stderr.

The original copyright and license notices remain in the source files.
See COPYING for GPLv3 and fec/LICENSE for the separate FEC license.

Build on 64-bit Linux with CMake, a C/C++ compiler, pkg-config,
libmpg123 development files and libfaad development files:

```sh
cmake -S . -B build -DDISABLE_SDL=1
cmake --build build --target dablin -j2
```

Use `-T` to print DLS to stderr and `-p` for PCM on stdout.
The supplied experimental binary is ARM aarch64 and requires compatible
system libraries. Its build provenance was not independently reproduced.
