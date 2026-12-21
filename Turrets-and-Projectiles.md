# Turrets and projectiles

Towers turn to face what they attack, and the cannon lobs real bombs that take time to land. This page covers how the turning is drawn, and why the bomb lives in the rules instead of being just a picture.

## What it is

There are two kinds of "animation" in this game, and they belong in different places:

- **Visual-only motion** changes how things look, but nothing about who wins. A turret swinging around to face its target is this kind. It lives in the drawing code.
- **Gameplay motion** changes the outcome. A bomb that takes half a second to land, and only hurts when it gets there, is this kind. It lives in the rules, so tests can check it and every phone plays it the same.

A good test for which kind something is: if the screen were switched off, would the game still play out differently? If yes, it's gameplay.

## How this project uses it

**Turning turrets.** Each tower is drawn in two layers: a base that stays still, and a turret picture drawn pointing up. To draw a turret at an angle, the code rotates the canvas around the tower's center, draws the picture, then puts the canvas back:

```gdscript
draw_set_transform(_to_pixels(tower.tile), turret_angle(tower) - UP)   # rotate around the tower
draw_texture_rect(TURRETS.get(tower.type, TURRETS.basic), Rect2(-size_px / 2.0, size_px), false)
draw_set_transform(Vector2.ZERO)                                       # back to normal
```

([scripts/board_view.gd, lines 239-243](https://github.com/mikeciav/tower-defense-poc/blob/a08956c125b125ac99a939e46fb87d8420c8d1c6/scripts/board_view.gd#L239-L243))

Every frame, each turret turns a little toward the angle it wants, instead of snapping there. `rotate_toward` handles the awkward part - always turning the short way round:

```gdscript
_facing[tower] = rotate_toward(turret_angle(tower), _aim.get(tower, UP), TURN_SPEED * delta)
```

([scripts/board_view.gd, lines 136-140](https://github.com/mikeciav/tower-defense-poc/blob/a08956c125b125ac99a939e46fb87d8420c8d1c6/scripts/board_view.gd#L136-L140))

The aim comes from each attack event, and for the laser from its beam every frame, so its turret tracks a walking creep.

**Bombs.** When the cannon fires, it doesn't hurt anyone. It creates a `Bomb` in the rules, aimed where its target *will be* when it lands. The game knows each creep's path and speed, so predicting that is a single call:

```gdscript
func future_position(creep: Creep, seconds: float) -> Vector2:
	return board.position_at(creep.distance + creep.speed * seconds)
```

([scripts/rules/game.gd, lines 300-302](https://github.com/mikeciav/tower-defense-poc/blob/a08956c125b125ac99a939e46fb87d8420c8d1c6/scripts/rules/game.gd#L300-L302))

Each fixed step, every bomb in the air counts down, and when one reaches zero it damages everything within 2 squares of where it landed ([scripts/rules/game.gd, lines 305-314](https://github.com/mikeciav/tower-defense-poc/blob/a08956c125b125ac99a939e46fb87d8420c8d1c6/scripts/rules/game.gd#L305-L314)). The screen draws the bomb from the same state, lifted into an arc with `sin`, so the drawing and the damage always agree ([scripts/board_view.gd, lines 129-133](https://github.com/mikeciav/tower-defense-poc/blob/a08956c125b125ac99a939e46fb87d8420c8d1c6/scripts/board_view.gd#L129-L133)).

## Gotchas

- **A visual-only bomb would lie.** If the damage happened at launch and the bomb was just a picture, the explosion would appear half a second after the creeps were already hurt, about a square behind them. Putting the bomb in the rules keeps what you see honest.
- **Aim at where the creep will be, not where it is.** Aiming at a creep's current spot would make every bomb land behind a walking target. Leading the target makes slow and normal creeps reliable to hit, while fast creeps can still outrun a bomb if their path bends.
- **A bomb outlives its target.** If another tower kills the target mid-flight, the bomb still lands and hits whatever is there. Bombs still in the air when a wave ends are cleared, so none land in the next wave.
- **Turning speed is a feel choice.** Instant snapping looks robotic; very slow turning looks like the tower is aiming at the wrong creep. 14 radians per second turns a full circle in under half a second.

## Related

- [Tower attacks](Tower-Attacks) - what each tower does when it fires
- [Frame time and fixed steps](Frame-Time-and-Fixed-Steps) - why bombs count down in fixed steps
- [Separating rules from visuals](Separating-Rules-from-Visuals) - where each kind of motion lives
- [Godot docs: rotate_toward](https://docs.godotengine.org/en/stable/classes/class_%40globalscope.html#class-globalscope-method-rotate-toward)
