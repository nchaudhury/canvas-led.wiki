# Troubleshooting

Start with the probe; it checks the usual causes and changes nothing:

```
setup.cmd -Probe
```

Then run `setup.cmd` to fix whatever it reports.

## The header says "OpenRGB offline · retrying"

Canvas LED cannot reach the SDK server on `127.0.0.1:6742`.

- Make sure OpenRGB is installed in `C:\Program Files\OpenRGB\`. Canvas LED starts it from there once per session.
- If you start OpenRGB yourself, enable **SDK Server** (or start it with `--server`).
- Check nothing else is using port 6742.

## The canvas is empty: "Start OpenRGB with its SDK server enabled…"

OpenRGB is not running or its server is off. See above.

## Some devices are missing

- **RAM or motherboard zones:** OpenRGB must run **as administrator** with **PawnIO** installed. See [Hardware and OpenRGB](Hardware-and-OpenRGB#ram-motherboards-and-smbus).
- **A USB device:** another RGB app has it. Close SignalRGB, iCUE, Synapse and the rest.
- **Not in OpenRGB at all:** OpenRGB does not support that model yet. Canvas LED can only show what OpenRGB reports.
- Scroll the device list: a device may be **hidden**. Select it and press **Show**.

## LEDs flicker or show the wrong colors

Two programs are driving the same device. Usual causes:

- another RGB app running in the background,
- **two OpenRGB instances** (one normal, one elevated),
- two copies of Canvas LED running.

`setup.cmd` closes the rivals and leaves exactly one elevated OpenRGB.

## A UAC prompt appears every time

Canvas LED launches OpenRGB elevated when it is not already running. Register the scheduled task in [Installation and Setup](Installation-and-Setup#start-openrgb-as-admin-at-login-without-a-uac-prompt) to start it at login without a prompt.

## An ARGB strip has the wrong number of LEDs

Select it and press `+` / `−` (Shift for steps of 10). The buttons only appear when OpenRGB allows the zone's length to be changed.

## I closed the window but the LEDs are still on

That is intended: **X** hides Canvas LED to the tray. Right-click the tray icon and choose **Exit** to quit.

## The layout is messed up

Close Canvas LED, then delete or rename `canvas-led.cfg` to start fresh, or re-run the [SignalRGB import](Importing-from-SignalRGB).

## setup.cmd says winget is missing

Install **App Installer** from the Microsoft Store, then run setup again.
