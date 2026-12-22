# Frame time and fixed steps

A phone might draw this game 60 times a second, or 120, or 30 when it's struggling. This page covers how the creeps still walk at the same speed on all of them.

## What it is

Each time the engine draws a new picture, aka a **frame**, it calls `_process(delta)` on every node that has one. `delta` is the number of seconds since the last frame, usually a small number like 0.016.

Without `delta`, speed would depend on the phone. Moving a creep 2 pixels per frame covers 120 pixels a second at 60 frames per second, but 240 at 120. Multiplying by `delta` fixes that: `speed * delta` is the distance to cover in *this* frame, however long it took.

That's enough for simple movement, but it leaves a problem. What if one frame takes half a second? The creep moves a long way in a single jump, possibly right past a tower that should have shot it.

The fix is a **fixed time step**. Instead of one big jump, the game splits the elapsed time into small equal steps and runs them one at a time. A slow frame runs more steps, a fast frame runs fewer, and every phone gets the same result.

## How this project uses it

The screen passes `delta` to the rules every frame:

```gdscript
func _process(delta: float) -> void:
	game.advance(minf(delta, MAX_FRAME_SECONDS))   # never more than 0.25 seconds
```

([scripts/game_screen.gd, lines 28-29](https://github.com/mikeciav/tower-defense-poc/blob/6cc6cc53506797b6fafcb6ffba346274acabf571/scripts/game_screen.gd#L28-L29))

The rules save that time up and spend it in steps of 1/60 of a second:

```gdscript
func advance(seconds: float) -> void:
	_unspent_time += seconds
	while phase == Phase.WAVE and _unspent_time >= STEP:
		_unspent_time -= STEP
		_step()                      # move creeps, fire towers, check for the end
```

([scripts/rules/game.gd, lines 66-72](https://github.com/mikeciav/tower-defense-poc/blob/6cc6cc53506797b6fafcb6ffba346274acabf571/scripts/rules/game.gd#L66-L72))

Inside a step, everything uses the same fixed amount of time, such as `config.creep_speed * STEP` for movement. Any time left over that's shorter than a step is kept for the next frame.

Another big benefit is testing. `game.advance(60.0)` plays a full minute instantly. One test runs the same wave in a single 30-second call and in 3,600 tiny ones, and checks that both end the same way ([tests/test_game.gd, lines 129-136](https://github.com/mikeciav/tower-defense-poc/blob/6cc6cc53506797b6fafcb6ffba346274acabf571/tests/test_game.gd#L129-L136)).

## Gotchas

- **Cap the frame time.** If the game freezes or sits in the background, the next `delta` can be huge, and the wave would leap ahead without you. This project never plays more than 0.25 seconds per frame, so the game simply pauses instead.
- **Order within a step matters.** Creeps move, leaks are counted, and then towers fire. Important note: swapping those changes who wins a close call, so the order is written into the design and shouldn't be changed casually.

## Related

- [Game engines and Godot](Game-Engines-and-Godot) - the game loop that calls `_process`
- [Separating rules from visuals](Separating-Rules-from-Visuals) - why the rules are handed time instead of reading a clock
- [Headless testing](Headless-Testing) - tests that skip through time
- [Tower attacks](Tower-Attacks) - the laser's ramp, counted in steps
- [Turrets and projectiles](Turrets-and-Projectiles) - bombs counting down in steps
- [Testing tools](Testing-Tools) - fast forward runs more steps per frame
- [Godot docs: Idle and physics processing](https://docs.godotengine.org/en/stable/tutorials/scripting/idle_and_physics_processing.html)
