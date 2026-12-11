# Troubleshooting

If you have the source folder, start with the probe. It checks the usual causes and changes nothing:

```
setup.cmd -Probe
```

Then run `setup.cmd` to fix whatever it reports.

## The top row says "OpenRGB offline · retrying"

Canvas LED cannot reach the SDK server on `127.0.0.1:6742`.

- Canvas LED starts OpenRGB once per session: yours from `C:\Program Files\OpenRGB\`, or the one inside the release exe. If you declined the UAC prompt, restart Canvas LED to get it again.
- If you start OpenRGB yourself, enable **SDK Server** (or start it with `--server`).
- Check nothing else is using port 6742.

## The canvas is empty: "No devices yet…"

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

## A device has no name tag

There is no free spot for it next to that device. Point at the device or select it and the tag appears. See [Overlapping devices](Using-the-Canvas#overlapping-devices).

## I click one device but another is selected

They overlap. Click again in the same spot to step to the one underneath, or pick it in the device list.

## The layout is messed up

`Ctrl+Z` undoes recent changes. To start over, close Canvas LED, then delete or rename `canvas-led.cfg` to start fresh, or re-run the [SignalRGB import](Importing-from-SignalRGB).

## setup.cmd says winget is missing

Install **App Installer** from the Microsoft Store, then run setup again.
