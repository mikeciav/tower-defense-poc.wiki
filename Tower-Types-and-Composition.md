# Tower types and composition

The game is getting several kinds of towers. This page covers how each tower type is organized in the code: a class per tower, with a separate, shareable piece for how it attacks.

## What it is

There are two common ways to make objects that share some behavior:

- **Inheritance** - classes form a family tree. A `CannonTower` *is a* `Tower`, and gets everything `Tower` has.
- **Composition** - an object *has a* part that does a job. A `CannonTower` *has a* `SplashAttack`, and asks it to attack.

Composition is basically the strategy pattern from Java: the attack is a swappable object behind a common set of functions. Two towers that attack the same way share one attack class instead of copying code, and an attack can be tested on its own.

This project uses both ideas in a deliberate order: one class per tower type, each *composed* with an attack object, and no shared base class for towers yet. The plan is to look at what's still duplicated once all five towers exist, then decide how to clean it up.

## How this project uses it

Every tower type has two halves. The numbers live in the config:

```gdscript
var tower_types: Dictionary[String, TowerType] = {
	"basic": TowerType.new("Tower", 1.5, [   # menu name, range in tiles
		TowerLevel.new(10, 10, 1.0),         # cost, damage, seconds between attacks
```

([scripts/rules/game_config.gd, lines 39-45](https://github.com/mikeciav/tower-defense-poc/blob/73c51f5fd65237109da410ef23eebe46430c92b3/scripts/rules/game_config.gd#L39-L45))

The behavior lives in a class. Here's the whole basic tower. Note how little it does itself - it hands every step to its attack:

```gdscript
var type := "basic"
var tile: Vector2i
var level: int = 1
var spent: int
var attack := SingleTargetAttack.new()   # composition: the tower has an attack

func update(game: Game) -> void:
	attack.update(self, game)
```

([scripts/rules/towers/basic_tower.gd](https://github.com/mikeciav/tower-defense-poc/blob/73c51f5fd65237109da410ef23eebe46430c92b3/scripts/rules/towers/basic_tower.gd#L1-L24))

The attack does the actual work: wait out the cooldown, pick the creep closest to the exit, and hit it ([scripts/rules/attacks/single_target_attack.gd](https://github.com/mikeciav/tower-defense-poc/blob/73c51f5fd65237109da410ef23eebe46430c92b3/scripts/rules/attacks/single_target_attack.gd#L1-L23)).

`game.gd` doesn't know which kinds of towers exist. It just tells each one "it's your turn":

```gdscript
func _fire_towers() -> void:
	for tower in towers:
		tower.update(self)
```

([scripts/rules/game.gd, lines 199-201](https://github.com/mikeciav/tower-defense-poc/blob/73c51f5fd65237109da410ef23eebe46430c92b3/scripts/rules/game.gd#L199-L201))

Adding a tower type takes four changes:

1. Its numbers in `GameConfig.tower_types`.
2. Its class in `Game.tower_classes` ([scripts/rules/game.gd, lines 28-30](https://github.com/mikeciav/tower-defense-poc/blob/73c51f5fd65237109da410ef23eebe46430c92b3/scripts/rules/game.gd#L28-L30)).
3. A picture and an attack effect in `BoardView` ([scripts/board_view.gd, lines 11-18](https://github.com/mikeciav/tower-defense-poc/blob/73c51f5fd65237109da410ef23eebe46430c92b3/scripts/board_view.gd#L11-L18)).
4. Its attack class, if no existing one fits.

Tests check that every configured type has a class, a picture and an effect, so forgetting one fails `make check` instead of crashing the game.

## Gotchas

- **Without a base class, there's no type for "a tower".** GDScript can check types, but only if there's a type to name. With five unrelated tower classes, the code has to use untyped variables (`var tower = ...`) and trust that every tower has the same members, aka duck typing. That works, but mistakes show up when the game runs instead of when the script loads. This is one of the duplication costs to weigh in the clean-up.
- **A constant can't list classes that refer back to it.** A `const` map of tower classes inside `Game` failed, because `BasicTower` refers to `Game`. The map is a normal variable instead, which also lets a test add a made-up tower type to a single game.
- **Every tower needs its own attack object.** `var attack := SingleTargetAttack.new()` runs once per tower, so each one keeps its own cooldown. Sharing one attack object between towers would make them all fire on one shared timer. A test checks that two towers never share one.
- **Refactors should change nothing you can see.** This change was meant to be invisible, yet the build button briefly lost its picture. The final review caught it by comparing against the old version: it played 20 random games on both versions and checked they matched shot for shot.

## Related

- [Separating rules from visuals](Separating-Rules-from-Visuals) - where the tower classes live
- [Upgrading and selling towers](Upgrading-and-Selling-Towers) - the level numbers each tower type has
- [GDScript basics](GDScript-Basics) - classes, `extends` and typed variables
- [Tower attacks](Tower-Attacks) - what each attack class actually does
- [Aura towers](Aura-Towers) - a tower class with no attack
