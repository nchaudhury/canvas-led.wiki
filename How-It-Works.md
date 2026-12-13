# How It Works

Canvas LED is one C file using plain Win32 and GDI. It works out the colors, and [OpenRGB](Hardware-and-OpenRGB) passes them to the hardware.

## Each frame

An [effect](Effects) is a function: position and time in, color out. Each frame the app

1. asks the effect for the color at every LED's place on the canvas,
2. sends OpenRGB the devices whose colors changed, and all of them once a second,
3. redraws the canvas with the same function, if you can see it.

## Why it stays light

| The window is | One CPU core |
|---|---|
| Visible, at 50 fps | About 6% |
| Covered by other windows | About 1% |
| Minimized or in the tray | Under 1% |

- The preview stops when you cannot see it. The LEDs keep running.
- RAM and graphics cards get about 30 fps, because they share a slow bus with fan and sensor tools.
- The exe uses the C runtime that is part of Windows, so it stays at about 110 KB.

## Talking to OpenRGB

Canvas LED is a client of OpenRGB's SDK server at `127.0.0.1:6742`, using protocol version 4 or lower.

| Step | Packet |
|---|---|
| Agree on a version and say who we are | `40`, `50` |
| Read the number of devices, then each one | `0`, `1` |
| Switch each device to Direct mode | `1100`, `1101` |
| Send colors, one packet per device | `1050` |
| Change a [strip's length](Using-the-Canvas#change) | `1000` |
| Hear that the device list changed, and read it again | `100` |

- If nothing answers, Canvas LED starts the OpenRGB service, or OpenRGB itself if there is no service.
- Razer's ARGB controller first gets one USB command of its own, because OpenRGB 1.1 can [leave it in the wrong mode](Troubleshooting#razer-argb-strips-stay-dark-or-stuck-on-one-color).

More detail is in the [design notes](https://github.com/nchaudhury/canvas-led/blob/main/docs/PLAN.md).

**See also:** [Building from Source](Building-from-Source) · [Configuration File](Configuration-File)
