# Testing tools

Three tools make it quicker to try towers out: test mode, saved setups and fast forward. This page covers how each one works without changing the real game.

## What it is

Testing a game by playing it from the start every time is slow. By the time you reach wave 12 to check how a tower handles armored creeps, you've spent ten minutes on waves you didn't care about. Each of these tools skips a different part of that:

- **Test mode** skips earning money: a game starts with 10,000 coins.
- **Saved setups** skip the early waves: a game starts at a known wave, with towers already built.
- **Fast forward** skips waiting: waves play out 2, 3 or 4 times faster.

The important rule for all three is that they must never change the real game. A testing tool that quietly changes the balance would make every test lie.

## How this project uses it

**Test mode** changes one game's coins, never the settings everyone uses:

```gdscript
var game := Game.new(config)
if not setup.is_empty():
	game.apply_setup(setup)
elif home.test_mode():     # only this game's coins change, never the settings
	game.coins = TEST_MODE_COINS
```

([scripts/main.gd, lines 33-37](https://github.com/mikeciav/tower-defense-poc/blob/fc8d6c65fc1e84e1991e19730d4edd7856e22939/scripts/main.gd#L33-L37))

**Saved setups** live in `scripts/rules/setups.gd` as plain data: a wave, lives, coins and a list of towers. The first one was copied from a screenshot of a real game that reliably got to wave 4 ([scripts/rules/setups.gd](https://github.com/mikeciav/tower-defense-poc/blob/fc8d6c65fc1e84e1991e19730d4edd7856e22939/scripts/rules/setups.gd)). Loading a setup builds each tower as if it was bought, so selling one later refunds the normal amount ([scripts/rules/game.gd, lines 125-136](https://github.com/mikeciav/tower-defense-poc/blob/fc8d6c65fc1e84e1991e19730d4edd7856e22939/scripts/rules/game.gd#L125-L136)).

**Fast forward** multiplies the frame time before handing it to the rules:

```gdscript
game.advance(minf(delta, MAX_FRAME_SECONDS) * speed)   # cap first, then speed up
```

([scripts/game_screen.gd, lines 40-42](https://github.com/mikeciav/tower-defense-poc/blob/fc8d6c65fc1e84e1991e19730d4edd7856e22939/scripts/game_screen.gd#L40-L42))

## Gotchas

- **Fast forward can't change the outcome.** The rules run in fixed steps of 1/60 of a second, so 4x just runs four times as many steps per frame. Every bomb, slow and laser hit happens on the same step it would at 1x. See [Frame time and fixed steps](Frame-Time-and-Fixed-Steps) for more info.
- **Cap first, then multiply.** Multiplying first would let one slow frame at 4x jump the wave a whole second ahead. Capping the frame at a quarter second and *then* speeding it up keeps the jump small.
- **Test mode doesn't touch the settings.** It would be easy to raise `starting_coins` in the shared config, but then the next normal game would start rich too. A test checks that the real settings are untouched.
- **A screenshot can't show everything.** The wave-4 setup was read from a screenshot, which shows towers and levels but not targeting modes, so they were assumed to be the default. Saving setups from inside the game would capture everything.

## Related

- [Frame time and fixed steps](Frame-Time-and-Fixed-Steps) - why fast forward is safe
- [Separating rules from visuals](Separating-Rules-from-Visuals) - setups are plain data in the rules
- [Headless testing](Headless-Testing) - the automated tests, for comparison
