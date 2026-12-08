# Exporting to Android

Exporting is how a Godot project becomes an app file a phone can install. This page covers what an export actually produces, and the pieces that have to be in place first.

## What it is

Android apps ship as **APK** files, aka Android Package files. An APK is basically a zip containing the app's code, assets and a manifest that tells Android the app's name, icon, orientation and permissions. Think of it as the Android version of a runnable fat JAR.

Godot doesn't compile a whole Android app from scratch. Instead, it takes a prebuilt Android app shell, aka an **export template**, and packs the game's scenes, scripts and assets into it.

An export needs four things to work:

- **Export templates** that exactly match the Godot version (4.7.2 here).
- **An export preset** - the saved settings for one platform, stored in `export_presets.cfg`.
- **The Android SDK and a JDK**, so Godot can sign the APK. See [App signing and keystores](App-Signing-and-Keystores).
- **A project icon.** Strictly speaking, Godot falls back to its default icon if there isn't one, but it logs an error, and this project's test wrapper treats any error as a failure.

## How this project uses it

The export preset builds a debug APK for 64-bit ARM phones, which covers basically every modern Android phone:

```ini
gradle_build/use_gradle_build=false              # use the prebuilt template
architectures/arm64-v8a=true                     # modern phones only
package/unique_name="com.mikeciav.towerdefensepoc"
package/name="Tower Defense POC"                 # name under the app icon
screen/immersive_mode=true                       # hide the status/nav bars
```

([export_presets.cfg, lines 16-24](https://github.com/mikeciav/tower-defense-poc/blob/9d32c9cfb0a33d4b8bab16559f3fc622eb8f2fbc/export_presets.cfg#L16-L24))

`make android` runs the export from the command line, then installs the result. See [Deploying with adb](Deploying-with-adb) for the install part:

```make
GODOT_TIMEOUT=300 tools/godot-headless.sh --export-debug "Android" $(APK)
```

([Makefile, line 27](https://github.com/mikeciav/tower-defense-poc/blob/9d32c9cfb0a33d4b8bab16559f3fc622eb8f2fbc/Makefile#L27))

The test files, tools and docs are left out of the APK with `exclude_filter`, since the phone never needs them.

## Gotchas

- **A missing icon fails this project's export.** Godot itself only logs `ERROR: No project icon specified` and carries on with its default icon, but the test wrapper fails on any `ERROR:` line. A placeholder `icon.svg` fixes it, and gives the app a recognizable icon too.
- **Templates must match exactly.** Templates for 4.7.1 won't work with a 4.7.2 editor. After upgrading Godot, don't forget to download new templates.
- **"Gradle build" is a different mode.** Turning on `use_gradle_build` compiles the Android app from source, which is needed later for plugins like ads or in-app purchases. It brings in Gradle and has stricter JDK requirements, so it's off until something needs it.
- **Unique name is forever.** `package/unique_name` is the app's identity on Android and on the Play Store. Changing it later makes Android treat it as a completely different app.

## Related

- [App signing and keystores](App-Signing-and-Keystores) - the signing step inside every export
- [Deploying with adb](Deploying-with-adb) - getting the APK onto the phone
- [Renderers](Renderers) - the texture setting Android export requires
- [Godot docs: Exporting for Android](https://docs.godotengine.org/en/stable/tutorials/export/exporting_for_android.html)
