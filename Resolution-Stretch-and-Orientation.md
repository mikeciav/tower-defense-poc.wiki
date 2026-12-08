# Resolution, stretch and orientation

Phones come in every shape and size. This page covers how the game picks a size to design for, stretches it to fit any screen, and stays landscape when the phone is turned around.

## What it is

There are three settings to understand:

- **Base resolution**, aka the viewport size. This is the imaginary screen you design the game for. All positions and sizes in the game are in these units, no matter how big the real screen is.
- **Stretch mode** says how that imaginary screen gets scaled up or down to the real one. `canvas_items` scales everything 2D (sprites, text, UI) and redraws it at the real screen's resolution, so text stays sharp.
- **Stretch aspect** says what happens when the real screen's shape doesn't match the base one. `keep` adds black bars. `expand` grows the visible area instead, so a wider phone simply shows a bit more of the game.

**Orientation** is separate: it tells the phone whether the game runs landscape, portrait, or follows the sensor.

## How this project uses it

The project designs for a 1280×720 landscape screen, stretches it with `canvas_items`, and expands to fill wider phones:

```ini
window/size/viewport_width=1280
window/size/viewport_height=720
window/stretch/mode="canvas_items"   # scale 2D, keep text sharp
window/stretch/aspect="expand"       # wider phones show more, no black bars
window/handheld/orientation=4        # 4 = sensor landscape
```

([project.godot, lines 12-16](https://github.com/mikeciav/tower-defense-poc/blob/9d32c9cfb0a33d4b8bab16559f3fc622eb8f2fbc/project.godot#L12-L16))

Landscape suits a tower defense map, since maps are usually wider than they are tall. **Sensor** landscape means the game flips when the phone is turned 180°, so it's never upside down.

## Gotchas

- **`expand` means the edges move.** On a phone that's wider than 16:9, the visible area is wider than 1280. Important note: anything pinned to "x = 1280" won't be at the right edge. Anchor UI to the screen edges instead, as covered in [UI controls and layout](UI-Controls-and-Layout).
- **Rotation lock wins.** With rotation lock on, the phone won't flip the game even with sensor landscape. That's the phone respecting the user's setting, not a bug.
- **Orientation values are numbers.** `orientation=4` is sensor landscape. Check the Godot docs before changing it, since the numbers aren't obvious.

## Related

- [UI controls and layout](UI-Controls-and-Layout) - anchoring UI so it survives `expand`
- [Godot projects](Godot-Projects) - where these settings live
- [Renderers](Renderers) - the other `project.godot` choice that affects how the game draws
- [Godot docs: Multiple resolutions](https://docs.godotengine.org/en/stable/tutorials/rendering/multiple_resolutions.html)
