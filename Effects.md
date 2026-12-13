# Effects

Click a tile to switch effect. Each LED takes the effect's color at its [place on the canvas](Using-the-Canvas), so moving a device changes what it shows.

![The eleven effect tiles](images/effects.png)

| Effect | What it does | Colors | Its own settings |
|---|---|---|---|
| **Solid** | One steady color | 1 | |
| **Wave** | A rainbow flows across | Rainbow, or 2 | Length, Saturation, Direction, Two colors |
| **Sweep** | An edge between two colors goes back and forth | 2 | Blend, Direction, One way |
| **Breathe** | Fades in and out | 1 + background | Minimum |
| **Cycle** | Everything changes hue together | Rainbow | Saturation, Reverse |
| **Comet** | A bright head with a fading tail | 1 + background | Size, Fade, Direction |
| **Ripple** | Rings spread from a point | 2 | Spacing, Ring width, Center, Reverse |
| **Spin** | A rainbow turns around a point | Rainbow | Saturation, Center, Reverse |
| **Twinkle** | Spots light up and fade | 1 + background | Size, Density |
| **Fire** | Rising flames | Flame | Width, Height, Direction |
| **Ocean Wave** | A comet that surges and lingers | 1 + background | Size, Fade, Direction |

## Settings

| Setting | What it does |
|---|---|
| **Speed** | 0 to 3×. At 0 the effect freezes where it is |
| **Brightness** | Dims the effect. Devices with [their own color](Using-the-Canvas#give-a-device-its-own-color) ignore it |
| **Frame rate** | 10 to 144 fps, shared by all effects. 30 to 60 is plenty. RAM and graphics cards get [about 30](How-It-Works#why-it-stays-light) |
| **Rainbow** | Replaces the first color with a slowly changing hue |
| **Direction** | 0° is right, 90° is up. Scroll over the slider for single degrees, with `Shift` for 10 |
| **Center X**, **Center Y** | Where Ripple and Spin start |

## Presets

Every effect has four presets, **1** to **4**. Changes go straight into the selected one, and `Ctrl+Z` undoes them. Presets hold everything except the frame rate and are part of the [layout](Using-the-Canvas#save).

## Colors

![The color picker](images/color-picker.png)

Click a color to open the picker. The LEDs follow as you drag.

**See also:** [How effects work](How-It-Works#each-frame) · [Preset format](Configuration-File#preset-lines) · [The effect does not move](Troubleshooting#the-effect-does-not-move)
