# SwitchRecomp Launcher — general Switch game recompiler & launcher

The general-purpose fork of the SwitchRecomp launcher work: one app that
**recompiles any Nintendo Switch game you own** into a native macOS, Windows
or Linux build and launches it, with every runtime setting in its GUI.
Built on [Switch2RECOMP](https://github.com/nvd123-YT/Switch2RECOMP) (branch
`feat/macos-remeat` of the MZ Labs SwitchRecomp fork, AGPLv3 — see
`engine/NOTICE.txt`; credit and startup screen stay). For a ready-made
single-game release see [ReMeat](https://github.com/nvd123-YT/ReMeat); for the
per-game packaging template see [SWITCH-RECOMP](https://github.com/nvd123-YT/SWITCH-RECOMP).

**You need your own dump of each game.** No game data, keys or firmware are in
this repo or its releases.

## Use it

1. Download `SwitchRecomp-launcher-*` for your OS from the
   [latest release](https://github.com/nvd123-YT/SwitchRecomp-Launcher/releases)
   and unzip it anywhere (macOS: `SwitchRecomp.app`).
2. **Recompile a game**: select the `+` tile, press Enter/click, and pick the
   folder with `exefs/` + `romfs/` inside (extract your NSP with hactool and
   your `prod.keys` first), or an `.nro`. The launcher runs the bundled engine
   with your system compiler (clang on macOS; gcc/mingw download helpers are
   detected on Linux/Windows) and puts the result in `games/`.
3. **Play**: select the game's tile and press Enter (or click it).
   Right-click / `+` opens its Options. Mouse, keyboard (arrows/WASD + Enter)
   and controller all work — no gamepad required.
4. Drop other finished builds into `games/` anytime; they appear as tiles.

## Per-game settings (Options page, stored in `<game>.ini`)

Console mode (handheld/TV), fullscreen, internal resolution 0.5×–8×, dynamic
resolution, shadows, frame rate limit, frame generation, VSync, aspect ratio
(keep/fill/stretch), language, game memory, **keyboard bindings** (press a key
to bind each button; arrows-as-stick toggle; reset to defaults), mods on/off,
**emulator mods/saves** (borrow Ryujinx/Eden RomFS mods and account saves),
rewind snapshots. Save states (F9/F10, Shift+F10 rewind) work in every game.

## What's in the bundle (and in CI)

Every release/CI artifact is self-contained: the tool binary, its SDL2/ttf/image
libraries (macOS: rewritten to `@rpath` inside the bundle; Windows tool is
statically linked), `tool/fonts/`, `bin/` runtimes for the platform, the full
engine sources (`switchrecomp.py` + `runtime/`) the Recompile button needs,
and an empty `games/` (with `games/Frameworks/` on macOS so dropped-in game
builds find SDL2). CI builds all three platforms on every push
(`scripts/package_launcher.py` does the staging).

Build one yourself:

```sh
git clone --recurse-submodules https://github.com/nvd123-YT/SwitchRecomp-Launcher.git
cd SwitchRecomp-Launcher
# tool + runtime for your OS (see engine/tool/build_tool_*.sh), then e.g.:
python3 scripts/package_launcher.py --platform macos \
  --tool <built tool> --runtime engine/bin/runtime_macos_sdl2 \
  --libdir <dir with libSDL2*.dylib> --engine engine \
  --out dist/SwitchRecomp-launcher-macOS.zip
```

## License

AGPLv3 with MZ Labs' additional terms (see `engine/LICENSE.txt` /
`engine/NOTICE.txt`). Games recompiled with this belong to their respective
owners; unofficial fan tooling for owners of the originals, not affiliated
with Nintendo, MZ Labs, Ryujinx or Eden.
