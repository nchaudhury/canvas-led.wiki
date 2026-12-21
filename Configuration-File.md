# Configuration File

You never need to edit this by hand: [the app](Using-the-Canvas) does it for you.

`canvas-led.cfg`, next to the exe, holds what is on screen. Layout files you [save](Using-the-Canvas#save) have the same format, minus the window settings.

## Back up or start over

- **Back up:** copy `canvas-led.cfg`, or use **Save as**.
- **Start over:** exit Canvas LED from the [tray](Using-the-Canvas#the-tray), then delete or rename `canvas-led.cfg`.

## Format

Plain text, one entry per line, with **tabs** between fields. The `effect` line comes first.

| Line | Fields |
|---|---|
| `effect` | The effect in use, 0 to 10, in the order of the [effects table](Effects) |
| `speed`, `bright`, `c1`, `c2`, `rainbow` | Used only in files without `preset` lines |
| `fps` | Frame rate, 10 to 144 |
| `preset` | [One preset](#preset-lines) of one effect |
| `item` | [One device](#item-lines) on the canvas |
| `own` | A device's own color: `rrggbb`, key. Comes after its `item` |
| `name` | The name [you gave a device](Using-the-Canvas#change), key. Comes after its `item` |
| `shape` | [A fan or strip](#shape-lines) on a shared header |
| `closed`, `snap`, `side` | Folded cards, [Snap to grid](Using-the-Canvas#change) and panel width. Only in `canvas-led.cfg` |
| `file` | 1 if it has unsaved changes, then the path of the open layout. Only in `canvas-led.cfg` |

## Preset lines

```
preset  <effect>  <slot 0-3>  <1 if last used>  <settings>
```

The settings are one field, separated by spaces:

`speed bright c1 c2 rainbow angle flip centerX centerY time size fade`

- `speed` is 0 to 3. `bright` and the center are 0 to 1.
- `flip` is the effect's [switch](Effects): Two colors, One way or Reverse.
- `size` and `fade` are its two own sliders, such as Wave's Length and Saturation.
- `time` is where a frozen effect stands still.

## Item lines

```
item  <x>  <y>  <scale x>  <scale y>  <rotation>  <hidden>  <key>
```

- `x` and `y` are the top-left corner on the 320×200 canvas.
- The scales are 0.2 to 60 units per LED.
- `rotation` is 0 to 3 quarter turns clockwise.
- `key` is `device|location|zone`, as [OpenRGB](Hardware-and-OpenRGB#what-appears-on-the-canvas) reports them.

## Shape lines

```
shape  <key>#<n>  <name>  <width>  <height>  <x,y x,y ...>
```

Splits one header into its fans and strips. `n` counts from 0 along the chain, and the list gives each LED's cell in the width × height grid, in wiring order. A 16-LED fan:

```
shape  …|Channel 1#0  Top Intake  8  8  1,5 2,6 3,7 4,7 5,6 6,5 7,4 7,3 6,2 5,1 4,0 3,0 2,1 1,2 0,3 0,4
```

The [SignalRGB import](Importing-from-SignalRGB) writes these for you.

**See also:** [Using the Canvas](Using-the-Canvas) · [How It Works](How-It-Works)
