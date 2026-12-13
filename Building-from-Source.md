# Building from Source

You need [Zig](https://ziglang.org) and nothing else.

```
winget install zig.zig
./build.ps1           # about 110 KB, uses an OpenRGB you installed
./build.ps1 -Bundle   # about 15 MB, with OpenRGB inside
```

`-Bundle` downloads fixed versions of OpenRGB and PawnIO and checks their hashes ([licenses](https://github.com/nchaudhury/canvas-led/blob/main/THIRD-PARTY.md)).

## Test

```
./build.ps1 -Test; build/test_crt.exe   # effects, presets and layout files
python tools/mock_openrgb.py 15         # a fake OpenRGB, to run the app without hardware
```

Close OpenRGB before you start the fake one, then run Canvas LED. It checks every packet for 15 seconds.

## Releases

GitHub Actions builds and tests every pull request. A push to `main` replaces the `latest` release. A `v*` tag makes a numbered one, which never changes.

To check a [download](Installation-and-Setup#install), compare it with `SHA256SUMS.txt`, or prove it was built from this source:

```
gh attestation verify canvas-led.exe --repo nchaudhury/canvas-led
```

## What is where

| Path | Contents |
|---|---|
| `src/main.c` | The whole app |
| `src/crt.c` | Startup code for [Windows' own C runtime](How-It-Works#why-it-stays-light) |
| `setup.ps1` | The [setup script](Installation-and-Setup#the-setup-script) |
| `tools/` | The [SignalRGB import](Importing-from-SignalRGB) and the tests |

**See also:** [How It Works](How-It-Works) · [Configuration File](Configuration-File)
