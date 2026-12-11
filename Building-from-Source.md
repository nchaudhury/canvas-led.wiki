# Building from Source

The whole app is one C file, `src/main.c`, plus an icon resource. It builds with **Zig**'s bundled clang; there are no other dependencies.

## Build

```
winget install zig.zig
./build.ps1           # ~160 KB exe; uses an OpenRGB you installed
./build.ps1 -Bundle   # ~15 MB standalone exe, as released
```

`build.ps1` compiles the icon (`src/canvas-led.rc`) and the source, links against the standard Windows libraries (user32, gdi32, ws2_32, comdlg32, advapi32, shell32), and prints the exe size. Flags: `-O2 -s` (optimized for speed, stripped), `-std=gnu17`, target `x86_64-windows-gnu`, GUI subsystem.

### The standalone exe

`-Bundle` downloads OpenRGB 1.1 and PawnIO 2.2.0 at pinned versions and checks their SHA-256 hashes. It keeps only the files `OpenRGB --server` loads, compresses them with Windows' own `cabinet.dll`, and embeds them in the exe. Licenses for the bundled parts are in [THIRD-PARTY.md](https://github.com/nchaudhury/canvas-led/blob/main/THIRD-PARTY.md).

## Test without hardware

`tools/mock_openrgb.py` is a fake OpenRGB SDK server. It serves a keyboard, a mouse, an ARGB controller, a motherboard and a mousepad, and checks every packet Canvas LED sends:

```
python tools/mock_openrgb.py 15     # run for 15 seconds
```

It asserts that every `UPDATELEDS` payload is well formed and that its color count matches the controller, handles `RESIZEZONE`, and prints packets received and frame rate per controller. It exits non-zero if any check fails.

Close the real OpenRGB first, since both use port 6742.

## CI and releases

Every pull request and push to `main` runs GitHub Actions on Windows. It builds the standalone exe, checks that the Python tools compile, runs the app against `mock_openrgb.py` for 15 seconds, and checks that the bundled OpenRGB unpacks and starts its SDK server.

A push to `main` then replaces the rolling `latest` pre-release. Pushing a `v*` tag publishes a numbered release. Both carry `canvas-led.exe`, a zip and `SHA256SUMS.txt`.

## Project layout

| Path | Contents |
|---|---|
| `src/main.c` | The whole app: UI, effects, OpenRGB client, config |
| `src/canvas-led.rc`, `.ico` | Window and tray icon, as compressed 16–256 px frames (about 9.5 KB) |
| `build.ps1` | Build script |
| `.github/workflows/` | CI and release pipelines |
| `setup.cmd`, `setup.ps1` | One-click setup |
| `tools/import_signalrgb.py` | SignalRGB layout import |
| `tools/mock_openrgb.py` | Fake OpenRGB server for tests |
| `docs/PLAN.md` | Research notes and design |
| `THIRD-PARTY.md` | Licenses of the software bundled in release builds |

Next: [How It Works](How-It-Works)
