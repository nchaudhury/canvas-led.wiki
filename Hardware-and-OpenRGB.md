# Hardware and OpenRGB

Canvas LED reaches your hardware through **[OpenRGB](https://openrgb.org)**, a free, open source project. The [release exe](Installation-and-Setup) includes it. It runs in the background and accepts connections from your PC only.

**Does my device work?** If OpenRGB supports it, yes. That covers many keyboards, mice, mousepads, fans, strips, motherboards, RAM and graphics cards. Check [OpenRGB's site](https://openrgb.org) for your model.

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

Canvas LED takes care of the second, and the release exe of the first when it unpacks its own OpenRGB. USB devices need neither.

## What appears on the canvas

OpenRGB divides a device into zones, and each zone is its own item. So a motherboard's headers move separately.

| Zone | On the canvas |
|---|---|
| Single light | One LED |
| Strip or header | A row of LEDs |
| Keyboard | Keys in their real positions |

One header often drives several fans or strips in a chain. A [SignalRGB import](Importing-from-SignalRGB) splits it into separate items, each with its real shape. Without one, the chain is a single row, unless you add [`shape` lines](Configuration-File#shape-lines) by hand.

**See also:** [A device is missing](Troubleshooting#a-device-is-missing) · [How Canvas LED talks to OpenRGB](How-It-Works#talking-to-openrgb)
