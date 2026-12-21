# Tower attacks

Each of the five towers hits creeps in its own way. This page walks through the four special attacks - splash, line, long range and a ramping beam - the bit of geometry or bookkeeping behind each one, and how towers choose who to hit.

## What it is

Every attack answers the same two questions on its turn: **who gets hit**, and **how hard**. The basic tower's answer is "one creep, the same amount every time". The others change one of those answers:

| Tower | Who gets hit | How hard |
|---|---|---|
| Cannon | every creep near the target, aka **area of effect** | the same for each |
| Railgun | every creep along a straight line | the same for each |
| Sniper | one creep, from very far away | one big hit, rarely |
| Laser | one creep, held on to | more the longer it holds it, aka **damage that ramps up** |

All of them cost at least twice as much as a basic tower, so each one needs a situation where it's clearly the better buy.

## How this project uses it

**Cannon - splash.** It picks a target like the basic tower, then damages every creep within 2 squares of it. "Near" is just distance between centers:

```gdscript
for creep in game.creeps_near(center, radius):   # every creep within 2 squares
	game.damage(creep, stats.damage)
```

([scripts/rules/attacks/splash_attack.gd, lines 23-27](https://github.com/mikeciav/tower-defense-poc/blob/f8fc4125382c15c80a61201fd04dfe3d0cf6b8d0/scripts/rules/attacks/splash_attack.gd#L23-L27))

**Railgun - a line.** It fires from the tower, through its target, out to 5 squares. A creep counts as on the line if it's within half a square of it. Godot has a ready-made function for that: the closest point on a line segment to a creep. If that point is near enough, the creep is hit:

```gdscript
var direction := from.direction_to(game.creep_position(target))
var end: Vector2 = from + direction * options.line_length          # 5 squares out
...
if Geometry2D.get_closest_point_to_segment(spot, from, end).distance_to(spot) <= options.line_width / 2.0:
	game.damage(creep, stats.damage)
```

([scripts/rules/attacks/line_attack.gd, lines 25-31](https://github.com/mikeciav/tower-defense-poc/blob/f8fc4125382c15c80a61201fd04dfe3d0cf6b8d0/scripts/rules/attacks/line_attack.gd#L25-L31))

Note that the line keeps going past the target, so creeps behind it get hit too. That's why the railgun shines at the end of a long straight corridor in a maze.

**Sniper - nothing new!** It uses the exact same attack class as the basic tower, just with different numbers in the config: 5 squares of range, 45 damage, every 3 seconds ([scripts/rules/game_config.gd, lines 58-62](https://github.com/mikeciav/tower-defense-poc/blob/f8fc4125382c15c80a61201fd04dfe3d0cf6b8d0/scripts/rules/game_config.gd#L58-L62)). This is the payoff of giving towers attack objects instead of copying code.

**Laser - a lock and a ramp.** The laser has to remember two things between steps: which creep it's on, and for how long. Every half second it hits that creep for its base damage times a multiplier: 1x for the first second, 2x for the next, up to 4x from 3 seconds on ([scripts/rules/attacks/beam_attack.gd, lines 21-40](https://github.com/mikeciav/tower-defense-poc/blob/f8fc4125382c15c80a61201fd04dfe3d0cf6b8d0/scripts/rules/attacks/beam_attack.gd#L21-L40)). It only lets go when the creep dies or walks out of range, and then the ramp starts over.

Each tower's tests include one showing it beats basic towers for the same coins in its own situation: the cannon against a clump ([tests/test_cannon.gd](https://github.com/mikeciav/tower-defense-poc/blob/f8fc4125382c15c80a61201fd04dfe3d0cf6b8d0/tests/test_cannon.gd#L61-L64)), the railgun down a corridor ([tests/test_railgun.gd](https://github.com/mikeciav/tower-defense-poc/blob/f8fc4125382c15c80a61201fd04dfe3d0cf6b8d0/tests/test_railgun.gd#L50-L53)), the sniper 5 squares away where basic towers can't reach at all ([tests/test_sniper.gd](https://github.com/mikeciav/tower-defense-poc/blob/f8fc4125382c15c80a61201fd04dfe3d0cf6b8d0/tests/test_sniper.gd#L22-L32)), and the laser against one long-lived creep ([tests/test_laser.gd](https://github.com/mikeciav/tower-defense-poc/blob/f8fc4125382c15c80a61201fd04dfe3d0cf6b8d0/tests/test_laser.gd#L80-L83)).

### Targeting modes

Every tower picks its creep with its own **targeting mode**, set from the tower menu between waves: First (closest to the exit, the default), Last, Strong, Weak, Close or Far. All five attacks ask the same function for their target and pass their tower's mode, so one change gave every tower modes.

Each mode turns a creep into a score, and the highest score wins. Scoring this way means one loop handles every mode:

```gdscript
func _target_score(creep: Creep, distance_from_tower: float, mode: Targeting) -> float:
	match mode:
		Targeting.LAST:
			return -creep.distance          # least way walked = most way left
		Targeting.STRONG:
			return creep.hp
		Targeting.WEAK:
			return -creep.hp
```

([scripts/rules/game.gd, lines 223-253](https://github.com/mikeciav/tower-defense-poc/blob/49468dca4dd3f568ae158839e5adb5076ee32718/scripts/rules/game.gd#L223-L253))

Flipping the sign turns "most" into "least", so Weak is just Strong with a minus sign. Ties go to the creep closest to the exit.

## Gotchas

- **An effect drawn at hit time freezes in place.** The laser's beam was first drawn as a "shot" at each hit, pointing at wherever the creep was at that moment. Between hits, the creep walked on and the beam stayed put, so it looked stop-and-go. The fix was to draw the beam every frame from the laser's current target instead ([scripts/board_view.gd, lines 186-197](https://github.com/mikeciav/tower-defense-poc/blob/f8fc4125382c15c80a61201fd04dfe3d0cf6b8d0/scripts/board_view.gd#L186-L197)). One-off effects like the cannon's blast are fine as shots; anything continuous should be drawn from the current state.
- **Damage stays a whole number.** Creep health is an `int`, so the laser's ramp goes up in whole steps (1x, 2x, 3x, 4x) instead of smoothly. A smooth ramp would mean fractions of a hit point.
- **The first hit of a lock happens straight away.** The laser picks a creep and fires on the same step. That makes the ramp's timing easy to test: hits at 0, 0.5, 1.0 seconds, with multipliers 1, 1, 2, 2, 3...
- **Don't remove items from a list while looping over it.** The railgun loops over a copy, `game.creeps.duplicate()`, because a creep killed mid-loop is removed from `game.creeps` immediately.
- **A button group only updates on taps.** The six mode buttons share a `ButtonGroup`, so only one stays highlighted. But setting a button's state from code, as the menu does when it opens, skips the group, and a screenshot showed two modes highlighted at once. The menu now sets every button's state itself when it opens ([scripts/tower_menu.gd, line 92](https://github.com/mikeciav/tower-defense-poc/blob/49468dca4dd3f568ae158839e5adb5076ee32718/scripts/tower_menu.gd#L92)).
- **Some towers need extra numbers.** A splash radius or a line length only makes sense for one tower, so they live in a per-type `options` dictionary instead of on every level ([scripts/rules/game_config.gd, lines 46-69](https://github.com/mikeciav/tower-defense-poc/blob/f8fc4125382c15c80a61201fd04dfe3d0cf6b8d0/scripts/rules/game_config.gd#L46-L69)).

## Related

- [Tower types and composition](Tower-Types-and-Composition) - how each tower holds its attack
- [Turrets and projectiles](Turrets-and-Projectiles) - how towers aim and how bombs fly
- [Aura towers](Aura-Towers) - towers that make these attacks stronger
- [Grids and pathfinding](Grids-and-Pathfinding) - positions in tile units, which all of this geometry uses
- [Frame time and fixed steps](Frame-Time-and-Fixed-Steps) - why the laser counts time in steps
- [Godot docs: Geometry2D](https://docs.godotengine.org/en/stable/classes/class_geometry2d.html)
