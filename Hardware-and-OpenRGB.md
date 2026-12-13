# Hardware and OpenRGB

Canvas LED reaches your hardware through **[OpenRGB](https://openrgb.org)**, a free, open source project. [`canvas-led.exe`](Installation-and-Setup#install) includes it and runs it in the background.

**Does my device work?** If OpenRGB supports it, yes. Check [OpenRGB's site](https://openrgb.org) for your model.

## One app at a time

Only one program can drive a device. Close these, and stop them from starting with Windows:

- SignalRGB
- Corsair iCUE
- Razer Synapse
- ASUS Aura (LightingService)
- MSI Mystic Light
- Gigabyte RGB Fusion
- a second copy of OpenRGB

[`setup.cmd`](Installation-and-Setup#the-setup-script) finds and closes them for you.

## RAM and motherboards

RAM and many motherboards are wired through SMBus, not USB. OpenRGB sees them only when:

1. the **[PawnIO](https://pawnio.eu)** driver is installed, and
2. OpenRGB runs **as administrator**.

Canvas LED does both when it [sets up OpenRGB](Installation-and-Setup#what-it-changes-on-your-pc). If you installed OpenRGB yourself, get the driver with `winget install namazso.PawnIO`. USB devices need neither.

## Safety

OpenRGB runs with admin rights and has no password, so Canvas LED limits it:

- It listens on your PC only (`127.0.0.1`), not on the network.
- The service Canvas LED adds runs with only the Windows privileges it needs, and keeps its files where only admins can change them.
- [`setup.cmd`](Installation-and-Setup#the-setup-script) also adds a firewall rule, which covers an OpenRGB you installed yourself.

If the top row says **update OpenRGB (security)**, yours is older than OpenRGB's own security fixes. [Update it](Troubleshooting#the-top-row-says-update-openrgb-security).

## What appears on the canvas

OpenRGB divides a device into zones, and each zone is its own item. So a motherboard's headers move separately.

| Zone | On the canvas |
|---|---|
| Single light | One LED |
| Strip or header | A row of LEDs |
| Keyboard | Keys in their real positions |

Several fans or strips chained on one header show as a single row. A [SignalRGB import](Importing-from-SignalRGB) or [`shape` lines](Configuration-File#shape-lines) split them into separate items with their real shapes.

**See also:** [A device is missing](Troubleshooting#a-device-is-missing) · [How Canvas LED talks to OpenRGB](How-It-Works#talking-to-openrgb)
