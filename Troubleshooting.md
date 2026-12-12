# Troubleshooting

Most problems come from **another RGB app** or **a second OpenRGB**. [`setup.cmd`](Installation-and-Setup#the-setup-script) finds and fixes both.

## Connection and devices

### "OpenRGB offline" or "No devices yet"

Canvas LED starts OpenRGB once per run. If you declined the UAC prompt, exit from the tray and start it again. If you run OpenRGB yourself, turn on its SDK server on port 6742.

### A device is missing

- It may be hidden. Look for a crossed-out eye in **Devices**, select it and switch **Visible** on.
- **RAM or motherboard:** it needs [PawnIO and an admin OpenRGB](Hardware-and-OpenRGB#ram-and-motherboards).
- **USB device:** [another app](Hardware-and-OpenRGB#one-app-at-a-time) may be holding it.
- If OpenRGB does not support it, Canvas LED cannot show it.

### Windows asks for permission every time

Canvas LED is starting OpenRGB as admin. [Let Windows start it](Installation-and-Setup#start-with-windows) instead.

### setup.cmd says winget is missing

Use the release exe, which carries all it needs. Or install **App Installer** from the Microsoft Store.

## Lights

### LEDs flicker or show the wrong colors

Two programs are driving them. Close [the other one](Hardware-and-OpenRGB#one-app-at-a-time).

### Everything goes dark when I click a device

That is how you [find the real one](Using-the-Canvas#select): it blinks blue for two seconds, then the effect returns.

### An LED blinks when the effect fades

Some LEDs can only be on or off. Give that device [its own color](Using-the-Canvas#give-a-device-its-own-color).

### Razer ARGB strips stay dark or stuck on one color

The controller can wake up in the wrong mode after a power cut. Version 0.7.0 and later fix that when they connect, so [update](Installation-and-Setup#install) and restart Canvas LED.

### A strip has the wrong number of LEDs

Select it and press `+` or `−`. See [Change](Using-the-Canvas#change).

### The effect does not move

**Speed** is at 0, which [freezes it](Effects#settings). Solid moves only with **Rainbow** on.

## The window

### I closed it but the lights are still on

It is in the [tray](Using-the-Canvas#the-tray). Right-click the icon and choose **Exit** to quit.

### I click one device and get another

They overlap. Click again for the one underneath, or pick it in **Devices**.

### A device has no name tag

There is no free space around it. Point at it or select it to see the tag.

### My layout is a mess

Press `Ctrl+Z` to step back, or **Load** a saved layout. To begin again, see [Start over](Configuration-File).

**Still stuck?** [Open an issue](https://github.com/nchaudhury/canvas-led/issues).
