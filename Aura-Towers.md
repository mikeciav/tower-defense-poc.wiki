# Aura towers

Aura towers never attack. They make the towers around them faster or stronger. This page covers how one function gives every tower its buffs, and how an aura's square reach is measured.

## What it is

An **aura**, aka a passive buff, is an effect that applies to everything in an area for as long as the source is there. The Speed Aura makes nearby towers attack more often, and the Damage Aura makes them hit harder. Auras of the same kind **don't stack**: if two damage auras reach a tower, only the stronger one counts.

That makes placement a puzzle of its own. An aura is worth the most where lots of towers sit close together - which is also where a maze doubles back on itself.

## How this project uses it

Every attack already asked one function for its numbers: `stats_for(tower)`. Auras only needed that function to add the bonuses around the tower:

```gdscript
func stats_for(tower) -> TowerLevel:
	var stats: TowerLevel = config.tower_types[tower.type].levels[tower.level - 1]
	if is_aura(tower):
		return stats
	return TowerLevel.new(stats.cost, roundi(stats.damage * (1.0 + aura_bonus(tower, "damage"))),
		stats.cooldown / (1.0 + aura_bonus(tower, "speed")))
```

([scripts/rules/game.gd, lines 85-90](https://github.com/mikeciav/tower-defense-poc/blob/fc8d6c65fc1e84e1991e19730d4edd7856e22939/scripts/rules/game.gd#L85-L90))

So the cannon's bombs, the railgun's line and the laser's ramp were all buffed without touching their attack classes. Note that "+20% speed" divides the time between attacks by 1.2 instead of cutting it by 20%: five attacks per second becomes six, which is exactly 20% more.

The reach is a **square**, not a circle. A tower counts if it's within range across, down *or* diagonally - the larger of the two distances, aka the **Chebyshev distance**:

```gdscript
var offset: Vector2i = (aura.tile - tower.tile).abs()
if options.get("aura") == kind and maxi(offset.x, offset.y) <= aura_range(aura):
	best = maxf(best, options.aura_bonuses[aura.level - 1])   # the strongest aura counts
```

([scripts/rules/game.gd, lines 107-115](https://github.com/mikeciav/tower-defense-poc/blob/fc8d6c65fc1e84e1991e19730d4edd7856e22939/scripts/rules/game.gd#L107-L115))

A range of 2 covers a 5 x 5 square, 3 covers 7 x 7, and 4 covers 9 x 9. Tapping an aura draws that square on the board.

## Gotchas

- **Circles and squares disagree at the corners.** The first version measured a normal straight-line distance, which made a circle. A tower two squares away diagonally is about 2.8 squares away in a straight line, so it missed out. On a grid, players expect the square.
- **One central function pays off again.** Because every attack reads its numbers from `stats_for`, adding auras was one change instead of five. It's the same reason the targeting modes were a single change.
- **Damage stays a whole number.** A +35% bonus on 15 damage is 20.25, rounded to 20.
- **Stacking was a balance risk, so it went.** The first version added auras up, so two +20% auras gave +40%. Once the Bank Robber arrived, stacked speed auras would have multiplied its income, so now only the strongest aura of each kind counts. Swapping a sum for a max was the whole change.

## Related

- [Tower attacks](Tower-Attacks) - the attacks auras make stronger
- [Upgrading and selling towers](Upgrading-and-Selling-Towers) - how auras grow with upgrades
- [Tower types and composition](Tower-Types-and-Composition) - an aura is a tower class with no attack
- [Grids and pathfinding](Grids-and-Pathfinding) - other ways of measuring distance on a grid
