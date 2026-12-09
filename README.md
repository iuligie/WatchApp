# WatchApp

A minimal Wear OS test app for the Samsung Galaxy Watch 4, written in Java.

## What it is

WatchApp is a small Android Wear OS project, built from Android Studio's Wear OS template. It was created to test building and deploying an app to a Galaxy Watch 4.

> **Note:** The source code is on the `master` branch. The default `main` branch contains only this README and a `.gitignore`. The two branches have separate histories.

## What it does

- Launches one activity (`MainActivity`) that shows the text "This is a test app for Galaxy Watch 4".
- Uses `BoxInsetLayout`, so the content stays visible on both round and square watch screens.
- Is declared as a standalone Wear OS app, so it does not need a companion phone app.

## Tech stack

- Java
- Android SDK: compileSdk 31, minSdk 28, targetSdk 30
- Android Gradle Plugin 7.0.3 and Gradle 7.0.2 (via the included wrapper)
- AndroidX Wear (`androidx.wear:wear`), Google Play Services Wearable and View Binding

## Getting started

Requirements: Android Studio (or the Android SDK) and a Wear OS device or emulator running API 28 or later.

```sh
git clone https://github.com/iuligie/WatchApp.git
cd WatchApp
git checkout master
./gradlew assembleDebug
```

To install the app on a connected watch or emulator, run `./gradlew installDebug`, or open the project in Android Studio and run it there.

## Project timeline

- Started: 2021-10-22
- Last updated: 2021-10-22
