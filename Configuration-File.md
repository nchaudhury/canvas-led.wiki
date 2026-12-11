# Configuration File

Canvas LED keeps everything in **`canvas-led.cfg`**, next to `canvas-led.exe`. It is written automatically on every change; you never need to edit it. It is plain text with **tab-separated** fields, one setting per line.

Writes go to a temporary file that is then renamed into place, so the file is never half-written.

## Settings lines

```
effect	1
speed	1.015
bright	1.000
c1	f6000f
c2	ffffff
rainbow	1
fps	54
```

| Key | Value | Range |
|---|---|---|
| `effect` | 0 Solid, 1 Wave, 2 Sweep, 3 Breathe, 4 Cycle | 0–4 |
| `speed` | Effect speed | 0.1–3.0 |
| `bright` | Brightness | 0.0–1.0 |
| `c1`, `c2` | Color 1 and Color 2 as hex `rrggbb` | |
| `rainbow` | 1 = Color 1 cycles through the rainbow | 0 or 1 |
| `fps` | Frame rate | 10–144 |

Values out of range are clamped when loaded.

## `item` lines: where each zone sits

```
item	<x>	<y>	<sx>	<sy>	<rot>	<hidden>	<key>
item	168.00	105.00	8.625	9.000	0	0	ENE DRAM|I2C: PawnIO SMBus PIIX4 0, address 0x71|DRAM
```

| Field | Meaning |
|---|---|
| `x`, `y` | Top-left position in canvas units (canvas is 320×200) |
| `sx`, `sy` | Horizontal and vertical scale, 0.2–60 |
| `rot` | Rotation in quarter turns: 0, 1, 2, 3 = 0°, 90°, 180°, 270° |
| `hidden` | 1 = hidden, LEDs off. Older files leave this field out |
| `key` | `device name|location|zone name`, as OpenRGB reports them. ARGB components add `#n` |

## `shape` lines: ARGB components

```
shape	<key>	<name>	<w>	<h>	<x,y x,y ...>
```

A component is a fan or strip on an ARGB channel. `w`×`h` is its LED grid, and the coordinates list each LED's cell **in physical order** along the chain. For example, a 16-LED ring fan on an 8×8 grid:

```
shape	…|Channel 1#0	Top Intake	8	8	1,5 2,6 3,7 4,7 5,6 6,5 7,4 7,3 6,2 5,1 4,0 3,0 2,1 1,2 0,3 0,4
```

These come from the [SignalRGB import](Importing-from-SignalRGB).

## Backing up and resetting

- **Back up:** press **Save** (`Ctrl+S`) to write a copy anywhere, and **Load** (`Ctrl+O`) to bring it back. Copying `canvas-led.cfg` works too; it is the same format.
- **Reset the layout:** close Canvas LED and delete or rename `canvas-led.cfg`. Every zone starts again at a default position.

Next: [Troubleshooting](Troubleshooting)
