# Using the Canvas

![The Canvas LED window](images/main-window.png)

## The window

| Area | What it shows |
|---|---|
| **Header** | The app name and the OpenRGB connection: `OpenRGB · 7 devices` with a green dot when connected, `Connecting to OpenRGB…` or `OpenRGB offline · retrying` otherwise |
| **Canvas** (left) | A 320×200 unit area. The live effect is drawn behind every device, and each LED shows the color it is sending |
| **Effect panel** (right, top) | The effect list, Speed, Brightness, Frame rate and Colors. See [Effects](Effects) |
| **Device list** (right, bottom) | Every canvas item with its LED count, or `hidden`. Scroll it with the mouse wheel; click a row to select that item |
| **Status bar** (bottom) | A hint line, or details and buttons for the selected item |

Each **OpenRGB zone** is its own item, so motherboard headers, keyboard, mousepad zones and RAM sticks move independently. An ARGB channel can be split into **components** (fans, strips) that each have their own LED shape, such as the ring-shaped fans in the screenshot. Components come from a [SignalRGB import](Importing-from-SignalRGB).

## Selecting an item

Click a device on the canvas, or its row in the device list. The item gets a blue outline and a resize handle in its bottom-right corner, and the status bar shows its name, LED count, scale and rotation, with **Hide** and **Rotate** buttons.

![A keyboard selected on the canvas](images/selected-keyboard.png)

Click an empty part of the canvas or press `Esc` to deselect.

## Controls

| Action | How |
|---|---|
| **Move** | Drag the item. Positions snap to whole canvas units. Or use the arrow keys; hold `Shift` for steps of 10 |
| **Resize** | Drag the selected item's bottom-right corner; width and height scale separately. Or turn the mouse wheel over any item to scale it evenly |
| **Rotate** | `R` or the **Rotate** button. Turns 90° about the item's center |
| **Hide** | `H` or the **Hide** button. The item leaves the canvas and its LEDs turn off. Select it in the device list and press **Show** (or `H`) to bring it back |
| **ARGB strip length** | `+` / `−` (hold `Shift` for 10), or the **−** / **+** buttons. Only for zones whose length OpenRGB lets you change. The length is stored in OpenRGB, which then re-enumerates |
| **Deselect** | `Esc`, or click empty canvas |

![An ARGB strip selected, with its details in the status bar](images/selected-strip.png)

Items always stay inside the canvas. Scale is limited to 0.2–60× per axis.

## Saving

There is no Save button. Every change is written to `canvas-led.cfg` next to the exe, through a temporary file that is renamed into place, so a crash cannot leave a half-written layout. See [Configuration File](Configuration-File).

Items are matched to hardware by `device|location|zone`, so a device keeps its place across restarts and even when OpenRGB lists devices in another order. A device that is unplugged keeps its saved position for when it returns.

## Tray and minimizing

- **Closing the window (X)** hides it to the notification area. The LEDs keep running.
- **Left-click the tray icon** to bring the window back.
- **Right-click the tray icon** for **Show** and **Exit**. Only **Exit** really quits.
- While the window is minimized or in the tray, the preview is not drawn at all, so CPU use drops to about 0%.

Next: [Effects](Effects)
