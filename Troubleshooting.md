# Troubleshooting

Most problems come from [another RGB app or a second OpenRGB](Hardware-and-OpenRGB#one-app-at-a-time). [`setup.cmd`](Installation-and-Setup#the-setup-script) finds and fixes both.

## Connection and devices

### "OpenRGB offline" or "No devices yet"

- OpenRGB needs about 10 seconds to scan your devices.
- If you declined the UAC prompt, exit from the [tray](Using-the-Canvas#the-tray) and start Canvas LED again.
- The lite exe needs [OpenRGB installed](Installation-and-Setup#install).
- If you run OpenRGB yourself, turn on its SDK server on port 6742.

### A device is missing

- **Hidden:** look for a crossed-out eye in **Devices**, select it and switch **Visible** on.
- **RAM or motherboard:** it needs [PawnIO and an admin OpenRGB](Hardware-and-OpenRGB#ram-and-motherboards).
- **USB device:** [another app](Hardware-and-OpenRGB#one-app-at-a-time) may be holding it.
- **None of these:** OpenRGB may not [support it](Hardware-and-OpenRGB).

### Windows asks for permission every time

Your OpenRGB has no Windows service. [Let Windows start it](Installation-and-Setup#start-with-windows).

### The top row says "update OpenRGB (security)"

Your OpenRGB predates its own [security fixes](Hardware-and-OpenRGB#safety). Install the newest one from [openrgb.org](https://openrgb.org).

### setup.cmd says winget is missing

Use the [15 MB `canvas-led.exe`](Installation-and-Setup#install) instead of the lite one, or install **App Installer** from the Microsoft Store.

## Lights

### LEDs flicker or show the wrong colors

Close [the other RGB app](Hardware-and-OpenRGB#one-app-at-a-time).

### Everything goes dark when I click a device

That is how you [find the real one](Using-the-Canvas#select). The effect returns after two seconds.

### An LED blinks when the effect fades

It can only be on or off. Give that device [its own color](Using-the-Canvas#give-a-device-its-own-color).

### Razer ARGB strips stay dark or stuck on one color

[Update](Installation-and-Setup#install) to version 0.7.0 or later, then restart Canvas LED.

### A strip has the wrong number of LEDs

Select it and press [`+` or `−`](Using-the-Canvas#change). This works only for strips whose length OpenRGB can change.

### The effect does not move

**Speed** is at 0, which [freezes it](Effects#settings). Solid moves only with **Rainbow** on.

## The window

### I closed it but the lights are still on

It is in the [tray](Using-the-Canvas#the-tray). Right-click the icon and choose **Exit**.

### I click one device and get another

They overlap. [Click again](Using-the-Canvas#select), or pick it in **Devices**.

### My layout is a mess

Press `Ctrl+Z`, **Load** a [saved layout](Using-the-Canvas#save), or [start over](Configuration-File#back-up-or-start-over).

**Still stuck?** [Open an issue](https://github.com/nchaudhury/canvas-led/issues).
