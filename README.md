# Tribes Reborn

Tribes 2 on a modern engine. Tribes Reborn runs Tribes 2's maps, weapons, vehicles and
game modes on the open-source [Torque 3D](https://github.com/TorqueGameEngines/Torque3D)
engine, with a modern renderer (OpenGL or Direct3D 11), bots, and dedicated servers for
Windows and Linux.

**This is a technical preview.** Expect bugs, and please report them.

**[Download and setup guide →](https://tribesreborn.github.io/TribesReborn/)**

## What you need

Tribes Reborn contains no Tribes 2 files. You need your own copy of Tribes 2 (it was
released for free). Copy its `GameData` folder next to Tribes Reborn, or copy Tribes Reborn
into your Tribes 2 folder. Tribes 2's own files are never changed. The
[setup guide](https://tribesreborn.github.io/TribesReborn/#start) has the details, and each
download includes a README.

| | |
|---|---|
| Windows | Windows 10 or 11, 64-bit |
| Linux | 64-bit x86, Ubuntu 24.04 / Fedora 39 / Debian 13 or newer |
| Graphics | OpenGL 3.3 or Direct3D 11 |

Downloads are on the [Releases](https://github.com/TribesReborn/TribesReborn/releases) page.
Each preview build only plays with the same build, so use the newest one.

## Reporting problems

- Bugs and ideas: [open an issue](https://github.com/TribesReborn/TribesReborn/issues/new/choose).
  The form asks for what we need.
- After a crash on Windows, the game saves a report in a `MiniDump` folder. Please don't
  attach it to a public issue, because it can contain details from your PC. See
  [CONTRIBUTING.md](CONTRIBUTING.md#crash-reports) for where to send it.

Please read [CONTRIBUTING.md](CONTRIBUTING.md) first, especially the clean-room rule:
describe what you see in the game, and never post or link original Tribes 2 engine code
or decompiled code.

## Source code

Not public yet. The plan is to open-source the engine once the preview builds have settled.

## Licences

Tribes Reborn is built on Torque 3D (MIT). Licences for the engine and the libraries it
uses ship with each build in the `licenses` folder.

Tribes and Tribes 2 are trademarks of their respective owners. Tribes Reborn is a fan
project, not affiliated with or endorsed by them.
