# Scenes and nodes

Everything in a Godot game is built out of nodes, and nodes are grouped into scenes. Once this clicks, the rest of Godot makes a lot more sense.

## What it is

A **node** is a single building block with one job: a `Label` shows text, a `Sprite2D` draws an image, a `Timer` counts down. Nodes are arranged in a tree, with each node having one parent and any number of children - very similar to a DOM tree, or to an object graph where each object owns its children.

A **scene** is a saved tree of nodes, stored in a `.tscn` file. A scene is basically a reusable prefab: build it once, then drop copies of it anywhere. In a tower defense game, one tower would be a scene, an enemy would be a scene, and a whole level would be a scene that contains towers and enemies.

The running game has one big tree, aka the **scene tree**. When the game starts, Godot loads the main scene and adds it to that tree. Anything in the tree gets updated and drawn every frame.

## How this project uses it

The game currently has one scene, `scenes/main.tscn`. It's a tree of four nodes:

```text
Main (Control)          # root node, runs scripts/main.gd
└── VBox (VBoxContainer) # stacks its children vertically
    ├── Title (Label)    # "Tower Defense POC"
    └── TapCount (Label) # "Taps: 0"
```

Here's how the root node and the title look inside the `.tscn` file:

```ini
[node name="Main" type="Control"]
script = ExtResource("1_main")   # attaches scripts/main.gd to this node

[node name="Title" type="Label" parent="VBox"]   # parent = where it sits in the tree
text = "Tower Defense POC"
```

([scenes/main.tscn, lines 5-37](https://github.com/mikeciav/tower-defense-poc/blob/9d32c9cfb0a33d4b8bab16559f3fc622eb8f2fbc/scenes/main.tscn#L5-L37))

A script is attached to a node to give it behavior. `scripts/main.gd` is attached to `Main`, and it finds the counter label by its path in the tree, `$VBox/TapCount`. See [GDScript basics](GDScript-Basics) for more info.

## Gotchas

- **Node paths are tied to node names.** `$VBox/TapCount` breaks if someone renames `VBox` in the editor. Keep node names meaningful and stable.
- **`.tscn` files are plain text,** so they diff and merge nicely in git. They're usually edited in the editor, but small hand edits are fine.

## Related

- [Game engines and Godot](Game-Engines-and-Godot) - why the engine owns the tree
- [Godot projects](Godot-Projects) - where `.tscn` files and `res://` paths fit in
- [GDScript basics](GDScript-Basics) - attaching behavior to nodes
- [UI controls and layout](UI-Controls-and-Layout) - the `Control`, `VBoxContainer` and `Label` nodes used here
- [Headless testing](Headless-Testing) - loading a scene inside a test
- [Godot docs: Nodes and scenes](https://docs.godotengine.org/en/stable/getting_started/step_by_step/nodes_and_scenes.html)
