# Deploying with adb

Once there's an APK, it has to get onto the phone. This page covers `adb`, the tool that installs and launches the game over USB, and a trap that can install the app into a Work profile on phones that have one.

## What it is

`adb`, aka Android Debug Bridge, is a command-line tool from the Android SDK that talks to a phone over USB (or over Wi-Fi, using **Wireless debugging** on Android 11 and newer). It's basically `ssh` for an Android phone: it can install apps, start them, read their logs, and run commands on the device.

The phone has to agree to this first. Turning on **USB debugging** (in Developer options) lets a computer use `adb`, but only after you tap **Allow** on the phone for that specific computer. Until then, `adb devices` lists the phone as `unauthorized`.

One important callout is that **an Android phone can have more than one user**. A phone with a Work profile is really two users: the personal profile (user 0) and the Work profile (often user 10). Each has its own set of installed apps.

## How this project uses it

`make android` installs and launches the game for user 0, the personal profile, every time:

```make
ANDROID_USER ?= 0
...
$(ADB) install --user $(ANDROID_USER) -r $(APK)    # -r = replace an existing install
$(ADB) shell am start --user $(ANDROID_USER) -n \
	"$$($(ADB) shell cmd package resolve-activity --brief --user $(ANDROID_USER) $(PACKAGE) | tail -1)"
```

([Makefile, lines 21-30](https://github.com/mikeciav/tower-defense-poc/blob/9d32c9cfb0a33d4b8bab16559f3fc622eb8f2fbc/Makefile#L21-L30))

The last command asks Android for the app's launch screen (`resolve-activity`), then starts it with `am start` - the same thing as tapping the app icon.

Godot's one-click deploy button in the editor uses `adb` too. The setup script makes it target user 0 as well:

```bash
set_key "export/android/force_system_user" "true"   # one-click deploy: user 0 only
```

([tools/setup-godot-android.sh, lines 34-36](https://github.com/mikeciav/tower-defense-poc/blob/9d32c9cfb0a33d4b8bab16559f3fc622eb8f2fbc/tools/setup-godot-android.sh#L34-L36))

To confirm where the app is installed, run the following for each user:

```bash
adb shell pm list users                                              # lists user IDs
adb shell pm list packages --user 0 com.mikeciav.towerdefensepoc     # personal profile
adb shell pm list packages --user 10 com.mikeciav.towerdefensepoc    # Work profile
```

## Gotchas

- **Plain `adb install` installs for every user.** Important note: without `--user`, the app also lands in any Work profile on the phone. Always pass `--user`, for installs and launches alike.
- **One-click deploy has the same problem** unless `force_system_user` is on. Run `tools/setup-godot-android.sh` before using the editor's deploy button.
- **Uninstalling without `--user` removes it everywhere.** `adb uninstall <package>` removes the app from all users, which is handy for a clean slate, but be sure that's what you want.
- **Lock things down when you're done.** While USB debugging is on and a computer is authorized, anything on that computer can use `adb` against the phone. Turn off **USB debugging** in Developer options when you're not developing. To make every computer ask for permission again, use Developer options → **Revoke USB debugging authorizations**.

## Related

- [Exporting to Android](Exporting-to-Android) - building the APK that gets installed
- [App signing and keystores](App-Signing-and-Keystores) - why Android accepts the APK
- [Android docs: Android Debug Bridge](https://developer.android.com/tools/adb)
