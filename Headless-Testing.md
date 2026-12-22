# Headless testing

Tests for this game run without a window, aka **headless**, straight from the terminal. This page covers how a Godot test script works, how `make check` runs them, and two traps that make Godot look like it passed when it didn't.

## What it is

Godot can run with `--headless`, which skips creating a window and drawing anything. Pair it with `--script`, and Godot runs one script as the whole program instead of opening the game. That's the equivalent of running a JUnit class from the command line.

A test script extends `SceneTree` (the object that runs the game) instead of a node. Godot calls its `_initialize()` when it starts. The test sets something up, pokes at it, checks the results, and calls `quit(0)` for a pass or `quit(1)` for a failure. This project doesn't use a test framework yet - a small shared base script is enough for now.

## How this project uses it

The shared part lives in `tests/support/headless_test.gd`. It runs the tests, keeps track of failures, and quits with the right code ([tests/support/headless_test.gd](https://github.com/mikeciav/tower-defense-poc/blob/6cc6cc53506797b6fafcb6ffba346274acabf571/tests/support/headless_test.gd#L1-L31)). Each test file extends it and fills in `run_tests()`.

There are two kinds of tests. **Rules tests** are plain and fast, since the rules don't need a screen:

```gdscript
game.start_wave()
game.advance(5.4)                  # skip ahead 5.4 seconds, instantly
expect_eq(game.lives, 5, "creep is still walking (11 tiles at 2 per second)")
game.advance(0.2)
expect_eq(game.lives, 4, "creep reached the exit")
```

([tests/test_game.gd](https://github.com/mikeciav/tower-defense-poc/blob/6cc6cc53506797b6fafcb6ffba346274acabf571/tests/test_game.gd#L66-L72))

**Screen tests** load the real scenes and tap on them. Layout takes a frame or two to settle, so these tests wait with `await process_frame` before checking anything:

```gdscript
Input.parse_input_event(_press(root.get_final_transform() * at, pressed))   # a fake tap
await process_frame                                                        # let the game react
```

([tests/test_building.gd, lines 154-158](https://github.com/mikeciav/tower-defense-poc/blob/6cc6cc53506797b6fafcb6ffba346274acabf571/tests/test_building.gd#L154-L158))

`make check` runs every `tests/test_*.gd` file through a wrapper script:

```make
check: import
	@for t in $(TESTS); do \
		tools/godot-headless.sh --script "res://$$t" || exit 1; \
	done
```

([Makefile, lines 11-15](https://github.com/mikeciav/tower-defense-poc/blob/6cc6cc53506797b6fafcb6ffba346274acabf571/Makefile#L11-L15))

To run the tests, use the following:

```bash
make check   # prints one PASS line per test file
```

## Gotchas

The first two are why the wrapper, `tools/godot-headless.sh`, exists:

- **Godot exits 0 even when a script fails to parse.** A typo in a test prints `SCRIPT ERROR: Parse Error` and then exits successfully, so a naive `make check` would pass. The wrapper reads the output and fails on any error line ([tools/godot-headless.sh, lines 27-30](https://github.com/mikeciav/tower-defense-poc/blob/6cc6cc53506797b6fafcb6ffba346274acabf571/tools/godot-headless.sh#L27-L30)).
- **A crashing test runs forever.** If a test hits an error halfway through, it never reaches `quit()`, and Godot keeps running, waiting for a quit that never comes. The wrapper kills any run that takes longer than `GODOT_TIMEOUT` seconds (60 by default) and reports it as a failure ([tools/godot-headless.sh, lines 14-22](https://github.com/mikeciav/tower-defense-poc/blob/6cc6cc53506797b6fafcb6ffba346274acabf571/tools/godot-headless.sh#L14-L22)).
- **Fake input isn't always realistic input.** Sending only mouse clicks hid a bug that real fingers triggered. See [Input events and touch](Input-Events-and-Touch) for the full story.

## Related

- [GDScript basics](GDScript-Basics) - the language the tests are written in
- [Separating rules from visuals](Separating-Rules-from-Visuals) - what makes the rules tests so simple
- [Frame time and fixed steps](Frame-Time-and-Fixed-Steps) - how tests skip through time
- [Input events and touch](Input-Events-and-Touch) - what the tap tests check
- [Scenes and nodes](Scenes-and-Nodes) - loading and instancing a scene
- [Creep types and balancing](Creep-Types-and-Balancing) - tests that guard the difficulty
- [Testing tools](Testing-Tools) - tools for testing by hand
- [Godot docs: Command line tutorial](https://docs.godotengine.org/en/stable/tutorials/editor/command_line_tutorial.html)
