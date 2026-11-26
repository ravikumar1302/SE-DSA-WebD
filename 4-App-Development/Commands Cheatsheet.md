# Commands Cheatsheet

Every command used across the app development notes, in one place. Explanations live in the notes, this file is for looking things up while working. Replace `com.example.myapp` with your app id.

## Capacitor

```bash
npm install @capacitor/core @capacitor/cli     # add Capacitor to a web project
npx cap init                                   # create capacitor.config.ts (app name, app id, webDir)
npm install @capacitor/android @capacitor/ios  # platform packages
npx cap add android                            # create the android/ folder
npx cap add ios                                # create the ios/ folder (Mac)

npm run build                                  # web build into dist/
npx cap copy android                           # copy dist/ only
npx cap sync android                           # copy dist/ + update native plugins (use after adding a plugin)
npx cap open android                           # open in Android Studio
npx cap open ios                               # open in Xcode
npx cap run android                            # sync + build + install + launch
npx cap run android -l --external              # live reload on the phone from the dev server
npx cap doctor                                 # check versions and setup problems
npx capacitor-assets generate                  # icons and splash for all sizes (@capacitor/assets)
```

## Gradle (run inside `android/`)

```bash
./gradlew assembleDebug        # debug APK    → app/build/outputs/apk/debug/app-debug.apk
./gradlew installDebug         # build + install debug on the connected phone
./gradlew assembleRelease      # release APK  → app/build/outputs/apk/release/app-release.apk
./gradlew bundleRelease        # release AAB  → app/build/outputs/bundle/release/app-release.aab
./gradlew clean                # delete build folders
./gradlew signingReport        # SHA-1 / SHA-256 of debug and release keys
./gradlew tasks                # list all tasks
./gradlew --stop               # stop Gradle daemons (frees memory)
```

On Windows PowerShell or cmd use `.\gradlew.bat` (or `gradlew`) instead of `./gradlew`.

## Signing (keytool, comes with the JDK)

```bash
# create an upload key
keytool -genkeypair -v -keystore myapp-upload.jks -storetype PKCS12 \
  -alias myapp-upload -keyalg RSA -keysize 2048 -validity 10000

keytool -list -v -keystore myapp-upload.jks -alias myapp-upload   # show fingerprints
keytool -printcert -jarfile app-release.aab                                 # check a build is signed
```

## adb

```bash
adb devices                                         # list connected phones
adb install -r app-debug.apk                        # install or replace
adb uninstall com.example.myapp                # uninstall (deletes app data)
adb shell monkey -p com.example.myapp 1        # open the app
adb shell am force-stop com.example.myapp      # kill the app
adb shell pm clear com.example.myapp           # clear all app data
adb reverse tcp:5173 tcp:5173                       # phone's localhost:5173 → PC's dev server

adb logcat                                          # all logs
adb logcat --pid=$(adb shell pidof com.example.myapp)   # this app only (bash)
adb logcat -c                                       # clear old logs

adb exec-out screencap -p > shot.png                # screenshot
adb shell screenrecord /sdcard/demo.mp4             # record (Ctrl+C to stop)
adb pull /sdcard/demo.mp4                           # copy a file to the PC

adb shell run-as com.example.myapp ls shared_prefs                       # app files (debug builds only)
adb shell run-as com.example.myapp cat shared_prefs/CapacitorStorage.xml # read saved data
adb shell bmgr backupnow com.example.myapp     # force an Auto Backup now

adb shell getprop ro.build.version.release          # Android version
adb shell setprop debug.firebase.analytics.app com.example.myapp   # Firebase DebugView on
adb shell setprop debug.firebase.analytics.app .none.                   # DebugView off

adb pair 192.168.1.20:37000                         # wireless debugging: pair (Android 11+)
adb connect 192.168.1.20:41000                      # wireless debugging: connect
```

## Flutter

```bash
flutter doctor                  # check setup (SDKs, Android Studio, Xcode)
flutter create my_app           # new project
flutter pub get                 # install packages from pubspec.yaml
flutter pub add shared_preferences   # add a package
flutter devices                 # list phones and emulators
flutter run                     # run debug on a device (r = hot reload, R = hot restart, q = quit)
flutter run --release           # run a release build on the device
flutter build apk               # release APK
flutter build appbundle         # release AAB
flutter build ipa               # iOS archive (Mac)
flutter clean                   # delete build output
flutter analyze                 # static checks
flutter test                    # unit and widget tests
dart run flutter_launcher_icons # generate icons
dart run flutter_native_splash:create   # generate splash
```

## iOS (Mac)

```bash
npx cap sync ios                # Capacitor: copy web build + plugins
npx cap open ios                # open Xcode
cd ios/App && pod install       # CocoaPods projects only
xcrun simctl list devices       # list simulators
```

In Xcode: **Product → Archive**, then **Distribute App → App Store Connect**.

## Where to find things

| What | Where |
|---|---|
| App id, versions, SDK levels | `android/app/build.gradle` |
| Permissions, AdMob App ID | `android/app/src/main/AndroidManifest.xml` |
| App name | `android/app/src/main/res/values/strings.xml` |
| Gradle memory | `android/gradle.properties` |
| Firebase config | `android/app/google-services.json`, `ios/App/App/GoogleService-Info.plist` |
| iOS settings and permission texts | `ios/App/App/Info.plist` |
| Capacitor settings | `capacitor.config.ts` |
| Flutter packages and version | `pubspec.yaml` |
| Debug WebView | Chrome → `chrome://inspect` (Android), Safari → Develop (iOS) |
| App signing SHA | Play Console → Test and release → App integrity |
