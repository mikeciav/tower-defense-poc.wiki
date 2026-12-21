# Upgrading and selling towers

Towers can be upgraded twice, up to level 3, and sold for half of what they cost. This page covers how that works, and why the upgrade numbers had to be weaker than they first were.

## What it is

Upgrades and selling give coins two more uses besides building:

- **Upgrading** makes one tower stronger without using another square.
- **Selling** gets some coins back and frees the square, so you can reshape your maze.

The interesting part is the trade-off. Every coin spent on an upgrade is a coin not spent on a new tower, so upgrades need to be good in some spots and bad in others. Otherwise one option is always right, and there's no decision to make.

## How this project uses it

Each level is a line in the config, just like creep types:

```gdscript
var tower_levels: Array[TowerLevel] = [
	TowerLevel.new(10, 10, 1.0),     # cost to build, damage, seconds between shots
	TowerLevel.new(15, 15, 0.85),    # cost to upgrade to level 2
	TowerLevel.new(20, 22, 0.72),    # cost to upgrade to level 3
]
```

([scripts/rules/game_config.gd, lines 34-41](https://github.com/mikeciav/tower-defense-poc/blob/3e28b4fedfe5052e8863e95da7fd010c9b19e375/scripts/rules/game_config.gd#L34-L41))

Each tower remembers its level and everything spent on it, so selling can refund half of the total, rounded down:

```gdscript
func sell_value(tile: Vector2i) -> int:
	var tower := tower_at(tile)
	return 0 if tower == null else floori(tower.spent * config.sell_refund)
```

([scripts/rules/game.gd, lines 93-108](https://github.com/mikeciav/tower-defense-poc/blob/3e28b4fedfe5052e8863e95da7fd010c9b19e375/scripts/rules/game.gd#L93-L108))

Selling removes the tower from the board, so the route and the grey squares update straight away, the same as when building. Tapping a tower between waves opens the same pop-up menu used for building, with **Upgrade** and **Sell** in place of the tower button. One function handles all three buttons: it closes the menu and then sends the right signal ([scripts/tower_menu.gd, lines 80-82](https://github.com/mikeciav/tower-defense-poc/blob/3e28b4fedfe5052e8863e95da7fd010c9b19e375/scripts/tower_menu.gd#L80-L82)). Small dots under each tower show its level ([scripts/board_view.gd, lines 117-123](https://github.com/mikeciav/tower-defense-poc/blob/3e28b4fedfe5052e8863e95da7fd010c9b19e375/scripts/board_view.gd#L117-L123)).

## Gotchas

- **Strong upgrades made mazing pointless.** The first version made upgrades as good as building, or better: level 3 did 33 damage every 0.66 seconds. A handful of maxed-out towers in a straight line beside the path won the whole game. That was spotted in play, then confirmed by simulations.
- **Tougher creeps couldn't fix it.** Making the late waves harder hurt straight lines and mazes about equally, so there was no difficulty where the maze won and the lines lost. The fix was smaller upgrade steps. Now an upgrade adds about half the damage per coin of a new tower, so it only pays off where the maze passes a tower two or three times, or once the board is full.
- **A test guards it.** A search program found a straight-line strategy that beat the first version. That strategy is in the tests, which expect it to lose ([tests/test_combat.gd, lines 123-130](https://github.com/mikeciav/tower-defense-poc/blob/3e28b4fedfe5052e8863e95da7fd010c9b19e375/tests/test_combat.gd#L123-L130)). The test was run against both versions to prove it catches the problem: it fails with the old numbers and passes with the new ones. A test that passes either way proves nothing!
- **Check the cheap strategy, not just the clever one.** The balance tests first only checked that a good maze wins. Nothing checked that a lazy strategy loses, and that's exactly the hole that showed up in play.

## Related

- [Creep types and balancing](Creep-Types-and-Balancing) - the same balancing approach, applied to creeps
- [Mazing](Mazing) - where upgrades pay off
- [Signals](Signals) - how the menu buttons reach the rules
- [Tower types and composition](Tower-Types-and-Composition) - each tower type's levels and class
- [Aura towers](Aura-Towers) - upgrades that widen a buff
