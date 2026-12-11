# Building from Source

The whole app is one C file, `src/main.c`, plus an icon resource. It builds with **Zig**'s bundled clang; there are no other dependencies.

## Build

```
winget install zig.zig
./build.ps1
```

`build.ps1` compiles the icon (`src/canvas-led.rc`) and the source, links against the standard Windows libraries (user32, gdi32, ws2_32, comdlg32, advapi32, shell32), and prints the exe size. Flags: `-Os -s` (size-optimized, stripped), `-std=gnu17`, target `x86_64-windows-gnu`, GUI subsystem.

## Test without hardware

`tools/mock_openrgb.py` is a fake OpenRGB SDK server. It serves a keyboard, a mouse, an ARGB controller, a motherboard and a mousepad, and checks every packet Canvas LED sends:

```
python tools/mock_openrgb.py 15     # run for 15 seconds
```

It asserts that every `UPDATELEDS` payload is well formed and that its color count matches the controller, handles `RESIZEZONE`, and prints packets received and frame rate per controller. It exits non-zero if any check fails.

Close the real OpenRGB first, since both use port 6742.

## CI and releases

Every pull request and push to `main` runs GitHub Actions on Windows: it builds with `build.ps1`, checks that the Python tools compile, and runs the app against `mock_openrgb.py` for 15 seconds. Pushing a `v*` tag builds the same way and publishes a release zip with `SHA256SUMS.txt`.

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

Next: [How It Works](How-It-Works)
