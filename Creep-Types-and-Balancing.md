# Creep types and balancing

This page covers how the game describes different kinds of creeps, and how the numbers were tuned so that good mazes win and lazy ones lose.

## What it is

There are two ideas here.

**Data-driven design** means describing things as data instead of code. A tough creep and a fast creep don't need their own classes, since they only differ by two numbers and a picture. It's the same reason you'd put feature limits in a config table instead of writing a subclass per pricing plan.

**Balancing** is tuning those numbers until the game is fair: winnable with a good plan, but not with a careless one. The catch is that it's easy to guess wrong, so this project checks the guesses by simulating thousands of games.

## How this project uses it

Every creep type is a line in the config, and every wave is a list of how many of each type enter:

```gdscript
var creep_types: Dictionary[String, CreepType] = {
	"normal": CreepType.new(50, 2.0),    # health, tiles per second
	"tough": CreepType.new(100, 1.4),
	"fast": CreepType.new(35, 5.0),
}
var waves: Array[Dictionary] = [
	{"normal": 5},
	{"normal": 8},
	{"normal": 6, "fast": 4},
```

([scripts/rules/game_config.gd, lines 10-28](https://github.com/mikeciav/tower-defense-poc/blob/76b2292afba4c31d0637377bfae2fa02179f755d/scripts/rules/game_config.gd#L10-L28))

Adding a fourth type takes two changes: one line here, and one picture in `BoardView.CREEPS` ([scripts/board_view.gd, lines 11-15](https://github.com/mikeciav/tower-defense-poc/blob/76b2292afba4c31d0637377bfae2fa02179f755d/scripts/board_view.gd#L11-L15)). A test checks that every type has its own picture, so forgetting the second change fails `make check` instead of crashing the game.

Within a wave, the types are spread evenly instead of arriving in clumps. Each creep gets a "place" between 0 and 1 within its own type, and the wave is sorted by place ([scripts/rules/game.gd, lines 77-87](https://github.com/mikeciav/tower-defense-poc/blob/76b2292afba4c31d0637377bfae2fa02179f755d/scripts/rules/game.gd#L77-L87)). So `{"normal": 4, "tough": 2}` comes out as normal, tough, normal, normal, tough, normal.

Later waves get tougher. From wave 6, each wave adds 40% of a creep's base health:

```gdscript
func _health_scale() -> float:
	return 1.0 + config.health_growth * maxi(0, wave - config.growth_starts_after)
```

([scripts/rules/game.gd, lines 110-111](https://github.com/mikeciav/tower-defense-poc/blob/76b2292afba4c31d0637377bfae2fa02179f755d/scripts/rules/game.gd#L110-L111))

## Gotchas

- **Sending creeps closer together barely made the game harder.** That was the first guess, and simulations proved it wrong. Towers either keep up with one creep at a time or they don't, so packing creeps closer mostly just shortens the wave. Health was the number that mattered.
- **Without tougher late waves, mazing didn't pay off.** At flat health, two rows of towers beside a straight path won every wave, so there was no reason to build a maze at all. Now those rows lose around wave 9, while a winding maze wins.
- **Small changes can cancel each other out.** One extra starting tower and closer creeps went in together, and wave 1 stayed exactly as hard as before. It took a second extra tower to make a perfect wave 1 realistic.
- **Balance is tested like any other rule.** Three tests guard it: a sensible opening stops all of wave 1, a good maze wins all 10 waves, and rows without a maze lose ([tests/test_combat.gd, lines 82-108](https://github.com/mikeciav/tower-defense-poc/blob/76b2292afba4c31d0637377bfae2fa02179f755d/tests/test_combat.gd#L82-L108)). The winning maze was found by a search program, not designed by hand, so it looks a bit random. If a change to the numbers breaks it, that's a hint the game may have become unwinnable.

## Related

- [Mazing](Mazing) - why longer routes pay off
- [Separating rules from visuals](Separating-Rules-from-Visuals) - why the numbers live in one config file
- [Headless testing](Headless-Testing) - how the balance tests run
- [Upgrading and selling towers](Upgrading-and-Selling-Towers) - balancing the upgrade numbers
