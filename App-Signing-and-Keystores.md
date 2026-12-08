# App signing and keystores

Android refuses to install an app that isn't signed. This page covers what signing proves, where the keys live, and the difference between the debug key used now and the release key needed later.

## What it is

Signing an APK attaches a cryptographic signature made with a private key. Android uses it to answer one question: is this update from the same developer as the app already installed? If the signatures don't match, Android won't install the update over the old version. It's the same idea as signing a JAR, or as a TLS certificate proving a server's identity.

Keys are stored in a **keystore**, aka a password-protected file of keys and certificates. Java's `keytool` creates and inspects them.

There are two kinds of key to know about:

- **Debug key** - a throwaway key every Android developer has at `~/.android/debug.keystore`, with the well-known password `android`. Fine for installing on your own phone, never for publishing.
- **Release key** - a private key you create once and guard carefully. Every Play Store update has to be signed with the same release key.

## How this project uses it

The setup script points Godot at the debug keystore:

```bash
set_key "export/android/debug_keystore" "\"$KEYSTORE\""             # ~/.android/debug.keystore
set_key "export/android/debug_keystore_user" "\"androiddebugkey\""  # the key's alias
set_key "export/android/debug_keystore_pass" "\"android\""          # well-known debug password
```

([tools/setup-godot-android.sh, lines 31-33](https://github.com/mikeciav/tower-defense-poc/blob/9d32c9cfb0a33d4b8bab16559f3fc622eb8f2fbc/tools/setup-godot-android.sh#L31-L33))

During `make android`, Godot calls the Android SDK's `apksigner` tool, which runs on the JDK (Java 25 here), to sign the APK with that key. To check which key signed an APK, use the following:

```bash
~/Library/Android/sdk/build-tools/36.0.0/apksigner verify --print-certs build/android/tower-defense-poc.apk
# Signer #1 certificate DN: C=US, O=Android, CN=Android Debug
```

## Gotchas

- **Please don't commit keystores** or their passwords, since anyone with a release key can publish updates as you. Godot keeps export passwords in `.godot/export_credentials.cfg`, which is git-ignored for exactly this reason.
- **Losing the release key means losing the app.** Once there's a release key, back it up somewhere safe. Without it, existing installs can't be updated.
- **Debug and release builds can't update each other.** They're signed with different keys, so switching between them on one phone means uninstalling first.
- **Java warnings are harmless.** With Java 25, `apksigner` prints `WARNING: A restricted method in java.lang.System has been called`. That's Java being cautious, not a signing problem.

## Related

- [Exporting to Android](Exporting-to-Android) - where signing happens
- [Deploying with adb](Deploying-with-adb) - installing the signed APK
- [Android docs: Sign your app](https://developer.android.com/studio/publish/app-signing)
