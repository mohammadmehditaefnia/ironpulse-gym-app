# IronPulse — Offline Android Gym App (GitHub APK Builder)

## Features (100% Offline)
- **Multi-Account Profiles**: Switch between separate accounts (each with its own routines, weights, PRs, and history).
- **Workout Session Timer**: Live elapsed timer with configurable session goal progress bar.
- **Distraction-Free Focus Mode**: Full-screen active exercise view with sweat-proof weight/rep steppers, one-tap set completion, auto rest countdown, and music controls.
- **Built-in Gym Music Player**: Load local MP3/WAV/M4A files from your phone or use built-in offline focus beats (128 BPM Pulse, 40 Hz Focus, Deep Flow) while training.
- **Set/Rest Timer, Rep Tempo Pacer & Stopwatch**: Circular countdown timers with sound & vibration.
- **Gym Plan `.txt` Importer + Manual Entry**: Import multi-day plans from a single `.txt` file, or add/edit exercises one by one by hand.

## Gym Plan `.txt` Format
Put `# Day Name` on its own line, followed by one exercise per line:
```text
# Push Day
Barbell Bench Press | Chest | 4x8 | 60 | 90
Incline Dumbbell Press | Chest | 3x10 | 22.5 | 75

# Pull Day
Pull-Ups | Back | 4x10 | 0 | 90
Seated Cable Row | Back | 3x10 | 50 | 75
```
Format: `Exercise Name | Muscle Group | SetsxReps | Weight | RestSeconds`

## Build Your `.apk` on GitHub
1. Push all files (including `.github/workflows/build-apk.yml`) to a GitHub repo.
2. Open the **Actions** tab → **Build IronPulse Android APK**.
3. Download **`IronPulse-Android-APK`** from Artifacts, unzip, and install `app-debug.apk`.
