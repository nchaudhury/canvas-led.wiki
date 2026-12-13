# Importing from SignalRGB

SignalRGB uses the same 320×200 canvas, so your devices, fans and strips keep their places, shapes and names.

## The easy way

Run [`setup.cmd`](Installation-and-Setup#the-setup-script). It imports your layout if SignalRGB is on this PC, [Python](https://www.python.org) is installed and there is no `canvas-led.cfg` yet.

## By hand

With OpenRGB running and Canvas LED closed ([tray icon](Using-the-Canvas#the-tray) → **Exit**), run this in the [source](https://github.com/nchaudhury/canvas-led) folder:

```
python tools/import_signalrgb.py
```

It writes `canvas-led.cfg` in that folder. If your exe is elsewhere, add the path: `python tools/import_signalrgb.py "D:\Canvas LED\canvas-led.cfg"`. An existing [file](Configuration-File) is kept as `canvas-led.cfg.bak`.

## Good to know

- It prints what it did with each device. Anything it could not match is placed automatically, so [drag it into place](Using-the-Canvas#change).
- SignalRGB's effects do not come along. You start with [Sweep](Effects), in the colors of SignalRGB's *Side to Side* effect.
- Angles are rounded to the nearest 90°.
- The Razer DeathAdder V3 Pro is always skipped. Place it yourself.
- SignalRGB can stay installed, but [must not run](Hardware-and-OpenRGB#one-app-at-a-time) at the same time.

**See also:** [How fans and strips are stored](Configuration-File#shape-lines) · [What appears on the canvas](Hardware-and-OpenRGB#what-appears-on-the-canvas)
