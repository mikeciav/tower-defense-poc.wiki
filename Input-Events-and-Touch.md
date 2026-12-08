# Input events and touch

Every click, key press and finger touch reaches your code as an input event. This page follows an event from the screen to the script, and explains why a single tap on a phone could easily be counted twice.

## What it is

Godot turns raw input into `InputEvent` objects. Each kind of input has its own subclass, such as `InputEventMouseButton`, `InputEventKey` and `InputEventScreenTouch`. For mouse and touch events, each event is handed to the scene tree in three stages, and any stage can mark it as handled to stop it going further. (Keyboard and controller events have a couple of extra stages in the middle, covered in the Godot docs below.)

1. **`_input(event)`** - every node gets a first look. Good for global shortcuts.
2. **`_gui_input(event)`** - the `Control` under the pointer gets it, subject to its `mouse_filter`. See [UI controls and layout](UI-Controls-and-Layout).
3. **`_unhandled_input(event)`** - whatever nobody handled yet. This is the usual place for gameplay input, since it only fires once the UI has had its chance.

It's a lot like a servlet filter chain: each stage can act on the request or pass it along.

One important callout is **touch emulation**. Phones produce `InputEventScreenTouch` events, while desktops produce `InputEventMouseButton` events. With the project setting `emulate_mouse_from_touch` turned on (the default), Godot *also* turns each touch into a fake left click. That lets one piece of code handle both a phone and a laptop.

## How this project uses it

Touch emulation is turned on in the project file:

```ini
[input_devices]
pointing/emulate_mouse_from_touch=true   # each touch also arrives as a left click
```

([project.godot, lines 18-20](https://github.com/mikeciav/tower-defense-poc/blob/9d32c9cfb0a33d4b8bab16559f3fc622eb8f2fbc/project.godot#L18-L20))

The script then handles **only** left mouse presses:

```gdscript
func _unhandled_input(event: InputEvent) -> void:
	var click := event as InputEventMouseButton
	if click and click.pressed and click.button_index == MOUSE_BUTTON_LEFT:
		register_tap()
```

([scripts/main.gd, lines 8-13](https://github.com/mikeciav/tower-defense-poc/blob/9d32c9cfb0a33d4b8bab16559f3fc622eb8f2fbc/scripts/main.gd#L8-L13))

On a phone, a tap arrives twice: once as a touch and once as an emulated click. Since the script ignores the touch, each tap counts once. On a laptop, a real click counts once too. The tests check this, including that a raw touch, a finger lift and a right click don't count:

```gdscript
main._unhandled_input(touch)   # raw InputEventScreenTouch
_expect(counter.text == "Taps: 1", "raw touch ignored (arrives as emulated click), got '%s'" % counter.text)
```

([tests/test_main.gd, lines 19-34](https://github.com/mikeciav/tower-defense-poc/blob/9d32c9cfb0a33d4b8bab16559f3fc622eb8f2fbc/tests/test_main.gd#L19-L34))

## Gotchas

- **Handling both touch and mouse double-counts.** It's tempting to handle `InputEventScreenTouch` "for the phone" and `InputEventMouseButton` "for desktop". With emulation on, a phone sends both, so every tap counts twice. Pick one.
- **A tap is two events.** Pressing and lifting a finger are separate events, aka `pressed = true` and `pressed = false`. Check `pressed`, or a tap counts on both the way down and the way up.
- **Only the first finger is emulated.** Note that a second finger does *not* become a mouse click. Pinch-to-zoom or two-finger gestures will need real touch handling later.
- **UI can swallow events before they get here.** If `_unhandled_input` never fires, check `mouse_filter` on every control above it. See [UI controls and layout](UI-Controls-and-Layout).

## Related

- [UI controls and layout](UI-Controls-and-Layout) - `mouse_filter` and stage 2
- [GDScript basics](GDScript-Basics) - callbacks and the `as` cast
- [Headless testing](Headless-Testing) - how the input tests run without a screen
- [Godot docs: Using InputEvent](https://docs.godotengine.org/en/stable/tutorials/inputs/inputevent.html)
