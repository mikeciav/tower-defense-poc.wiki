# Separating rules from visuals

The rules of this game - coins, lives, waves, combat - live in plain classes that know nothing about the screen. This page covers why, and how the two halves talk to each other.

## What it is

Most Godot tutorials put everything in scenes: the creep's script moves the creep, checks its health and takes a life when it escapes. That's quick to start with, but the rules end up scattered across many files.

The alternative is basically the service layer pattern. One set of classes owns the rules and the data, and the scenes act as thin controllers on top. The scenes do two jobs: draw whatever the rules say, and pass the player's taps along.

This buys you two things:

- **Rules are easy to test.** A test can play a whole game in a few milliseconds without opening a window.
- **Rules are easy to find.** To change how losing works, there's one file to open.

## How this project uses it

The code is split by folder:

```text
scripts/rules/        # the rules: no nodes, no taps, no drawing
├── game_config.gd    # every number worth tweaking
├── board.gd          # tiles, towers and the creeps' route
├── game.gd           # coins, lives, waves, combat
├── creep.gd
├── creep_type.gd     # health and speed of one kind of creep
├── tower_type.gd     # name, range and levels of one kind of tower
├── towers/           # one class per tower type
└── attacks/          # how towers hit creeps, shared between types
scripts/              # the visuals: screens, menu, drawing, taps
```

The rules classes extend `RefCounted` instead of a node. `RefCounted` is the closest thing to a plain Java object: it isn't part of the scene tree, and it's cleaned up once nothing refers to it.

```gdscript
class_name Game
extends RefCounted
```

([scripts/rules/game.gd, lines 1-4](https://github.com/mikeciav/tower-defense-poc/blob/6cc6cc53506797b6fafcb6ffba346274acabf571/scripts/rules/game.gd#L1-L4))

The two halves talk in three ways:

- **The screen calls functions**, such as `game.build_tower(tile)` or `game.start_wave()`. The rules decide whether the request is allowed.
- **The rules emit signals** when something changes. See [Signals](Signals) for more info.
- **The board drawing reads state** every frame. `BoardView` loops over `game.towers` and `game.creeps` and draws each one where the rules say it is ([scripts/board_view.gd, lines 55-67](https://github.com/mikeciav/tower-defense-poc/blob/6cc6cc53506797b6fafcb6ffba346274acabf571/scripts/board_view.gd#L55-L67)).

At this point you can change a rule and check it without ever looking at the game. Open `game_config.gd`, change a number, and run `make check` to see which rules it affects!

## Gotchas

- **Check rules in the rules, not just on the screen.** The menu disables a tower you can't afford, but `build_tower()` checks the coins again ([scripts/rules/game.gd, lines 44-50](https://github.com/mikeciav/tower-defense-poc/blob/6cc6cc53506797b6fafcb6ffba346274acabf571/scripts/rules/game.gd#L44-L50)). It's the same idea as validating on the server even when the form already did.
- **The rules measure in tiles, not pixels.** A creep at `(4, 2.5)` is halfway between two tiles. Only `BoardView` turns that into pixels, so the board can be drawn at any size without touching the rules.

## Related

- [Signals](Signals) - how the rules notify the screen
- [Frame time and fixed steps](Frame-Time-and-Fixed-Steps) - how the rules experience time without a clock
- [Grids and pathfinding](Grids-and-Pathfinding) - a rules class up close
- [Headless testing](Headless-Testing) - testing the rules without a window
- [Scenes and nodes](Scenes-and-Nodes) - the visual half
- [Creep types and balancing](Creep-Types-and-Balancing) - creeps described as data
- [Tower types and composition](Tower-Types-and-Composition) - how tower classes are organized
- [Turrets and projectiles](Turrets-and-Projectiles) - visual motion vs gameplay motion
- [Testing tools](Testing-Tools) - saved setups as plain data
