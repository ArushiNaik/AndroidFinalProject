# Android Food Explorer 🍴

**Kotlin · Android · Jetpack Compose · Room · Hilt**

Browse food and explore restaurants through a native Android interface. This forked course project uses a repository layer, local persistence and shared view-model state.

[Portfolio](https://github.com/ArushiNaik) · [Browse source](https://github.com/ArushiNaik/AndroidFinalProject)

## What to explore

- Food and restaurant detail screens.
- Profile navigation and shared view-model state.
- Room entities, DAOs and converters.
- Hilt dependency injection.

## A guide to the code

- `app/src/main/java/com/example/android_finalproject/MainActivity.kt` — navigation entry point
- `app/src/main/java/com/example/android_finalproject/data/local` — local persistence
- `app/build.gradle.kts` — SDK and dependencies

## Run locally

Open the root in Android Studio, install Android SDK 35 and let Gradle sync. Create an emulator or connect a device running API 24+. Select the `app` run configuration and press Run.

Compile and target SDK: 35. Minimum SDK: 24. Use the JDK required by the checked-in Android Gradle plugin. With the Android SDK configured, a command-line debug build is:

```bash
./gradlew assembleDebug
```

Windows: `gradlew.bat assembleDebug`.

## Project notes

This is a development/portfolio app, not a live delivery service. No payment or fulfillment integration is claimed. Android builds were not rerun for this documentation update.

## Context

Forked Android coursework. Upstream contributors retain attribution through the fork relationship and Git history.
