# GDScript basics

GDScript is Godot's built-in scripting language. It looks a lot like Python, with optional types that feel familiar coming from Java. This page covers just enough to read the game's scripts.

## What it is

A GDScript file (`.gd`) is a class. Most scripts are attached to a node and **extend** that node's type, so the script can use everything the node already does. A script can also be a plain class that has nothing to do with nodes. Indentation defines blocks, like Python, and tabs are the convention.

There are four pieces you'll see in almost every script:

- **`extends`** - the type this script builds on, aka its superclass.
- **Variables** - `var name: Type = value`. The `: Type` part is optional, but it catches mistakes early, so this project always uses it.
- **Functions** - `func name(arg: Type) -> ReturnType:`.
- **Callbacks** - functions with a leading underscore, like `_ready()` or `_process()`, that the engine calls for you at the right time. This is the "engine calls you" idea from [Game engines and Godot](Game-Engines-and-Godot).

## How this project uses it

Here's most of `scripts/main.gd`, which switches between the home screen and a game:

```gdscript
extends Control                          # this script is a Control node

const GAME_SCREEN := preload("res://scenes/game_screen.tscn")

var config := GameConfig.new()
var game_screen: GameScreen              # null while on the home screen

@onready var home: HomeScreen = $HomeScreen   # found once the scene is ready


func _ready() -> void:                   # the engine calls this once, at the start
	home.play_pressed.connect(_start_game)


func _on_game_finished(won: bool) -> void:
	game_screen.queue_free()
	game_screen = null
	home.show_result("You won!" if won else "You lost")   # like won ? a : b
	home.show()
```

([scripts/main.gd](https://github.com/mikeciav/tower-defense-poc/blob/6cc6cc53506797b6fafcb6ffba346274acabf571/scripts/main.gd#L1-L39))

A few pieces of syntax are worth calling out:

- **`$HomeScreen`** is shorthand for `get_node("HomeScreen")` - it looks up a child node by its path. `%WaveLabel` is similar, but finds a uniquely named node anywhere in the scene. See [Scenes and nodes](Scenes-and-Nodes).
- **`@onready`** delays setting the variable until the node and its children are in the tree.
- **`:=`** declares a variable and infers its type from the right-hand side, a bit like `var` in Java.
- **`class_name GameScreen`** at the top of a file gives the class a name that every other script can use. There are no imports.
- **`preload`** loads a file when the script itself is loaded, so there's no delay when it's needed.
- **`"Lives %d" % game.lives`** fills in a string, like `String.format`.
- **A leading underscore** on a name you define (like `_start_game`) is just a convention for "private".

## Gotchas

- **`@onready` matters.** Note that a plain `var home = $HomeScreen` runs when the script object is created, before the children exist, so it ends up `null`.
- **`and` and `or` stop early,** like `&&` and `||` in Java. `if click and click.pressed` is safe even when `click` is `null`.
- **Tabs, not spaces.** Mixing them gives a parse error. Godot's editor uses tabs by default.

## Related

- [Scenes and nodes](Scenes-and-Nodes) - what scripts attach to
- [Signals](Signals) - the `.connect()` calls above
- [Input events and touch](Input-Events-and-Touch) - scripts that react to taps
- [Headless testing](Headless-Testing) - scripts that extend `SceneTree` instead of a node
- [Tower types and composition](Tower-Types-and-Composition) - what happens without a shared type
- [Godot docs: GDScript reference](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_basics.html)
