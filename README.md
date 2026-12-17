# 365 Gün – Birikdiriş (Android / Kotlin / Jetpack Compose)

A complete, offline-first Android savings tracker application built with **Kotlin**, **Jetpack Compose**, **Material 3**, **Room Database**, and **Preferences DataStore**, fully localized in **Turkmen**.

## Features

- **Home Dashboard (`Baş sahypa`)**: Total saved, total goal, remaining amount, completed/remaining days, completion percentage, animated progress bar, streak tracking, current status indicator, today's quick-complete card, and manual savings entry.
- **365-Day List View (`365 Gün Sanawy`)**: All 365 days with dates, individual editable amounts, optional notes, filter chips (`Ählisi`, `Tamamlanan`, `Tamamlanmadyk`), green completed styling, and one-tap complete/undo.
- **Monthly Calendar View (`Senenama`)**: Full monthly calendar with month navigation, color-coded completed/incomplete/missed dates, and per-date details with quick complete/undo and amount editing.
- **Statistics & Reports (`Statistika`)**: Summary KPIs, Completion Donut Chart, Monthly Savings Bar Chart, 365-Day Cumulative Growth Line Chart, monthly breakdown table, and daily savings history.
- **Settings (`Sazlamalar`)**: Customize daily savings target (default `200 TRY`), total goal (default `73,000 TRY`), start date, currency (`TRY`, `USD`, `EUR`, `TMT`), Light/Dark/System theme, and reset all data with confirmation.

## Opening in Android Studio

1. Extract `365GunBirikdiris.zip`.
2. Open **Android Studio** (Ladybug 2024.2 or newer recommended) and select **File → Open...**.
3. Choose the extracted `365GunBirikdiris` folder.
4. Wait for Gradle Sync to finish (requires JDK 17 — bundled with Android Studio).
5. Connect an Android device (Android 7.0 / API 24+) or start an emulator and press **Run**.

## Building an APK

- **Debug APK**: `Build → Build Bundle(s) / APK(s) → Build APK(s)` (output: `app/build/outputs/apk/debug/app-debug.apk`).
- **Signed Release APK**: `Build → Generate Signed App Bundle or APK → APK`, create or select a keystore, choose `release`, and build.
