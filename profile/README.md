<div align="center">
  <img src="https://github.com/NobleOS/.github/blob/main/logo.png" alt="NobleOS Logo" width="190" style="border-radius: 1.15rem;"/>
  <br/>

  <img src="https://img.shields.io/badge/platform-amd64-darkslateblue.svg" alt="Platform"/>
</div>

NobleOS is an operating system compatible with Windows applications and drivers. It aims at a Windows 10-style NT base with a Windows 7 style look, for x86-64 machines with UEFI.

NobleOS is a fork of [ReactOS](https://reactos.org), and is built on decades of work by the ReactOS contributors. Wine-derived code comes from the [Wine project](https://www.winehq.org).

## Repositories

| Repository | What it holds |
| --- | --- |
| [nobleos](https://github.com/NobleOS/nobleos) | The operating system: kernel, HAL, drivers, Win32 subsystem, DLLs, SDK, programs and tests. Start here. |
| [.github](https://github.com/NobleOS/.github) | Contributing guide, security policy and issue templates shared by every repository. |

## How NobleOS is built

- Code is written by IASoft engineers working with Claude. Every change is reviewed, tested, and comes with evidence.
- [AI-Human-Map.md](https://github.com/NobleOS/nobleos/blob/main/AI-Human-Map.md) shows who wrote the code: ReactOS Contributors, Claude, or IASoft Engineers.
- Builds use clang-cl and CMake in a pinned container image. Every pull request is built, booted in QEMU on BIOS and UEFI, and run through the regression test suite.

## Contributing and security

- Bug reports, test cases and documentation are welcome: see [CONTRIBUTING.md](https://github.com/NobleOS/.github/blob/main/CONTRIBUTING.md).
- Report vulnerabilities privately: see [SECURITY.md](https://github.com/NobleOS/.github/blob/main/SECURITY.md).

## Licence

NobleOS is free software. Most of it is licensed under the GNU General Public License, version 2 or later. Wine-derived code is under the GNU Lesser General Public License, version 2.1 or later, and some parts use other licences recorded in their files. See each repository for details.
