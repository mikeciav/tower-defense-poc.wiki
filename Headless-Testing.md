# Headless testing

Tests for this game run without a window, aka **headless**, straight from the terminal. This page covers how a Godot test script works, how `make check` runs them, and two traps that make Godot look like it passed when it didn't.

## What it is

Godot can run with `--headless`, which skips creating a window and drawing anything. Pair it with `--script`, and Godot runs one script as the whole program instead of opening the game. That's the equivalent of running a JUnit class from the command line.

A test script extends `SceneTree` (the object that runs the game) instead of a node. Godot calls its `_initialize()` when it starts. The test loads a scene, pokes at it, checks the results, and calls `quit(0)` for a pass or `quit(1)` for a failure. This project doesn't use a test framework yet - plain scripts are enough for now.

## How this project uses it

Each test follows the same shape. Here's the start of the main scene test:

```gdscript
extends SceneTree

func _initialize() -> void:
	_run.call_deferred()          # run once startup finishes and the tree is set up

func _run() -> void:
	var main: Control = load("res://scenes/main.tscn").instantiate()
	root.add_child(main)          # add the scene to the tree, like the game would
```

([tests/test_main.gd, lines 1-12](https://github.com/mikeciav/tower-defense-poc/blob/9d32c9cfb0a33d4b8bab16559f3fc622eb8f2fbc/tests/test_main.gd#L1-L12))

`make check` runs every `tests/test_*.gd` file through a wrapper script:

```make
check: import
	@for t in $(TESTS); do \
		tools/godot-headless.sh --script "res://$$t" || exit 1; \
	done
```

([Makefile, lines 11-15](https://github.com/mikeciav/tower-defense-poc/blob/9d32c9cfb0a33d4b8bab16559f3fc622eb8f2fbc/Makefile#L11-L15))

To run the tests, use the following:

```bash
make check   # prints PASS: test_main and PASS: test_project_settings
```

## Gotchas

The wrapper, `tools/godot-headless.sh`, exists because of two traps:

- **Godot exits 0 even when a script fails to parse.** A typo in a test prints `SCRIPT ERROR: Parse Error` and then exits successfully, so a naive `make check` would pass. The wrapper reads the output and fails on any error line ([tools/godot-headless.sh, lines 27-30](https://github.com/mikeciav/tower-defense-poc/blob/9d32c9cfb0a33d4b8bab16559f3fc622eb8f2fbc/tools/godot-headless.sh#L27-L30)).
- **A crashing test runs forever.** If a test hits an error halfway through, it never reaches `quit()`, and Godot keeps running, waiting for a quit that never comes. The wrapper kills any run that takes longer than `GODOT_TIMEOUT` seconds (60 by default) and reports it as a failure ([tools/godot-headless.sh, lines 14-22](https://github.com/mikeciav/tower-defense-poc/blob/9d32c9cfb0a33d4b8bab16559f3fc622eb8f2fbc/tools/godot-headless.sh#L14-L22)).
- **Calling `_unhandled_input` directly skips the UI.** The input tests call the script's callback directly, which proves the counting logic but not that taps get past the UI. That's why the test also checks `mouse_filter` on every control. See [UI controls and layout](UI-Controls-and-Layout).

## Related

- [GDScript basics](GDScript-Basics) - the language the tests are written in
- [Input events and touch](Input-Events-and-Touch) - what the tap tests check
- [Scenes and nodes](Scenes-and-Nodes) - loading and instancing a scene
- [Godot docs: Command line tutorial](https://docs.godotengine.org/en/stable/tutorials/editor/command_line_tutorial.html)
