# Scenes and nodes

Everything you see in a Godot game is built out of nodes, and nodes are grouped into scenes. Once this clicks, the rest of Godot makes a lot more sense.

## What it is

A **node** is a single building block with one job: a `Label` shows text, a `Sprite2D` draws an image, a `Timer` counts down. Nodes are arranged in a tree, with each node having one parent and any number of children - very similar to a DOM tree, or to an object graph where each object owns its children.

A **scene** is a saved tree of nodes, stored in a `.tscn` file. A scene is basically a reusable prefab: build it once, then drop copies of it anywhere. Creating a copy is called **instantiating** it, the same word as creating an object from a class.

The running game has one big tree, aka the **scene tree**. When the game starts, Godot loads the main scene and adds it to that tree. Anything visible in the tree gets drawn, and any node that asks for updates gets them every frame.

## How this project uses it

The game has three scenes: `main.tscn`, `home_screen.tscn` and `game_screen.tscn`. The main scene is tiny. It holds a copy of the home screen and adds a game screen while you're playing:

```text
Main (Control)               # runs scripts/main.gd
├── HomeScreen               # a copy of home_screen.tscn, always here but sometimes hidden
└── GameScreen               # a copy of game_screen.tscn, only during a game
    ├── Margins              # labels, board and start button
    └── TowerMenu            # drawn last, so it sits on top
```

Here's the whole life of a game screen, from `scripts/main.gd`:

```gdscript
game_screen = GAME_SCREEN.instantiate()   # make a copy of the scene
add_child(game_screen)                    # put it in the tree, so it shows up
game_screen.setup(Game.new(config))

game_screen.queue_free()                  # later: remove it once this frame is done
```

([scripts/main.gd, lines 27-39](https://github.com/mikeciav/tower-defense-poc/blob/6cc6cc53506797b6fafcb6ffba346274acabf571/scripts/main.gd#L27-L39))

Every game gets a brand new screen, so nothing can carry over from the last one.

One important callout is that the towers and creeps are *not* scenes here. They're plain objects, and one node, `BoardView`, draws them all. That keeps the rules out of the scene tree. See [Separating rules from visuals](Separating-Rules-from-Visuals) for more info.

## Gotchas

- **Node paths are tied to node names.** A path like `$Margins/Layout/Hud/WaveLabel` breaks as soon as someone moves or renames a node along the way. This project marks important nodes as **unique names** instead, so `%WaveLabel` finds the label wherever it sits in its scene.
- **Use `queue_free()`, not `free()`.** The game ends in the middle of the game screen's own code. Deleting the screen on the spot would pull the rug out from under it, so `queue_free()` waits until the end of the frame.
- **`.tscn` files are plain text,** so they diff and merge nicely in git. They're usually edited in the editor, but small hand edits are fine.

## Related

- [Game engines and Godot](Game-Engines-and-Godot) - why the engine owns the tree
- [Godot projects](Godot-Projects) - where `.tscn` files and `res://` paths fit in
- [GDScript basics](GDScript-Basics) - attaching behavior to nodes
- [UI controls and layout](UI-Controls-and-Layout) - the kinds of nodes these screens are made of
- [Separating rules from visuals](Separating-Rules-from-Visuals) - what stays out of the scene tree
- [Headless testing](Headless-Testing) - loading a scene inside a test
- [Godot docs: Nodes and scenes](https://docs.godotengine.org/en/stable/getting_started/step_by_step/nodes_and_scenes.html)
