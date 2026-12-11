# Effects

Every effect is a function `color = f(u, v, t)` of a position on the canvas and time. Each frame the app evaluates it once per LED, at that LED's canvas position, so whatever you see on the canvas is what the hardware shows.

## The five effects

Pick one from the tiles at the top of the panel. Each tile shows a still of its effect in your own colors.

| Effect | What it does | Colors used |
|---|---|---|
| **Solid** | One steady color everywhere | Color 1 (or the rainbow hue) |
| **Wave** | A rainbow that flows diagonally across the canvas | Its own hues |
| **Sweep** | A soft edge sweeps left and right; Color 1 on one side, Color 2 on the other | Color 1 and Color 2 |
| **Breathe** | Color 1 fades smoothly in and out | Color 1 (or the rainbow hue) |
| **Cycle** | The whole canvas moves slowly through every hue together | Its own hues |

### Wave

![Wave](images/main-window.png)

### Sweep

![Sweep, with the edge partway across](images/effect-sweep.png)

### Cycle

![Cycle](images/effect-cycle.png)

## Settings

| Setting | Range | Notes |
|---|---|---|
| **Speed** | 0.1× – 3.0× | How fast every effect moves |
| **Brightness** | 0 – 100% | Applies to all LEDs |
| **Frame rate** | 10 – 144 fps | How often colors are computed and sent. Higher is smoother and costs more CPU; 30–60 is plenty for most effects |
| **Colors** | One or two swatches | Only the colors the effect uses are shown. Click a swatch to open the [color picker](#picking-a-color) |
| **Rainbow** | On / off | Replaces Color 1 with a hue that slowly cycles, for Solid, Sweep and Breathe. Picking a new Color 1 turns it off |

Drag a slider or click anywhere on it. All settings save to `canvas-led.cfg` straight away, and `Ctrl+Z` undoes a change.

Wave and Cycle use the full spectrum, so Colors and Rainbow are greyed out for them.

## Picking a color

![The color picker open under the swatches](images/color-picker.png)

Drag in the square for saturation and brightness, drag the bar for the hue, or click one of the eight presets. The LEDs follow as you drag. Click outside the picker or press `Esc` to close it.

## Why it is cheap

Effects never render a full image for the hardware: a frame is a few hundred function calls, one per LED. The on-screen preview samples the same function every 4 pixels and interpolates between them, copies rows for effects that do not change down the canvas, and is skipped entirely while the window is hidden. Packets go to OpenRGB only when a color changed, plus a keepalive every second.

Next: [Hardware and OpenRGB](Hardware-and-OpenRGB)
