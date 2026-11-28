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

### The installer (easiest)

1. Download `TIEFighter-Recomp-Installer-windows-x64.exe`: from the
   [releases](https://github.com/sp00nznet/tiefighter-recomp/releases) once there is one, until then from the newest run
   of the [installer workflow](https://github.com/sp00nznet/tiefighter-recomp/actions/workflows/installer.yml) (signed
   in to GitHub, under **Artifacts**).
2. Open it. It finds your game in Steam, or you point it at the folder.
3. Press **Build my recomp**, and when it's done, **Play**.

The first build should take about half an hour and 1 to 2 GB, plus installing
what it needs (Python, and Visual Studio's Build Tools, about 3 GB more;
Windows asks for permission once). That is an estimate: X-Wing vs TIE Fighter,
two executables on the same host, took 67 minutes from a clean Windows VM with
8 threads. The installer isn't signed yet: SmartScreen asks first (**More
info**, then **Run anyway**).

### The setup script

1. Download this repository (the green **Code** button, then **Download ZIP**)
   and unzip it somewhere with 2 GB free.
2. Double-click **`Setup.cmd`**.
3. Play with `TIE Fighter (recomp)` in that folder.

The script asks before installing anything, finds the game in Steam
(`Setup.cmd -GameDir <folder>` names it; `-Yes` answers yes to everything),
copies it into `game\`, removes the SteamStub DRM from your copy, catalogs, lifts and builds it,
and makes the shortcut. A rerun skips finished steps; if it stops, it says why
in one sentence, and the details are in `setup.log`.

### Step by step

You need:

- Visual Studio 2022 (any edition, or the Build Tools) with the C++ x86 tools;
  CMake and Ninja come with them;
- Python 3.10 or later with `pefile`, `capstone` and `cryptography`
  (`py -3 -m pip install pefile capstone cryptography`);
- [pcrecomp](https://github.com/sp00nznet/pcrecomp), cloned beside this
  folder (`..\pcrecomp`).

1. Copy the Steam folder `STAR WARS Tie Fighter/remastered` into `game/`.
2. Remove the SteamStub DRM from your copy with pcrecomp's `steamstub.py`,
   which decrypts the code with the key the stub carries (statically: nothing
   is run):
   ```
   mkdir work
   py -3 ..\pcrecomp\tools\drm\steamstub.py game\TIE95.EXE work\tie95.exe
   ```
   It prints:
   ```
   SteamStub 3.x (signature 0xC0DEC0DF): app 355250, header 0x006B5220
     .text 0x00401000+0xDAA00 decrypted (AES-256-CBC); OEP 0x004CC220
   wrote work\tie95.exe
   ```
3. Catalog and lift it:
   ```
   py -3 ..\pcrecomp\tools\disasm\disasm32.py work\tie95.exe -o work\functions.json
   py -3 run_lift.py --all
   ```
4. Build: `build.cmd` (Visual Studio 2022, x86 tools).
5. Run: `build\tierecomp.exe --run`

Usual trip-ups: `py` is the Python launcher; if only `python` answers, use
that. The Microsoft Store's `python` alias opens the Store instead of running
Python (turn it off in Settings, Apps, Advanced app settings, App execution
aliases). A new install changes PATH only in a new window.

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
| Version recompiled | the Steam edition's `TIE95.EXE` (Windows 95, 1998), with its SteamStub removed (pcrecomp's `steamstub.py`) |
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
