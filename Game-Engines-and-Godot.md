# Game engines and Godot

This page covers what a game engine actually does for you, and why this project uses Godot. It's the starting point for everything else in this wiki.

## What it is

A game engine is basically a framework for games, the same way Spring or Dropwizard is a framework for services. It owns the main loop of the program and calls into your code at the right moments, so you never write `while (true) { ... }` yourself.

The engine takes care of four big jobs:

- **The game loop.** Many times per second, the engine reads input, updates every object in the game, and draws a new frame. Your code hooks into each of those steps.
- **Rendering.** Drawing sprites, text and shapes on screen, on whatever graphics hardware the device has.
- **Input.** Turning mouse clicks, keys and finger touches into events your code can react to.
- **Platforms.** Packaging the same game for desktop, Android, iOS and the web.

Godot is a free, open-source engine that's especially strong at 2D games. It comes with a visual editor for building screens and levels, plus its own scripting language, GDScript. Other popular engines include Unity (C#) and Unreal (C++), which are heavier and lean more toward 3D.

## How this project uses it

This project uses **Godot 4.7** with **GDScript**. Godot was picked over building on Kotlin Multiplatform because a tower defense game needs exactly the things an engine gives you for free - a game loop, sprites, pathfinding and touch input on a map. A general app framework would mean building all of that by hand.

The engine version is recorded in the project file. See [Godot projects](Godot-Projects) for more info:

```ini
config/features=PackedStringArray("4.7", "GL Compatibility")  # engine version + renderer
```

([project.godot, line 7](https://github.com/mikeciav/tower-defense-poc/blob/9d32c9cfb0a33d4b8bab16559f3fc622eb8f2fbc/project.godot#L7))

## Gotchas

- **The engine calls you, not the other way around.** Coming from backend code, it's tempting to look for a `main` method. There isn't one. Instead, you write callback functions like `_ready()` or `_unhandled_input()` and the engine calls them at the right time. See [GDScript basics](GDScript-Basics) for more info.

## Related

- [Godot projects](Godot-Projects) - what's inside a Godot project folder
- [Scenes and nodes](Scenes-and-Nodes) - the building blocks of every Godot game
- [Frame time and fixed steps](Frame-Time-and-Fixed-Steps) - a closer look at the game loop
- [Renderers](Renderers) - how Godot draws frames, and which renderer this project uses
- [Godot docs: Introduction](https://docs.godotengine.org/en/stable/about/introduction.html)
