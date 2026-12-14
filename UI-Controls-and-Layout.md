# UI controls and layout

Menus, labels, buttons and HUDs in Godot are built from `Control` nodes. This page covers how they're positioned on screen, and the one setting that quietly decides which of them gets your taps.

## What it is

`Control` is the base node type for anything UI. Labels, buttons and containers all extend it. Three ideas cover most of what you need:

- **Anchors** pin a control's edges to a fraction of its parent - 0 is the left/top edge and 1 is the right/bottom edge. Anchoring all four edges to 0 and 1 makes a control fill its parent, so it stretches with the screen. This is similar to constraints in a mobile layout, or `width: 100%` in CSS.
- **Containers** arrange their children for you. A `VBoxContainer` stacks children vertically, an `HBoxContainer` lines them up horizontally, and so on - like a flexbox.
- **`mouse_filter`** decides what a control does with mouse and touch events that land on it: **Stop** (handle it and don't let anything else see it), **Pass** (handle it, and if this control doesn't accept it, let it bubble up to the parent), or **Ignore** (act like it isn't there).

## How this project uses it

The game screen is a stack of three rows inside a margin. Containers do all of the positioning:

```text
Margins (MarginContainer)        # keeps everything away from the screen edges
└── Layout (VBoxContainer)       # stacks the three rows
    ├── Hud (HBoxContainer)      # wave, lives and coins, side by side
    ├── BoardArea (CenterContainer)   # takes all the leftover height
    │   └── BoardView
    └── StartArea (CenterContainer)   # fixed height, even when the button is hidden
        └── StartButton
```

([scenes/game_screen.tscn](https://github.com/mikeciav/tower-defense-poc/blob/6cc6cc53506797b6fafcb6ffba346274acabf571/scenes/game_screen.tscn#L17-L45))

The tower menu is different. It's anchored to fill the whole screen and drawn on top of everything, but only its small panel is visible. With the default `mouse_filter` of **Stop**, it catches every tap that misses the panel, and closes itself:

```gdscript
func _gui_input(event: InputEvent) -> void:
	var click := event as InputEventMouseButton
	if click and not click.pressed and click.button_index == MOUSE_BUTTON_LEFT:
		close()
```

([scripts/tower_menu.gd, lines 33-38](https://github.com/mikeciav/tower-defense-poc/blob/6cc6cc53506797b6fafcb6ffba346274acabf571/scripts/tower_menu.gd#L33-L38))

That's why tapping outside the menu never builds a tower or starts a wave by accident. The panel itself is placed by code, above the tapped tile or below it, and kept on screen with `clampf` ([scripts/tower_menu.gd, lines 46-55](https://github.com/mikeciav/tower-defense-poc/blob/6cc6cc53506797b6fafcb6ffba346274acabf571/scripts/tower_menu.gd#L46-L55)).

## Gotchas

- **An invisible control can swallow taps.** Important note: each node type has its own default `mouse_filter`. A plain `Control` defaults to **Stop**, a container like `VBoxContainer` defaults to **Pass**, and a `Label` defaults to **Ignore**. If something can't be tapped, look for a `Control` on top of it. Calling `hide()` solves it, since hidden controls don't get any events.
- **Hiding a control in a container moves the others.** The start button disappears during a wave, and without `StartArea` holding its space, the board would jump down each time.
- **Phones have holes in the screen.** The camera cutout can cover part of the UI. On a phone, the game asks for the safe area and adds that much margin. It adds the same amount at both ends, since turning the phone upside down moves the cutout to the other end ([scripts/game_screen.gd, lines 32-38](https://github.com/mikeciav/tower-defense-poc/blob/6cc6cc53506797b6fafcb6ffba346274acabf571/scripts/game_screen.gd#L32-L38)).

## Related

- [Scenes and nodes](Scenes-and-Nodes) - where these controls live
- [Signals](Signals) - reacting to a button press
- [Input events and touch](Input-Events-and-Touch) - why `mouse_filter` affects input
- [Resolution, stretch and orientation](Resolution-Stretch-and-Orientation) - how the screen these anchors fill gets sized
- [Godot docs: Size and anchors](https://docs.godotengine.org/en/stable/tutorials/ui/size_and_anchors.html)
