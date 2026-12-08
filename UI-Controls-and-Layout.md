# UI controls and layout

Menus, labels, buttons and HUDs in Godot are built from `Control` nodes. This page covers how they're positioned on screen, and the one setting that quietly decides whether they swallow your taps.

## What it is

`Control` is the base node type for anything UI. Labels, buttons and containers all extend it. Three ideas cover most of what you need:

- **Anchors** pin a control's edges to a fraction of its parent - 0 is the left/top edge and 1 is the right/bottom edge. Anchoring all four edges to 0 and 1 makes a control fill its parent, so it stretches with the screen. This is similar to constraints in a mobile layout, or `width: 100%` in CSS.
- **Containers** arrange their children for you. A `VBoxContainer` stacks children vertically, an `HBoxContainer` lines them up horizontally, and so on - like a flexbox.
- **`mouse_filter`** decides what a control does with mouse and touch events that land on it: **Stop** (handle it and don't let anything else see it), **Pass** (handle it, and if this control doesn't accept it, let it bubble up to the parent), or **Ignore** (act like it isn't there).

## How this project uses it

The root `Main` node and the `VBox` container are anchored to fill the whole screen, and the container centers its labels:

```ini
[node name="VBox" type="VBoxContainer" parent="."]
anchor_right = 1.0     # right edge pinned to parent's right edge
anchor_bottom = 1.0    # bottom edge pinned to parent's bottom edge
mouse_filter = 2       # 2 = Ignore
alignment = 1          # 1 = center the children
```

([scenes/main.tscn, lines 15-23](https://github.com/mikeciav/tower-defense-poc/blob/9d32c9cfb0a33d4b8bab16559f3fc622eb8f2fbc/scenes/main.tscn#L15-L23))

Every control in the scene - `Main`, `VBox`, `Title` and `TapCount` - is set to `mouse_filter = 2` (Ignore). The test checks this for each of them:

```gdscript
for node in [main, main.get_node("VBox"), title, counter]:
	_expect((node as Control).mouse_filter == Control.MOUSE_FILTER_IGNORE,
		"%s must ignore mouse so taps reach _unhandled_input" % node.name)
```

([tests/test_main.gd, lines 36-38](https://github.com/mikeciav/tower-defense-poc/blob/9d32c9cfb0a33d4b8bab16559f3fc622eb8f2fbc/tests/test_main.gd#L36-L38))

## Gotchas

- **The default `mouse_filter` can swallow taps.** Important note: each node type has its own default. A plain `Control` defaults to **Stop**, a container like `VBoxContainer` defaults to **Pass**, and a `Label` defaults to **Ignore**. In this scene, the culprit is the root `Main` node: it's a full-screen `Control`, so it would eat every click and touch before `_unhandled_input` ever saw them, and the tap counter would never count. Every control is set to **Ignore** anyway, so the behavior doesn't depend on remembering each default. See [Input events and touch](Input-Events-and-Touch) for the full path an event takes.
- **Use Stop on purpose later.** Once the game has real buttons, those buttons *should* stop the event - otherwise tapping "Build tower" would also count as tapping the map underneath it.

## Related

- [Scenes and nodes](Scenes-and-Nodes) - where these controls live
- [Input events and touch](Input-Events-and-Touch) - why `mouse_filter` affects input
- [Resolution, stretch and orientation](Resolution-Stretch-and-Orientation) - how the screen these anchors fill gets sized
- [Godot docs: Size and anchors](https://docs.godotengine.org/en/stable/tutorials/ui/size_and_anchors.html)
