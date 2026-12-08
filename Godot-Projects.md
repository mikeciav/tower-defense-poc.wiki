# Godot projects

A Godot project is just a folder with a `project.godot` file at its root. This page walks through what lives in that folder and which files belong in git.

## What it is

The `project.godot` file is the project's settings file - think of it as the `pom.xml` and `application.yml` rolled into one. It holds the game's name, which scene to start on, screen settings, renderer choice and so on. You can edit it in the editor (**Project → Project Settings**) or as plain text.

Inside Godot, files are referenced with `res://` paths, aka resource paths. `res://` always means "the project's root folder", so `res://scenes/main.tscn` works the same on a laptop or a phone.

A Godot project folder has four kinds of files worth knowing:

- **`project.godot`** - the settings file described above.
- **Scenes and scripts** (`.tscn`, `.gd`) - the actual game. See [Scenes and nodes](Scenes-and-Nodes) and [GDScript basics](GDScript-Basics).
- **Sidecar files** (`.uid`, `.import`) - small files Godot generates next to scripts and assets. They give each file a stable ID and remember how an asset was imported. These go in git.
- **The `.godot/` folder** - a cache of imported assets and editor state. It's rebuilt automatically, so it stays out of git.

## How this project uses it

The project file sets the game's name, starting scene and icon:

```ini
config/name="Tower Defense POC"
run/main_scene="res://scenes/main.tscn"   # the scene the game opens on
config/features=PackedStringArray("4.7", "GL Compatibility")
config/icon="res://icon.svg"              # the app icon; exports log an error without one
```

([project.godot, lines 5-8](https://github.com/mikeciav/tower-defense-poc/blob/9d32c9cfb0a33d4b8bab16559f3fc622eb8f2fbc/project.godot#L5-L8))

The rest of the file covers screen settings ([Resolution, stretch and orientation](Resolution-Stretch-and-Orientation)), input ([Input events and touch](Input-Events-and-Touch)) and rendering ([Renderers](Renderers)).

## Gotchas

- **Set an icon before exporting.** Without `config/icon`, the Android export logs an error and falls back to Godot's default icon. This project treats that error as a failure, so a placeholder `icon.svg` was added. See [Exporting to Android](Exporting-to-Android) for more info.
- **Godot rewrites `project.godot` when you save settings in the editor.** That's expected. Commit the change like any other.
- **Don't forget to commit the `.uid` files.** If they go missing, Godot regenerates them with new IDs and links between files can break.

## Related

- [Game engines and Godot](Game-Engines-and-Godot) - the big picture
- [Scenes and nodes](Scenes-and-Nodes) - what `run/main_scene` points at
- [Resolution, stretch and orientation](Resolution-Stretch-and-Orientation) - the `[display]` settings
- [Godot docs: Project settings](https://docs.godotengine.org/en/stable/classes/class_projectsettings.html)
