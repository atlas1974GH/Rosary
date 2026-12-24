# Rosary

A clean, distraction-free **digital rosary counter and prayer guide** for Android. Works fully offline with a clear, customizable interface, English and Latin prayers, gentle haptics, chimes, and a private on-device prayer log.

## Features

- **Guided Rosary Counter** — Step through the opening prayers, all four sets of mysteries (**Joyful**, **Sorrowful**, **Glorious**, **Luminous**), the **All 15 mysteries** option, or a custom bead count.
- **English & Latin Prayers** — Read the words of the current prayer inline or browse the full **Prayer library** in rosary order.
- **Haptic & Audio Feedback** — Distinct vibration patterns for regular beads, the start of each mystery decade, the 10th Hail Mary, and completion, plus optional soft chimes (with a quick **Test buzz** button).
- **Auto-Hiding Prayer Log** — Keep track of when you prayed with time-of-day chips, optional notes, automatic logging for finished rounds, a 7-day bar view, and a daily streak counter. Stays neatly tucked away until you open it and hides automatically when you resume tapping beads.
- **Clear, Customizable Look** —
  - Light and dark mode support.
  - Built-in colour themes (*Olive green*, *Sage green*, *Moss green*, *Khaki olive*, *Yellow olive*, *Olive gold*, *Original teal*) plus a custom two-colour picker.
  - Background options: **Plain**, the bundled **Pearl rosary** photo, or **Your photo** (picked from your device) with an adjustable overlay slider.
- **Privacy First** — No accounts, no tracking, no servers. Your prayer log, preferences, and chosen background photo stay strictly on your device via `localStorage`.

## Tech Stack

- **Android wrapper:** Kotlin, Jetpack Compose, Material 3, edge-to-edge `WebView` with native file picker, lifecycle handling, and back navigation.
- **UI & logic:** Self-contained HTML/CSS/JavaScript bundled offline inside `app/src/main/assets/`.
- **Requirements:** Android 7.0+ (`minSdk 24`).

## Project Structure

```text
app/src/main/
├── assets/
│   ├── index.html             # Rosary counter, prayer library, log, and themes
│   └── bg-pearl-rosary.jpg    # Built-in Pearl rosary background image
├── java/com/example/rosary/
│   ├── MainActivity.kt        # Edge-to-edge Compose WebView host & photo picker
│   └── ui/theme/              # Compose theme definitions
├── res/
│   ├── mipmap-*/              # Adaptive, legacy, and monochrome pearl rosary icons
│   ├── values/                # App name ("Rosary"), colors, light theme
│   └── values-night/          # Dark theme
└── AndroidManifest.xml        # Permissions (INTERNET for optional font, VIBRATE)
```

## Build from Source

1. Open the project folder in **Android Studio**.
2. Wait for Gradle sync to finish.
3. Run on a device/emulator, or build the debug APK from the terminal:

   ```bash
   ./gradlew assembleDebug
   ```

   On Windows:

   ```powershell
   .\gradlew.bat assembleDebug
   ```

4. The built APK is written to:

   ```text
   app/build/outputs/apk/debug/Rosary-debug.apk
   ```

## Install

Download `Rosary-debug.apk` from the **Releases** page (or build it above), open it on your Android phone, and allow installation from your browser or file manager if prompted.

## Permissions

- **`VIBRATE`** — Haptic feedback while counting beads.
- **`INTERNET`** — Optional loading of the *Manrope* Google Font when online (falls back cleanly to the system font when offline).

---

*Built as a first Android app.*
