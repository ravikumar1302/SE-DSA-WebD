# Android - Introduction

## What is it

Everything that is specific to Android: the Gradle build, the Android project folder, debug vs release builds, APK vs AAB, signing, `adb` and the Google Play Console.

## Why it matters

The app code can be shared across platforms. Turning it into a file Google Play accepts and keeping the release healthy afterwards is Android-only work.

## Topics

| # | Note | Covers |
|---|---|---|
| 1 | [Gradle and Android Project Structure](1%20Gradle%20and%20Android%20Project%20Structure.md) | What Gradle is, wrapper, `build.gradle`, tasks, manifest, `res/`, SDK levels |
| 2 | [Debug vs Release Builds](2%20Debug%20vs%20Release%20Builds.md) | Debug vs release, APK vs AAB, upload key, Play App Signing, R8 |
| 3 | [adb and Testing on a Phone](3%20adb%20and%20Testing%20on%20a%20Phone.md) | USB debugging, adb commands, `chrome://inspect`, test checklist |
| 4 | [Linking Play Console AdMob and Firebase](4%20Linking%20Play%20Console%20AdMob%20and%20Firebase.md) | Package name as the key, what each link gives, SHA fingerprints |
| 5 | [Play Console and Publishing](5%20Play%20Console%20and%20Publishing.md) | Developer account, tracks, 12 testers rule, App content, listing, staged rollout, vitals |

## Practice and commands

- [Practice](Practice.md): scenarios to test yourself on this folder
- [Commands Cheatsheet](../Commands%20Cheatsheet.md): every command in one place

## Facts that change over time

🔄 marks numbers and rules that Google and Apple change from time to time: fees, tester rules, review times and limits. They reflect the rules as of late 2026 and may have changed since. Before a real release, confirm them on the official page.

## Resources

- Android developers: https://developer.android.com
- Play Console help: https://support.google.com/googleplay/android-developer
