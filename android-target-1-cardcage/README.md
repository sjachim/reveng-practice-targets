# android-target-1-cardcage — CardCage

An authorized reverse-engineering **practice target** (see
[../LICENSE](../LICENSE)). A small, hardened Android flashcards app (signed
APK, minSdk 26). Recover the flag `ctf{cardcage_v1_...}`.

## Run

Install on an emulator or device (Android 8.0+), then open the app and
enter the password `cage` (the gate is not the challenge — it just lets you
explore the running app):

```
adb install -r cardcage.apk
adb shell am start -n com.cardcage/.MainActivity
```

## Objective

Recover the flag. It is **not** printed in normal use, and the class that
computes it is **not** in `classes.dex` — a static decompile of the APK
won't show it, and there is no extracted dex on disk to pull. You'll need
to work out how the app loads its hidden code and either decrypt it or hook
the running process.

Reverse engineering is explicitly authorized — see [../LICENSE](../LICENSE)
and the `PRACTICE_TARGET_MARKER` string in the app.
