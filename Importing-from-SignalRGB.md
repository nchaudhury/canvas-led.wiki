# Importing from SignalRGB

SignalRGB uses the same 320×200 canvas, so a layout carries over 1:1, including ARGB fan and strip components with their LED shapes and channel lengths.

## Automatic

`setup.cmd` imports your layout on its own when SignalRGB is installed, Python is available and there is no `canvas-led.cfg` yet.

## By hand

With **OpenRGB running** (SDK server on) and **Canvas LED closed**, from the [source folder](https://github.com/nchaudhury/canvas-led):

```
python tools/import_signalrgb.py
```

To write somewhere other than the default `canvas-led.cfg` next to the exe:

```
python tools/import_signalrgb.py path\to\canvas-led.cfg
```

## What it does

1. Reads SignalRGB's settings from the registry (`HKCU\Software\WhirlwindFX\SignalRgb`).
2. Matches each SignalRGB device to an OpenRGB controller, first by USB VID/PID, then by serial.
3. Writes:
   - one item per OpenRGB zone, placed where SignalRGB had the device,
   - ARGB channel **components** (fans, strips) with their LED shapes, as `shape` lines,
   - the current effect's colors and brightness.

Fans and strips you named in SignalRGB keep their names, so the canvas shows labels like *Top Intake* and *Front Up Strip*.

![An imported layout with fans and strips](images/main-window.png)

## After importing

- Open Canvas LED and check each device lines up. Move anything that did not match.
- Devices that OpenRGB does not report are skipped.
- SignalRGB can stay installed, but it must not run at the same time. See [Hardware and OpenRGB](Hardware-and-OpenRGB).

Next: [Configuration File](Configuration-File)
