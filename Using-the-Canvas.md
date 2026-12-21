# Using the Canvas

The canvas stands for your PC. Put each device where it really sits, and the [effect](Effects) flows across them all.

![A strip selected, with its properties in the panel](images/device-properties.png)

The bar below the canvas shows the keys that work right now. In the panel, click a header to fold it, or drag the panel's left edge to widen it.

## Select

| To select | Do this |
|---|---|
| One device | Click it, or its row in **Devices**. `↑` `↓` then walk the list |
| Several, to change together | `Ctrl`+click them, or drag a box from an empty spot |
| The one underneath | Click the same spot again |
| Nothing | `Esc`, or click an empty spot |

**Which one is it?** Click a device on the canvas and the real one blinks blue five times while every other LED goes dark.

## Change

| Action | Mouse | Keys |
|---|---|---|
| Move | Drag it | Arrows; `Shift` for steps of 10 |
| Resize | Drag its corner, or scroll over it | |
| Rotate | **Rotation** in the panel | `R` |
| Rename | Click its name in the panel | `F2` |
| Hide, and turn its LEDs off | **Visible** in the panel | `H` |
| [Strip length](Troubleshooting#a-strip-has-the-wrong-number-of-leds) | **LEDs** in the panel | `+` `−`; `Shift` for steps of 10 |
| Undo (not strip length) | | `Ctrl+Z` |
| Redo | | `Ctrl+Y` |

- **Show a hidden device:** select it in **Devices** and switch **Visible** on.
- **Names:** `Enter` keeps what you typed, `Esc` does not. Erase the name to get the original back.
- **Redo** brings back what you undid, one step at a time, until you change something else.
- **Exact numbers:** drag X, Y, W or H sideways, scroll over it, or click it and type.
- **Snap to grid:** dragging moves in steps of 2 units. Keys and typed numbers still reach every unit.

![Three fans and a strip selected together](images/multi-select.png)

## Give a device its own color

Select it and click its **Color** box. It keeps that color, whatever the effect or brightness. Switch **Follow effect** on to undo that.

This suits LEDs that [blink when an effect fades](Troubleshooting#an-led-blinks-when-the-effect-fades).

## Save

Everything on screen saves itself and comes back after a restart. Use these to keep separate layouts:

| Button | Keys | What it does |
|---|---|---|
| **Save** | `Ctrl+S` | Writes to the open layout. Asks for a name the first time |
| **Save as** | `Ctrl+Shift+S` | Makes a new file. Appears once a layout is open |
| **Load** | `Ctrl+O` | Opens a layout. `Ctrl+Z` takes you back |

A [layout file](Configuration-File) holds the devices' places, names and own colors, and every [effect preset](Effects#presets).

## The tray

Closing the window hides it in the tray and the lights keep running. Click the icon to bring it back, or right-click it for [**Start with Windows**](Installation-and-Setup#start-with-windows) and **Exit**.

**See also:** [Effects](Effects) · [Troubleshooting](Troubleshooting)
