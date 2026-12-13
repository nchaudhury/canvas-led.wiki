# Installation and Setup

## Install

1. Close SignalRGB, iCUE, Synapse and [other RGB apps](Hardware-and-OpenRGB#one-app-at-a-time).
2. Download an exe from [Releases](https://github.com/nchaudhury/canvas-led/releases) into a folder of its own. Your layout is saved next to it.
3. Run it.

| Download | Size | Choose it if |
|---|---|---|
| `canvas-led.exe` | 15 MB | You have no [OpenRGB](Hardware-and-OpenRGB), or are not sure |
| `canvas-led-lite.exe` | 110 KB | You already have OpenRGB |

With no OpenRGB on your PC, `canvas-led.exe` asks for admin once and [sets it up](#what-it-changes-on-your-pc). If you have OpenRGB in `C:\Program Files\OpenRGB\`, it uses yours.

**Update:** right-click the tray icon, choose **Exit**, and replace the exe. Your layout stays.

**Check a download:** see [Releases](Building-from-Source#releases).

Next: [place your devices](Using-the-Canvas).

## Start with Windows

Right-click the tray icon and choose **Start with Windows**.

The OpenRGB that Canvas LED sets up then starts too, without a prompt. If you use your own OpenRGB and get a UAC prompt each time, install the MSI from [openrgb.org](https://openrgb.org), which adds a Windows service.

**Made the scheduled task from an older version of this page?** If OpenRGB has a service, remove the task in an administrator PowerShell, because two copies conflict:

```powershell
Unregister-ScheduledTask -TaskName 'OpenRGB Server (Canvas LED)'
```

## The setup script

`setup.cmd` is optional. It installs what is missing, closes rival RGB apps, blocks OpenRGB from the network and [imports your SignalRGB layout](Importing-from-SignalRGB).

Download the [source](https://github.com/nchaudhury/canvas-led), put `canvas-led.exe` in that folder and double-click `setup.cmd`. To only see what it would fix, run `setup.cmd -Probe`.

## What it changes on your PC

| Change | Made by | To undo it |
|---|---|---|
| OpenRGB in `C:\Program Files\Canvas LED\`, run as a Windows service | `canvas-led.exe`, if you have no OpenRGB | [Remove the service](#remove-it) and delete the folder |
| [PawnIO](Hardware-and-OpenRGB#ram-and-motherboards) driver, if missing | The same step | Uninstall it in Windows **Settings** |
| Firewall rule that blocks OpenRGB from the network | `setup.cmd` | [Remove the rule](#remove-it) |

With the lite exe, `setup.cmd` installs OpenRGB and PawnIO through winget. Uninstall both in **Settings**.

## Remove it

1. Right-click the tray icon, switch off **Start with Windows**, then choose **Exit**.
2. Delete the folder with the exe.
3. If `C:\Program Files\Canvas LED\` exists, remove its service in an administrator PowerShell, then delete that folder. Skip this if the service belongs to an OpenRGB you installed yourself.

   ```powershell
   sc.exe stop OpenRGB
   sc.exe delete OpenRGB
   ```

4. If you ran `setup.cmd`, remove the firewall rule the same way:

   ```powershell
   Remove-NetFirewallRule -Name CanvasLED-OpenRGB
   ```

**See also:** [Hardware and OpenRGB](Hardware-and-OpenRGB) · [Troubleshooting](Troubleshooting)
