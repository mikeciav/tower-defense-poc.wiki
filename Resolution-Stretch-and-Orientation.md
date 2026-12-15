# Resolution, stretch and orientation

Phones come in every shape and size. This page covers how the game picks a size to design for, stretches it to fit any screen, and stays upright when the phone is turned around.

## What it is

There are three settings to understand:

- **Base resolution**, aka the viewport size. This is the imaginary screen you design the game for. All positions and sizes in the game are in these units, no matter how big the real screen is.
- **Stretch mode** says how that imaginary screen gets scaled up or down to the real one. `canvas_items` scales everything 2D (sprites, text, UI) and redraws it at the real screen's resolution, so text stays sharp.
- **Stretch aspect** says what happens when the real screen's shape doesn't match the base one. `keep` adds black bars. `expand` grows the visible area instead, so a taller phone simply shows a bit more of the game.

**Orientation** is separate: it tells the phone whether the game runs landscape, portrait, or follows the sensor.

## How this project uses it

The project designs for a 720×1280 portrait screen, stretches it with `canvas_items`, and expands to fill taller phones:

```ini
window/size/viewport_width=720
window/size/viewport_height=1280
window/stretch/mode="canvas_items"   # scale 2D, keep text sharp
window/stretch/aspect="expand"       # taller phones show more, no black bars
window/handheld/orientation=5        # 5 = sensor portrait
```

([project.godot, lines 13-17](https://github.com/mikeciav/tower-defense-poc/blob/6cc6cc53506797b6fafcb6ffba346274acabf571/project.godot#L13-L17))

Portrait suits this game because the creeps walk from top to bottom, which fits a tall screen, and you can play it with one hand. **Sensor** portrait means the game flips when the phone is turned 180°, so it's never upside down.

## Gotchas

- **`expand` means the edges move.** On a phone that's taller than 16:9, the visible area is taller than 1280. Important note: anything pinned to "y = 1280" won't be at the bottom edge. Anchor UI to the screen edges or use containers instead, as covered in [UI controls and layout](UI-Controls-and-Layout).
- **Fitting a grid to the width means picking the column count, not just the square size.** The board is 11 squares of 64 pixels, 704 wide on a 720-wide design, so it runs nearly edge to edge. A 9-column board of 68-pixel squares left an empty strip down each side, and making 9 columns fill the width would have meant 80-pixel squares, bigger rather than smaller. The board also has to fit a 16:9 screen vertically: 17 rows of 64 plus the top bar and start button just squeeze into 1280 ([scripts/rules/game_config.gd, lines 46-47](https://github.com/mikeciav/tower-defense-poc/blob/63f95d7c13ae5263456a02aec03063a13c552d3f/scripts/rules/game_config.gd#L46-L47), [scripts/board_view.gd, line 8](https://github.com/mikeciav/tower-defense-poc/blob/63f95d7c13ae5263456a02aec03063a13c552d3f/scripts/board_view.gd#L8)). A test checks that the board fits, clears the top bar and start button, and fills the width.
- **Smaller squares are harder to tap.** Android recommends touch targets of about 48dp, roughly 7-9 mm. At 64 pixels on a typical phone, a square is a bit over 6 mm, which works because a tap only opens a menu with bigger buttons.
- **Rotation lock wins.** With rotation lock on, the phone won't flip the game even with sensor portrait. That's the phone respecting the user's setting, not a bug.
- **Orientation values are numbers.** `orientation=5` is sensor portrait and `4` is sensor landscape. Check the Godot docs before changing it, since the numbers aren't obvious.

## Related

- [UI controls and layout](UI-Controls-and-Layout) - anchoring UI so it survives `expand`
- [Godot projects](Godot-Projects) - where these settings live
- [Renderers](Renderers) - the other `project.godot` choice that affects how the game draws
- [Godot docs: Multiple resolutions](https://docs.godotengine.org/en/stable/tutorials/rendering/multiple_resolutions.html)
