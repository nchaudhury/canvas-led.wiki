# Installation and Setup

Canvas LED is a single exe. Download it from [Releases](https://github.com/nchaudhury/canvas-led/releases), where each zip comes with a `SHA256SUMS.txt` to check it against, or [build it yourself](Building-from-Source). It does not install anything itself; it needs **OpenRGB** running with its SDK server, which talks to the hardware.

## One-click setup (recommended)

Double-click **`setup.cmd`** in the Canvas LED folder and accept the one UAC prompt. It checks this PC and fixes only what is missing:

1. Installs **OpenRGB** and the **PawnIO** driver through `winget`, if they are missing.
2. Closes SignalRGB, iCUE, Razer Synapse, Mystic Light, RGB Fusion and other RGB apps that fight over the same devices.
3. Restarts OpenRGB as **one elevated SDK server** (`--server --noautoconnect`) and waits until port 6742 answers.
4. Imports your SignalRGB layout, if SignalRGB is installed and there is no `canvas-led.cfg` yet (needs Python).
5. Starts Canvas LED.

### Check without changing anything

```
setup.cmd -Probe
```

This only reports, and exits with code 1 if anything needs fixing. A PC that is ready looks like this:

```
Canvas LED setup

  ok   OpenRGB installed (talks to your devices)
  ok   PawnIO driver installed (RAM and other SMBus devices)
  ok   No rival RGB apps running
  ok   One OpenRGB at most (1 running)
```

Items that need work are shown as `fix` in yellow.

### Requirements of the setup script

- **winget** (App Installer from the Microsoft Store). Without it, setup stops and tells you to install it.
- **Python** only for the optional SignalRGB import. Without it the import is skipped and everything else still runs.

## Manual setup

1. Install OpenRGB: `winget install OpenRGB.OpenRGB`
2. Close SignalRGB, iCUE and Synapse (and turn off their start at login). They fight over the same USB devices.
3. Run **only one** OpenRGB, with its SDK server on. If nothing is listening on port 6742, Canvas LED starts `OpenRGB.exe --server` itself (once per session).
4. Download `canvas-led.exe` from [Releases](https://github.com/nchaudhury/canvas-led/releases) and run it. Each OpenRGB zone appears as an item on the canvas.

## RAM and other SMBus devices

RAM (for example ENE DRAM) and many motherboard controllers sit on SMBus. OpenRGB can only see them when it runs **as administrator** with the [PawnIO](https://pawnio.eu) driver installed. USB devices work without either.

If OpenRGB is not running, Canvas LED launches it elevated itself, which costs one UAC prompt.

### Start OpenRGB as admin at login, without a UAC prompt

Register a scheduled task from an **elevated** PowerShell:

```powershell
$u = "$env:USERDOMAIN\$env:USERNAME"
Register-ScheduledTask -TaskName 'OpenRGB Server (Canvas LED)' `
  -Action (New-ScheduledTaskAction -Execute 'C:\Program Files\OpenRGB\OpenRGB.exe' -Argument '--server --noautoconnect') `
  -Trigger (New-ScheduledTaskTrigger -AtLogOn -User $u) `
  -Principal (New-ScheduledTaskPrincipal -UserId $u -LogonType Interactive -RunLevel Highest) `
  -Settings (New-ScheduledTaskSettingsSet -ExecutionTimeLimit ([TimeSpan]::Zero) -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries)
```

To start Canvas LED itself at login, put a shortcut to `canvas-led.exe` in `shell:startup`.

## Where things live

| File | Purpose |
|---|---|
| `canvas-led.exe` | The app |
| `canvas-led.cfg` | Your layout and settings, saved next to the exe. See [Configuration File](Configuration-File) |
| `setup.cmd` / `setup.ps1` | One-click setup |
| `tools/import_signalrgb.py` | SignalRGB layout import |
| `tools/mock_openrgb.py` | Fake OpenRGB server for testing |

Next: [Using the Canvas](Using-the-Canvas)
