# How It Works

Canvas LED is one C file using plain Win32 and GDI. There is no browser engine, framework or runtime. It works out the colors, and [OpenRGB](Hardware-and-OpenRGB) passes them to the hardware.

## Each frame

An effect is a function: position and time in, color out. Each frame the app

1. works out where every LED sits on the canvas,
2. asks the effect for the color at that point,
3. sends the colors to OpenRGB, if any changed or a second has passed,
4. redraws the canvas, if the window is visible.

So a frame costs a few hundred function calls, not a full image. The preview uses the same function, which is why the screen and the hardware match.

## Why it stays light

- Nothing is drawn while the window is minimized or in the tray.
- Animation redraws only the canvas. The rest repaints when you use it.
- The preview samples every 4 pixels and blends in between.
- All colors go out in a single send, with no memory allocated per frame.
- A high-resolution timer paces the frames. Mouse movement adds no extra ones.

## Overlapping devices

The canvas is painted in layers: shading, outlines, glow, LEDs, then name tags. No device can cover another. The selected device's LEDs are drawn last, with a dark rim.

## Talking to OpenRGB

Canvas LED is a client of OpenRGB's SDK server at `127.0.0.1:6742`, using protocol version 4 or lower.

| Step | Packet |
|---|---|
| Agree on a version and say who we are | `40`, `50` |
| Read the number of devices, then each one | `0`, `1` |
| Switch each device to Direct mode | `1100`, `1101` |
| Send colors, one packet per device | `1050` |
| Change a strip's length | `1000` |

- Any message the server sends on its own means the device list changed, so Canvas LED reads it again.
- Razer's ARGB controller first gets one USB command of its own, because OpenRGB 1.1 can [leave it in the wrong mode](Troubleshooting#razer-argb-strips-stay-dark-or-stuck-on-one-color).
- Connecting runs on its own thread, so the window never freezes.

More detail is in the [design notes](https://github.com/nchaudhury/canvas-led/blob/main/docs/PLAN.md).

**See also:** [Building from Source](Building-from-Source) · [Configuration File](Configuration-File)
