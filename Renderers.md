# Renderers

A renderer is the part of Godot that turns the scene into pixels on screen. Godot ships with three, and the choice affects which phones can run the game.

## What it is

Godot 4 has three renderers:

- **Forward+** - the most advanced. Runs on modern graphics APIs (Vulkan, Direct3D 12 or Metal), aimed at desktop 3D games with lots of lights and effects.
- **Mobile** - uses the same modern APIs, tuned for phones, but still focused on 3D features.
- **Compatibility** - built on OpenGL (OpenGL ES 3 on phones, OpenGL 3.3 on desktop, WebGL 2 on the web), aka the older, widely supported graphics APIs. It has fewer fancy 3D features, but runs on almost any device and starts up quickly.

For a 2D game, the fancy 3D features of the other two go unused, so Compatibility gives up nothing that matters here.

## How this project uses it

The project uses Compatibility on both desktop and mobile:

```ini
renderer/rendering_method="gl_compatibility"          # desktop
renderer/rendering_method.mobile="gl_compatibility"   # phones
textures/vram_compression/import_etc2_astc=true       # texture format phones need
```

([project.godot, lines 24-26](https://github.com/mikeciav/tower-defense-poc/blob/9d32c9cfb0a33d4b8bab16559f3fc622eb8f2fbc/project.godot#L24-L26))

Compatibility is Godot's recommended renderer for 2D mobile games, since it supports the most devices, including older and cheaper phones.

## Gotchas

- **Android export needs ETC2/ASTC textures.** Note that `import_etc2_astc=true` is what lets textures be compressed in a format phones understand. Without it, the Android export refuses to run.
- **Set the mobile override too.** `rendering_method.mobile` is a separate setting. Changing only `rendering_method` leaves phones on the Mobile renderer.

## Related

- [Game engines and Godot](Game-Engines-and-Godot) - rendering as one of the engine's jobs
- [Resolution, stretch and orientation](Resolution-Stretch-and-Orientation) - the other screen settings
- [Exporting to Android](Exporting-to-Android) - where the texture setting matters
- [Godot docs: Renderers](https://docs.godotengine.org/en/stable/tutorials/rendering/renderers.html)
