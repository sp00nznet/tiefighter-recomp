# Star Wars: TIE Fighter — Static Recompilation

Static recompilation of **Star Wars: TIE Fighter** (Totally Games /
LucasArts, 1994), the 1998 Windows 95 edition as sold on Steam, from its
executable (`TIE95.EXE`) to a native 32-bit Windows program, with the same
remaster as the [X-Wing recomp](https://github.com/sp00nznet/xwing-recomp),
which this is a fork of: the two games share an engine.

Built on the [pcrecomp](https://github.com/sp00nznet/pcrecomp) toolchain: its
`disasm32` catalogs the executable, its lifter turns the game's x86 code into
C, and the host runs on its `native32` runtime. It follows the house style
shared by the recomps built on it.
[X-Wing vs TIE Fighter](https://github.com/sp00nznet/xvt-recomp) is
recompiled the same way, on a fork of this host and remaster.

![Flying in the remaster: Direct3D 11 at the window's resolution](docs/screenshots/hero.gif)

## What the remaster adds

As X-Wing's (see [its README](https://github.com/sp00nznet/xwing-recomp#what-the-remaster-adds)):
a Direct3D 11 window (F11 fullscreen, F12 scaling, F10 settings, kept in
`build\tie.ini`), the game's 3D hardware mode at the window's resolution, HD
texture replacement (`mods\textures`), mod files (`mods\files`), and flying
with a pad, the mouse or the arrow keys.

## Getting Started

You need **your own copy** of the Steam edition of *Star Wars: TIE Fighter*:
its folder `STAR WARS Tie Fighter/remastered`, which holds the Windows 95 game
(`TIE95.EXE`). Nothing from the game is in this repository or downloaded for
you; everything is built on your machine from your copy.

You also need:

- Visual Studio 2022 (any edition, or the Build Tools) with the C++ x86 tools,
  CMake 3.20 or later and Ninja;
- Python 3 with the `capstone` module;
- [pcrecomp](https://github.com/sp00nznet/pcrecomp), cloned beside this
  folder (`..\pcrecomp`);
- [Steamless](https://github.com/atom0s/Steamless), to unwrap the SteamStub
  DRM from your copy.

### Step by step

1. Copy the Steam folder `STAR WARS Tie Fighter/remastered` into `game/`.
2. Unwrap the SteamStub DRM from your copy with Steamless and put the result
   at `work/tie95.exe`:
   ```
   Steamless.CLI.exe game\TIE95.EXE
   copy game\TIE95.EXE.unpacked.exe work\tie95.exe
   ```
3. Catalog and lift it:
   ```
   py -3 ..\pcrecomp\tools\disasm\disasm32.py work\tie95.exe -o work\functions.json
   py -3 run_lift.py --all
   ```
4. Build: `build.cmd` (Visual Studio 2022, x86 tools).
5. Run: `build\tierecomp.exe --run`

### Test switches

The test switches are X-Wing's (`--keys`, `--shot`, `--watchdog`,
`--sound-log`). [docs/flight_script.txt](docs/flight_script.txt) is the run
that flies Combat Chamber mission 1.

## Status

**No release yet, alpha.** TIE Fighter flies: it boots, plays the intro,
registers a pilot, walks the Imperial concourse, plays the Combat Chamber
briefing and flies mission 1 (TIE Fighter Combat #1: Gunnery) in the TIE
cockpit, in the game's Direct3D mode drawn at the window's resolution. Sound
plays.

| Stage | State |
|---|---|
| Version recompiled | the Steam edition's `TIE95.EXE` (Windows 95, 1998), unwrapped with Steamless |
| Lift | the whole executable (`run_lift.py --all`), from pcrecomp's `disasm32` catalog |
| Intro, pilot registration, Imperial concourse | work |
| Combat Chamber briefing | plays |
| Flight | Combat Chamber mission 1 (TIE Fighter Combat #1: Gunnery) in the TIE cockpit |
| High-resolution 3D | the game's Direct3D mode (display mode 3 in `foption.cfg`), drawn at the window's resolution |
| Sound | effects through DirectSound; the CD music through the host's own player (`src/runtime/music.c`); measured with `--sound-log` |
| Whole missions, the campaign (Tour of Duty) | not checked yet |

[ROADMAP.md](ROADMAP.md) has what comes next.

### How it differs from the original

Everything in [X-Wing's table](https://github.com/sp00nznet/xwing-recomp#how-it-differs-from-the-original), and:

| What | Why |
|---|---|
| The developers' debug print (`sub_00416080`) returns at once | it writes text into the monochrome adapter's memory at 0xB0000, which on Windows is the system's |
| Icons and cursors from the game's executable on disk | read from the mapped image they fault |

## Screenshots

| | |
|---|---|
| ![In flight](docs/screenshots/flight.png) | ![Concourse](docs/screenshots/concourse.png) |
| ![Briefing](docs/screenshots/briefing.png) | ![Intro](docs/screenshots/intro.png) |

## Documentation

- [docs/flight_script.txt](docs/flight_script.txt): the `--keys` test run that flies Combat Chamber mission 1, step by step
- [ROADMAP.md](ROADMAP.md), [CHANGELOG.md](CHANGELOG.md), [CONTRIBUTING.md](CONTRIBUTING.md)

## License

MIT for this repository's own code ([LICENSE](LICENSE)). Star Wars: TIE
Fighter is © Lucasfilm Ltd.; none of its files, and nothing generated from
them, is in this repository ([NOTICE](NOTICE)).
