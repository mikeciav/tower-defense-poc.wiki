# Signals

Signals are how one part of the game tells the rest that something happened. This game uses them everywhere, from button taps to "a tower just fired".

## What it is

Signals, aka events, are Godot's built-in version of the observer pattern. An object declares a signal and **emits** it when something happens. Anything that cares **connects** a function to that signal, and Godot calls the function each time. If you've used event listeners in a backend framework, this will feel familiar.

Working with a signal takes three steps:

- **Declare it** - `signal finished(won: bool)`. A signal can carry values, just like function arguments.
- **Connect to it** - `game.finished.connect(some_function)`. Any number of functions can connect to the same signal.
- **Emit it** - `finished.emit(true)`. Every connected function runs right away, before the next line.

But why not just call the function directly? Because then the sender has to know who is listening. With a signal, the sender announces what happened and doesn't care who hears it, or if anybody does.

## How this project uses it

The class that runs the rules, `Game`, declares three signals:

```gdscript
signal changed  # coins, lives, wave, phase or towers changed
signal finished(won: bool)
signal tower_fired(from: Vector2, to: Vector2)  # in tile units
```

([scripts/rules/game.gd, lines 6-8](https://github.com/mikeciav/tower-defense-poc/blob/6cc6cc53506797b6fafcb6ffba346274acabf571/scripts/rules/game.gd#L6-L8))

The game screen connects to them once, when a game starts:

```gdscript
game.changed.connect(_refresh)                  # update the labels
game.finished.connect(finished.emit)            # pass it up to main.gd
%TowerMenu.tower_chosen.connect(game.build_tower)
%StartButton.pressed.connect(game.start_wave)   # buttons have built-in signals
```

([scripts/game_screen.gd, lines 15-25](https://github.com/mikeciav/tower-defense-poc/blob/6cc6cc53506797b6fafcb6ffba346274acabf571/scripts/game_screen.gd#L15-L25))

Note that signals flow in one direction here. The screen calls functions on `Game`, and `Game` only ever answers with signals, so the rules never need to know that a screen exists. See [Separating rules from visuals](Separating-Rules-from-Visuals) for more info.

## Gotchas

- **Connect once.** Connecting the same function to the same signal twice is an error. Connecting during setup, as above, avoids it.
- **Listeners run in the middle of the sender's code.** `emit()` doesn't return until every connected function is done. Please don't emit until the object is in a sensible state, since a listener might read from it immediately. That's why `_end_game()` sets the phase first and emits afterwards ([scripts/rules/game.gd, lines 148-151](https://github.com/mikeciav/tower-defense-poc/blob/6cc6cc53506797b6fafcb6ffba346274acabf571/scripts/rules/game.gd#L148-L151)).

## Related

- [GDScript basics](GDScript-Basics) - the syntax used here
- [UI controls and layout](UI-Controls-and-Layout) - buttons and their `pressed` signal
- [Separating rules from visuals](Separating-Rules-from-Visuals) - the main reason this game leans on signals
- [Upgrading and selling towers](Upgrading-and-Selling-Towers) - one menu, three signals
- [Godot docs: Using signals](https://docs.godotengine.org/en/stable/getting_started/step_by_step/signals.html)
