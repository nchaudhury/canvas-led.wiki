# Canvas LED

A small, fast RGB lighting app for Windows. You place your LED strips, fans and devices on a canvas, pick an effect, and every LED takes the color under it. It works like SignalRGB's layout canvas, without the bloat.

![Canvas LED main window with the Wave effect](images/main-window.png)

## At a glance

| | |
|---|---|
| **Size** | One exe. Plain C, Win32 and GDI, with no runtime, framework or installer. The app is ~160 KB; the release exe is ~15 MB because it also carries a trimmed OpenRGB and the PawnIO driver setup |
| **CPU** | About 8% of one core at 60 fps with the window open, about 0% minimized or in the tray |
| **RAM** | About 20 MB |
| **Frame rate** | 10–144 fps, paced by a high-resolution waitable timer |
| **Hardware** | Through [OpenRGB](https://openrgb.org): Razer, Corsair, Gigabyte, ARGB controllers, RAM, GPUs and more |
| **Layouts** | Same 320×200 canvas as SignalRGB, so layouts import 1:1 |

## Pages

1. [Installation and Setup](Installation-and-Setup): the standalone exe, one-click `setup.cmd`, manual setup, starting OpenRGB as admin
2. [Using the Canvas](Using-the-Canvas): the window, moving, resizing, rotating and hiding devices, overlapping devices, undo, saving layouts, the tray
3. [Effects](Effects): the five effects, speed, brightness, frame rate and colors
4. [Hardware and OpenRGB](Hardware-and-OpenRGB): what is supported, RAM and SMBus, apps that conflict
5. [Importing from SignalRGB](Importing-from-SignalRGB): carry your existing layout over
6. [Configuration File](Configuration-File): the `canvas-led.cfg` format
7. [Troubleshooting](Troubleshooting): common problems and fixes
8. [Building from Source](Building-from-Source): build with Zig, test without hardware
9. [How It Works](How-It-Works): design, the OpenRGB protocol and performance rules

## Quick start

1. Download `canvas-led.exe` from [Releases](https://github.com/nchaudhury/canvas-led/releases), close other RGB apps, run it and accept the one UAC prompt.
2. Canvas LED opens with every OpenRGB zone on the canvas.
3. Drag devices to where they sit in your case, pick an effect, done. The layout saves itself.

## What it deliberately leaves out

Game integrations, a plugin store, macros, cooling control, monitoring, an HTML effect engine and accounts.

## License

MIT
