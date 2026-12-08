# GDScript basics

GDScript is Godot's built-in scripting language. It looks a lot like Python, with optional types that feel familiar coming from Java. This page covers just enough to read the game's scripts.

## What it is

A GDScript file (`.gd`) is a class. It's attached to a node, and it **extends** that node's type, so the script can use everything the node already does. Indentation defines blocks, like Python, and tabs are the convention.

The script needs four pieces to do anything useful:

- **`extends`** - the node type this script builds on, aka its superclass.
- **Variables** - `var name: Type = value`. The `: Type` part is optional, but it catches mistakes early, so this project always uses it.
- **Functions** - `func name(arg: Type) -> ReturnType:`.
- **Callbacks** - functions with a leading underscore, like `_ready()` or `_unhandled_input()`, that the engine calls for you at the right time. This is the "engine calls you" idea from [Game engines and Godot](Game-Engines-and-Godot).

## How this project uses it

Here's the whole game script, `scripts/main.gd`:

```gdscript
extends Control                     # this script is a Control node

var tap_count: int = 0

@onready var _tap_label: Label = $VBox/TapCount   # found once the scene is ready


func _unhandled_input(event: InputEvent) -> void:  # engine calls this for input
	var click := event as InputEventMouseButton     # cast; null if it's another type
	if click and click.pressed and click.button_index == MOUSE_BUTTON_LEFT:
		register_tap()


func register_tap() -> void:
	tap_count += 1
	_tap_label.text = "Taps: %d" % tap_count       # % works like String.format
```

([scripts/main.gd](https://github.com/mikeciav/tower-defense-poc/blob/9d32c9cfb0a33d4b8bab16559f3fc622eb8f2fbc/scripts/main.gd#L1-L18))

A few pieces of syntax are worth calling out:

- **`$VBox/TapCount`** is shorthand for `get_node("VBox/TapCount")` - it looks up a child node by its path in the scene tree. See [Scenes and nodes](Scenes-and-Nodes).
- **`@onready`** delays setting the variable until the node and its children are in the tree. Without it, `$VBox/TapCount` would run too early and come back `null`.
- **`event as InputEventMouseButton`** is a safe cast. If `event` is some other kind of input, `click` is `null`, and the `if` skips it.
- **`:=`** declares a variable and infers its type from the right-hand side, a bit like `var` in Java.
- **A leading underscore** on a name you define (like `_tap_label`) is just a convention for "private".

## Gotchas

- **`@onready` matters.** Note that a plain `var _tap_label = $VBox/TapCount` runs when the script object is created, before the children exist, so it ends up `null`.
- **Tabs, not spaces.** Mixing them gives a parse error. Godot's editor uses tabs by default.

## Related

- [Scenes and nodes](Scenes-and-Nodes) - what scripts attach to
- [Input events and touch](Input-Events-and-Touch) - what `_unhandled_input` receives
- [Headless testing](Headless-Testing) - scripts that extend `SceneTree` instead of a node
- [Godot docs: GDScript reference](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_basics.html)
