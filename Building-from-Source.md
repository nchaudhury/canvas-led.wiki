# Building from Source

You need [Zig](https://ziglang.org) and nothing else.

```
winget install zig.zig
./build.ps1           # about 170 KB, uses an OpenRGB you installed
./build.ps1 -Bundle   # about 15 MB, with OpenRGB inside, as released
```

`-Bundle` downloads fixed versions of OpenRGB and PawnIO, checks their SHA-256 hashes, and keeps only the files the server needs. Their licenses are in [THIRD-PARTY.md](https://github.com/nchaudhury/canvas-led/blob/main/THIRD-PARTY.md).

## Test

**Effects, presets and layout files:**

```
mkdir build   # if it is not there yet
zig cc -std=gnu17 -target x86_64-windows-gnu tools/test_fx.c -o build/test_fx.exe -luser32 -lgdi32 -lws2_32 -lcomdlg32 -ladvapi32 -lshell32
build/test_fx.exe
```

**The app without hardware:** close OpenRGB, start this fake server, then run Canvas LED. It checks every packet for 15 seconds.

```
python tools/mock_openrgb.py 15
```

## Releases

GitHub Actions builds and tests every pull request. A push to `main` replaces the `latest` release, and a `v*` tag makes a numbered one. [Check a download](Installation-and-Setup#install) with its hash or its build proof.

## What is where

| Path | Contents |
|---|---|
| `src/main.c` | The whole app |
| `build.ps1` | The build |
| `setup.cmd`, `setup.ps1` | The [setup script](Installation-and-Setup#the-setup-script) |
| `tools/` | The [SignalRGB import](Importing-from-SignalRGB) and the tests |
| `docs/PLAN.md` | Design notes |

**See also:** [How It Works](How-It-Works)
