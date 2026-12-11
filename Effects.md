# Effects

Every effect is a function `color = f(u, v, t)` of a position on the canvas and time. Each frame the app evaluates it once per LED, at that LED's canvas position, so whatever you see on the canvas is what the hardware shows.

## The five effects

| Effect | What it does | Colors used |
|---|---|---|
| **Solid** | One steady color everywhere | Color 1 (or the rainbow hue) |
| **Rainbow Wave** | A rainbow that flows diagonally across the canvas | Its own hues |
| **Side to Side** | A soft edge sweeps left and right; Color 1 on one side, Color 2 on the other | Color 1 and Color 2 |
| **Breathing** | Color 1 fades smoothly in and out | Color 1 (or the rainbow hue) |
| **Spectrum Cycle** | The whole canvas moves slowly through every hue together | Its own hues |

### Rainbow Wave

![Rainbow Wave](images/main-window.png)

### Side to Side

![Side to Side, with the sweep halfway across](images/effect-side-to-side.png)

### Spectrum Cycle

![Spectrum Cycle](images/effect-spectrum-cycle.png)

## Settings

| Setting | Range | Notes |
|---|---|---|
| **Speed** | 0.1× – 3.0× | How fast every effect moves |
| **Brightness** | 0 – 100% | Applies to all LEDs |
| **Frame rate** | 10 – 144 fps | How often colors are computed and sent. Higher is smoother and costs more CPU; 30–60 is plenty for most effects |
| **Colors** | Two swatches | Click a swatch to pick a color in the Windows color picker |
| **Rainbow** | On / off | Replaces Color 1 with a hue that slowly cycles, for Solid, Side to Side and Breathing |

Drag a slider or click anywhere on it. All settings save to `canvas-led.cfg` straight away.

## Why it is cheap

Effects never render a full image for the hardware: a frame is a few hundred function calls, one per LED. The on-screen preview samples the same function every 4 pixels and interpolates between them, and is skipped entirely while the window is hidden. Packets go to OpenRGB only when a color changed, plus a keepalive every second.

Next: [Hardware and OpenRGB](Hardware-and-OpenRGB)
