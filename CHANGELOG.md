# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses
[SemVer](https://semver.org/).

## [Unreleased]

### Added
- `Setup.cmd` (`tools/setup.ps1`): from a download to a build in one
  double-click. It checks the tools and asks before installing any, copies the
  game from Steam into `game\`, removes the SteamStub DRM, catalogs, lifts and
  builds, and leaves `TIE Fighter (recomp)`. A rerun skips finished steps.
- `launcher/launcher.json` and an installer workflow for recomp-launcher, run
  on pushes to master and on `v*` tags.
- TIE Fighter's Windows 95 executable (the Steam edition, SteamStub removed
  with Steamless) lifted on X-Wing's host and remaster: it boots and plays the
  intro.
- Flight: Combat Chamber mission 1 (TIE Fighter Combat #1: Gunnery) in the
  TIE cockpit.
- High-resolution 3D: TIE's Direct3D mode, drawn at the window's resolution.

### Changed
- The SteamStub DRM is removed with pcrecomp's `tools/drm/steamstub.py`
  instead of Steamless, so nothing outside the toolkit is needed.
- `--keys` scripts take 512 steps, and shots queue so a burst keeps every
  frame; the README has a hero GIF.
- The CD music is played by the host (`music.c`, from xvt-recomp), decoding
  `Music\TrackNN.ogg` with the game folder's `libvorbisfile-3.dll`, instead of
  the Steam edition's `MUSIC.dll`, whose player thread raced the game's stop
  and play. Before that, the music DLL was called by one thread at a time.
- README in the house order (What the remaster adds, Getting Started, Status,
  Screenshots, Documentation, License); `CHANGELOG.md` and `CONTRIBUTING.md`
  added; the roadmap says what is out of scope.

### Fixed
- The game no longer thinks every key is held down on a PC that has been up
  for 25 to 50 days.
- softdd: text and pictures the game draws with GDI on an 8-bit surface get
  the current palette. The surface kept the colors it was made with, often
  from before the palette was set. Found by
  [@CodaLilitari](https://github.com/CodaLilitari) (sp00nznet/swgb-recomp#8).
- The developers' monochrome-adapter debug print returns at once; it wrote
  into memory that on Windows is the system's.
- From XvT: `SuspendThread` keeps the machine lock; a frame the game does not
  clear starts cleared; a screenshot of a still screen is taken as it stands.
- Textures: a new surface never matches a freed one's cached picture (from
  xwa2).
