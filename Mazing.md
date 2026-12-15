# Mazing

In this game you build towers right in the creeps' way, and they walk around them. This page covers why that's fun, and the one rule that keeps it fair.

## What it is

Many tower defense games have a fixed road with towers beside it. In a **mazing** game there's no road. The creeps take the shortest open route, and every tower you place can change it. A good maze makes them walk back and forth past as many towers as possible.

That means each tower does two jobs: it shoots, and it's a wall.

But what stops you from walling off the creeps completely? A rule: there must always be a way through. Games handle this in different ways. Some let creeps attack the wall, and others refuse the placement. This one refuses it up front, by greying out the tile.

## How this project uses it

Checking a tile is a "what if" question. The board pretends there's a tower on it, looks for a route, and then takes the tower away again:

```gdscript
func can_build(tile: Vector2i) -> bool:
	if not is_open(tile):
		return false
	# A tile off the current route can't block it, so only route tiles need a search.
	if not route.has(tile):
		return true
	_grid.set_point_solid(tile, true)                        # pretend
	var still_reachable := not _find_route().is_empty()
	_grid.set_point_solid(tile, false)                       # undo
	return still_reachable
```

([scripts/rules/board.gd, lines 37-47](https://github.com/mikeciav/tower-defense-poc/blob/6cc6cc53506797b6fafcb6ffba346274acabf571/scripts/rules/board.gd#L37-L47))

Note the shortcut in the middle. If a tile isn't on the creeps' current route, building there can't block that route, so there's no need to search. That cuts nearly two hundred searches down to a dozen or two.

`BoardView` asks this question for each tile on the route whenever something changes, and draws the blocked ones in grey ([scripts/board_view.gd, lines 70-77](https://github.com/mikeciav/tower-defense-poc/blob/6cc6cc53506797b6fafcb6ffba346274acabf571/scripts/board_view.gd#L70-L77)).

To see it in action, build a wall across the board with one gap. The gap turns grey, and so do the tiles directly above and below it, since blocking any of them seals the wall!

## Gotchas

- **A longer route isn't automatically a better one.** A straight wall makes creeps walk further, but only the towers next to the gap can reach them. A maze pays off when the detour passes lots of towers.
- **Building mid-wave would need more rules.** A new tower could trap a creep that's already past the gap, or land right on top of one. This game avoids the whole problem by only allowing building between waves.

## Related

- [Grids and pathfinding](Grids-and-Pathfinding) - how the route is found
- [Input events and touch](Input-Events-and-Touch) - how a tap becomes a tile
- [Creep types and balancing](Creep-Types-and-Balancing) - tuning the numbers so mazes pay off
- [Upgrading and selling towers](Upgrading-and-Selling-Towers) - why upgrades pay off where the maze doubles back
