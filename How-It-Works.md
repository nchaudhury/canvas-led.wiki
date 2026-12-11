# How It Works

## Canvas LED compared with SignalRGB

| Concern | SignalRGB | Canvas LED |
|---|---|---|
| UI | Embedded browser engine | Plain Win32 + GDI, software-rendered into one DIB |
| Effects | HTML canvas pages | Analytic `color = f(u, v, t)` functions, evaluated only at LED positions |
| Hardware | Its own JS plugin per device | The OpenRGB SDK server (TCP 6742) |
| Size | Hundreds of MB | One exe, no runtime: ~160 KB, or ~15 MB with OpenRGB bundled |

## The model

- The canvas is **320×200 units**, the same as SignalRGB.
- Each **OpenRGB zone** is one canvas item with a position, separate X and Y scales and a rotation in 90° steps.
- An item's LED grid depends on the zone type: linear n×1, the matrix map for matrix zones, 1×1 for single zones. ARGB channels can be split into components with their own shapes.
- Each frame, every LED's canvas position is worked out from its grid cell, the item's scale and rotation, and the effect is evaluated there.

## Frame loop

```
waitable timer tick (absolute schedule, 10–144 fps)
  └─ for each LED: color = effect(u, v, t) × brightness
  └─ if any color changed, or 1 s since last send:
        one UPDATELEDS packet per controller, all in a single send()
  └─ if the window is visible: redraw the canvas rectangle only
```

## OpenRGB protocol used

OpenRGB SDK protocol up to v4: little-endian, with a 16-byte `ORGB` header.

1. Connect, send `40 REQUEST_PROTOCOL_VERSION`, use min(4, server version).
2. `50 SET_CLIENT_NAME` ("Canvas LED"), then `0 REQUEST_CONTROLLER_COUNT`.
3. `1 REQUEST_CONTROLLER_DATA` for each controller: zones (name, type, LED count, matrix map) and LED/color counts.
4. `1100 SETCUSTOMMODE`, plus `1101 UPDATEMODE` with the parsed **Direct** mode (OpenRGB 0.9 does not apply SETCUSTOMMODE by itself).
5. Each frame: one `1050 UPDATELEDS` per controller, all in one `send()`, only when colors changed (plus a 1 s keepalive).
6. `1000 RESIZEZONE` sets an ARGB strip's length. Any unsolicited packet from the server (`100 DEVICE_LIST_UPDATED`) triggers a re-enumeration.

Connecting and enumerating run on a short-lived thread, so the UI never blocks.

## Performance rules

- Full repaints only on input; animation ticks repaint just the canvas rectangle.
- No painting while minimized or in the tray.
- The preview samples the effect every 4 px and interpolates. Effects that do not vary down the canvas compute one row and copy it.
- Name tags are rendered once into 8-bit masks and blended each frame, so animation frames run no GDI text calls.
- The app is built with `-O2`. That costs about 40 KB over `-Os` and roughly halves the drawing time.
- The steady-state frame is one non-allocating `send()`. No heap allocation per frame.

## Drawing overlapping devices

The canvas is painted in layers rather than device by device: the shade behind devices, outlines, LED halos, LEDs, name tags, then the selection. So no device can dim or hide another, and the shade does not get darker where two devices overlap.

LEDs at the same spot always have the same color, because color depends only on position. The selected device's LEDs are therefore drawn last, with a dark rim.

## Out of scope, on purpose

Game integrations, a plugin store, macros, cooling, monitoring, an HTML effect engine and accounts.
