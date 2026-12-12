# Using the Canvas

The canvas stands for your PC. Put each device where it really sits, and the [effect](Effects) flows across them all.

![A strip selected, with its properties in the panel](images/device-properties.png)

- **Top row:** the open layout, the OpenRGB connection, **Load** and **Save**.
- **Canvas:** your devices over the live effect. Each dot is an LED in the color it is showing.
- **Bar below it:** the keys that work right now, and **Snap to grid**.
- **Panel:** **Effects**, **Effect settings** and **Devices**. Click a header to fold it, or drag the panel's left edge to widen it.

## Select

| To select | Do this |
|---|---|
| One device | Click it, or its row in **Devices**. `↑` `↓` then walk the list |
| Several | `Ctrl`+click them, or drag a box from an empty spot |
| The one underneath | Click the same spot again |
| Nothing | `Esc`, or click an empty spot |

**Which one is it?** Click a device on the canvas and the real one blinks blue five times while every other LED goes dark.

## Change

| Action | Mouse | Keys |
|---|---|---|
| Move | Drag it | Arrows; `Shift` for steps of 10 |
| Resize | Drag its corner, or scroll over it | |
| Rotate | **Rotation** in the panel | `R` |
| Hide, and turn its LEDs off | **Visible** in the panel | `H` |
| Strip length | **LEDs** in the panel | `+` `−`; `Shift` for steps of 10 |
| Undo | | `Ctrl+Z` |

To show a hidden device again, select it in **Devices** and switch **Visible** on.

Strip length shows only for strips whose length OpenRGB can change. OpenRGB stores it, so undo does not cover it.

**Exact numbers:** X, Y, W and H are the position and size on the 320×200 canvas. Drag a number sideways, scroll over it, or click it and type.

**Snap to grid:** dragging then moves in steps of 2 units. Keys and typed numbers still reach every unit.

**Several at once:** move, resize and hide work on the whole selection and keep its arrangement.

![Three fans and a strip selected together](images/multi-select.png)

## Give a device its own color

Select it and click its **Color** box. It then stays that color, whatever the effect or brightness. Switch **Follow effect** on to undo that.

This suits LEDs that can only be on or off, which [blink when an effect fades](Troubleshooting#an-led-blinks-when-the-effect-fades).

## Save

Everything on screen saves itself and comes back after a restart. **Save** is for keeping separate layouts:

| Button | Keys | What it does |
|---|---|---|
| **Save** | `Ctrl+S` | Writes to the open layout. Asks for a name the first time |
| **Save as** | `Ctrl+Shift+S` | Makes a new file. The button appears once a layout is open |
| **Load** | `Ctrl+O` | Opens a layout. `Ctrl+Z` brings back the previous places and settings |

A layout holds the devices' places, their own colors and every [effect preset](Effects#presets). See [Configuration File](Configuration-File) for what is inside.

## The tray

Closing the window hides it in the tray and the lights keep running. Click the icon to bring it back, or right-click it for [**Start with Windows**](Installation-and-Setup#start-with-windows) and **Exit**.

**See also:** [Effects](Effects) · [Troubleshooting](Troubleshooting)
