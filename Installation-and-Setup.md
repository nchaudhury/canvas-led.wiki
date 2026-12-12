# Installation and Setup

Most people only need the first section.

## Install

1. Close SignalRGB, iCUE, Synapse and other RGB apps. [They fight over the same devices](Hardware-and-OpenRGB#one-app-at-a-time).
2. Download `canvas-led.exe` from [Releases](https://github.com/nchaudhury/canvas-led/releases) into a folder of its own. Your layout is saved next to it.
3. Run it and accept the UAC prompt.

If you have no OpenRGB in `C:\Program Files\OpenRGB\`, the exe unpacks its own copy to `C:\Program Files\Canvas LED\` and installs the PawnIO driver if it is missing. If you have one, it uses yours.

**To update,** right-click the tray icon, choose **Exit**, and replace the exe. Your layout stays.

**Which release?** Numbered ones never change. `latest` is rebuilt on every change to the code.

**To check a download,** compare it with the release's `SHA256SUMS.txt`, or prove it was built from this source:

```
gh attestation verify canvas-led.exe --repo nchaudhury/canvas-led
```

Next: [place your devices](Using-the-Canvas).

## Start with Windows

Right-click the tray icon and choose **Start with Windows**. Canvas LED then starts in the tray at sign-in.

It also has to start OpenRGB as admin, which shows a UAC prompt. To avoid that, let Windows start OpenRGB. Run this once in an **administrator** PowerShell:

```powershell
$exe = 'C:\Program Files\OpenRGB\OpenRGB.exe'   # if Canvas LED unpacked its own: 'C:\Program Files\Canvas LED\OpenRGB-1.1\OpenRGB.exe'
$u = "$env:USERDOMAIN\$env:USERNAME"
Register-ScheduledTask -TaskName 'OpenRGB Server (Canvas LED)' `
  -Action (New-ScheduledTaskAction -Execute $exe -WorkingDirectory (Split-Path $exe) -Argument '--server --server-host 127.0.0.1 --noautoconnect') `
  -Trigger (New-ScheduledTaskTrigger -AtLogOn -User $u) `
  -Principal (New-ScheduledTaskPrincipal -UserId $u -LogonType Interactive -RunLevel Highest) `
  -Settings (New-ScheduledTaskSettingsSet -ExecutionTimeLimit ([TimeSpan]::Zero) -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries)
```

Skip this if OpenRGB already starts on its own: two copies conflict.

## The setup script

`setup.cmd` does the same install, and also closes rival RGB apps and [imports your SignalRGB layout](Importing-from-SignalRGB). It is not in the release. Download the [source](https://github.com/nchaudhury/canvas-led), put `canvas-led.exe` in that folder and double-click `setup.cmd`.

To see what it would fix without changing anything:

```
setup.cmd -Probe
```

Each line says `ok` or `fix`.

## Use your own OpenRGB

Install it with `winget install OpenRGB.OpenRGB`. For RAM and motherboard lights, also run `winget install namazso.PawnIO` ([why](Hardware-and-OpenRGB#ram-and-motherboards)). Canvas LED starts it when nothing answers on port 6742.

**See also:** [Troubleshooting](Troubleshooting) · [Hardware and OpenRGB](Hardware-and-OpenRGB)
