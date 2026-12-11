# Hardware and OpenRGB

Canvas LED has no device drivers of its own. It is a client of the **[OpenRGB](https://openrgb.org) SDK server** on `127.0.0.1:6742`. Anything OpenRGB supports, Canvas LED can light.

## Supported devices

Whatever your OpenRGB version supports, including:

- **Keyboards, mice and mousepads**: Razer, Corsair, Logitech, SteelSeries and others
- **ARGB controllers and headers**: Razer Chroma ARGB controller, motherboard ARGB headers, Corsair Lighting Node and more
- **Motherboards**: Gigabyte RGB Fusion 2, ASUS Aura, MSI Mystic Light and others
- **RAM**: ENE / ASUS, G.Skill, Corsair and others (needs admin and PawnIO, see below)
- **GPUs**: NVIDIA Founders Edition, ASUS, Gigabyte and others

Check OpenRGB's own device list for your exact model. If OpenRGB shows the device, it appears on the canvas.

## How devices map to the canvas

| OpenRGB zone type | Canvas item |
|---|---|
| Single | 1×1 LED |
| Linear (strips, headers) | n×1 row of LEDs |
| Matrix (keyboards) | OpenRGB's matrix map, so keys sit in their real positions |

ARGB headers whose length OpenRGB can change show **−** / **+** buttons around their LED count when selected; the new length is stored in OpenRGB.

## RAM, motherboards and SMBus

RAM sticks and many motherboard controllers sit on **SMBus**. OpenRGB can see them only when:

1. the **[PawnIO](https://pawnio.eu)** driver is installed (the release exe installs it when it sets up its own OpenRGB; otherwise `winget install namazso.PawnIO`), and
2. OpenRGB runs **as administrator**.

USB devices work without either. `setup.cmd` handles both; see [Installation and Setup](Installation-and-Setup).

## Run only one OpenRGB, and no other RGB app

Only one program can drive a device at a time. These conflict with OpenRGB and must be closed (and removed from start-up):

- SignalRGB
- Corsair iCUE
- Razer Synapse / Razer App Engine
- MSI Mystic Light
- Gigabyte RGB Fusion

Two OpenRGB instances also conflict. `setup.cmd -Probe` reports both problems, and `setup.cmd` fixes them.

## Switching to Direct mode

On connect Canvas LED puts each controller in its **Direct** (or Custom) mode so per-LED colors apply immediately. When OpenRGB reports that its device list changed, Canvas LED re-reads every controller automatically.

Next: [Importing from SignalRGB](Importing-from-SignalRGB)
