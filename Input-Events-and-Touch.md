# Input events and touch

Every click, key press and finger touch reaches your code as an input event. This page follows an event from the screen to the script, and explains why a single tap on a phone can do two things at once.

## What it is

Godot turns raw input into `InputEvent` objects. Each kind of input has its own subclass, such as `InputEventMouseButton`, `InputEventKey` and `InputEventScreenTouch`. For mouse and touch events, each event is handed to the scene tree in three stages, and any stage can mark it as handled to stop it going further. (Keyboard and controller events have a couple of extra stages in the middle, covered in the Godot docs below.)

1. **`_input(event)`** - every node gets a first look. Good for global shortcuts.
2. **`_gui_input(event)`** - the `Control` under the pointer gets it, subject to its `mouse_filter`. See [UI controls and layout](UI-Controls-and-Layout).
3. **`_unhandled_input(event)`** - whatever nobody handled yet. This is the usual place for gameplay input that isn't tied to a control.

It's a lot like a servlet filter chain: each stage can act on the request or pass it along.

One important callout is **touch emulation**. Phones produce `InputEventScreenTouch` events, while desktops produce `InputEventMouseButton` events. With the project setting `emulate_mouse_from_touch` turned on (the default), Godot *also* turns each touch into a fake left click. That lets one piece of code handle both a phone and a laptop.

## How this project uses it

Touch emulation is turned on in the project file:

```ini
[input_devices]
pointing/emulate_mouse_from_touch=true   # each touch also arrives as a left click
```

([project.godot, lines 19-21](https://github.com/mikeciav/tower-defense-poc/blob/6cc6cc53506797b6fafcb6ffba346274acabf571/project.godot#L19-L21))

The board is a `Control`, so it listens in stage 2. It handles **only** left clicks and works out which tile was hit:

```gdscript
func _gui_input(event: InputEvent) -> void:
	var click := event as InputEventMouseButton        # null for anything else
	if click and click.pressed and click.button_index == MOUSE_BUTTON_LEFT:
		var tile := Vector2i((click.position / TILE_SIZE).floor())
		if _game.can_build(tile):
			tile_tapped.emit(tile)
```

([scripts/board_view.gd, lines 40-45](https://github.com/mikeciav/tower-defense-poc/blob/6cc6cc53506797b6fafcb6ffba346274acabf571/scripts/board_view.gd#L40-L45))

The position is measured from the board's own corner, so dividing by the tile size gives the column and row directly. Tiles that can't be built on never emit anything, which is what makes the grey ones feel dead.

The tests send every tap both as a mouse click and as a finger touch ([tests/test_building.gd, lines 154-172](https://github.com/mikeciav/tower-defense-poc/blob/6cc6cc53506797b6fafcb6ffba346274acabf571/tests/test_building.gd#L154-L172)).

## Gotchas

- **On a phone, one tap arrives twice.** First comes the emulated click, then the touch itself. Handling both `InputEventMouseButton` and `InputEventScreenTouch` in the same place would count every tap twice, so pick one.
- **The two halves of a tap can hit different things.** This one caused a real bug. Tapping Start with the tower menu open closed the menu on the click, and then the touch landed on the Start button that was now uncovered, so the wave started too. Closing the menu when the finger *lifts* fixed it ([scripts/tower_menu.gd, lines 33-38](https://github.com/mikeciav/tower-defense-poc/blob/6cc6cc53506797b6fafcb6ffba346274acabf571/scripts/tower_menu.gd#L33-L38)).
- **Test with touches, not just clicks.** That bug never showed up with a mouse. The tests only caught it once they started sending real touch events.
- **A tap is a press and a release.** Those are separate events, aka `pressed = true` and `pressed = false`. Check `pressed`, or a tap counts on both the way down and the way up.
- **Only the first finger is emulated.** Note that a second finger does *not* become a mouse click. Pinch-to-zoom or two-finger gestures will need real touch handling later.
- **Android's Back gesture quits the game by default.** It's easy to trigger by accident near the edge of the screen. This project turns that off with `config/quit_on_go_back=false` and decides for itself ([scripts/main.gd, lines 16-24](https://github.com/mikeciav/tower-defense-poc/blob/6cc6cc53506797b6fafcb6ffba346274acabf571/scripts/main.gd#L16-L24)).

## Related

- [UI controls and layout](UI-Controls-and-Layout) - `mouse_filter` and stage 2
- [GDScript basics](GDScript-Basics) - the syntax used in these callbacks
- [Mazing](Mazing) - which tiles can be tapped, and why
- [Headless testing](Headless-Testing) - how the input tests run without a screen
- [Godot docs: Using InputEvent](https://docs.godotengine.org/en/stable/tutorials/inputs/inputevent.html)
