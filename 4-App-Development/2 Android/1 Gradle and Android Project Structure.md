# Gradle and Android Project Structure

📌 **Gradle** is the build tool for Android. It takes your code, resources and libraries and turns them into an installable app (APK) or a store upload (AAB).

## Web analogy

| Web world | Android world |
|---|---|
| `npm` downloads packages | Gradle downloads libraries (from `google()`, `mavenCentral()`) |
| `package.json` | `build.gradle` |
| `npm run build` | `./gradlew assembleDebug` |
| Vite / webpack bundles files | Android Gradle Plugin (AGP) compiles and packages |
| `node_modules/` | `~/.gradle/caches/` |
| `package-lock.json` / `.nvmrc` pins versions | Gradle wrapper pins the Gradle version |

## What Gradle does in a build

```
 Java / Kotlin code ──► compile ──┐
 res/ (images, xml) ──► merge ────┤
 assets/ (web files) ─────────────┼──► package ──► sign ──► app-debug.apk
 libraries (AdMob, Firebase) ─────┤                         or app-release.aab
 AndroidManifest.xml ──► merge ───┘
```

## The Gradle wrapper (`gradlew`)

- `gradlew` (Mac/Linux) and `gradlew.bat` (Windows) are small scripts in the project.
- They download the **exact Gradle version** the project needs (set in `gradle/wrapper/gradle-wrapper.properties`).
- So you never install Gradle yourself; always run `./gradlew`, not `gradle`.

```properties
# gradle/wrapper/gradle-wrapper.properties
distributionUrl=https\://services.gradle.org/distributions/gradle-8.14-all.zip
```

📌 Gradle runs on **Java**. You need a JDK installed (Android Studio ships one). Wrong Java version is a very common build error.

## The files

```
 android/
 ├── settings.gradle          which modules are in the project (app, capacitor-android, plugins)
 ├── build.gradle             project level: Gradle plugin versions, repositories
 ├── gradle.properties        settings: memory for Gradle, AndroidX on
 ├── local.properties         path to Android SDK on THIS computer (not in git)
 ├── variables.gradle         (Capacitor) SDK and library versions in one place
 ├── gradlew / gradlew.bat
 ├── gradle/wrapper/
 └── app/
     ├── build.gradle         app level: app id, versions, build types, dependencies
     ├── proguard-rules.pro   R8 keep rules
     ├── google-services.json (Firebase)
     └── src/main/
         ├── AndroidManifest.xml
         ├── java/com/example/myapp/MainActivity.java
         ├── res/             icons, strings, styles, xml
         └── assets/public/   (Capacitor) the copied web build
```

### `app/build.gradle`: the important one

```gradle
android {
    namespace "com.example.myapp"
    compileSdk 36

    defaultConfig {
        applicationId "com.example.myapp"   // the app's identity on Play, never change
        minSdkVersion 24                          // oldest Android supported (7.0)
        targetSdkVersion 36                       // Android behaviour the app is built for
        versionCode 7
        versionName "2.2.1"
    }

    buildTypes {
        release {
            minifyEnabled false                   // R8 shrinking
            signingConfig signingConfigs.release
        }
    }
}

dependencies {
    implementation "androidx.appcompat:appcompat:1.7.1"
}
```

### Groovy vs Kotlin DSL

| File | Language |
|---|---|
| `build.gradle` | Groovy (older, Capacitor uses this) |
| `build.gradle.kts` | Kotlin (new Android Studio default, Flutter newer templates) |

Same ideas, slightly different syntax (`minSdk = 24` vs `minSdkVersion 24`).

### `gradle.properties`

```properties
org.gradle.jvmargs=-Xmx2048m     # memory for Gradle; raise if "out of memory", lower on low-RAM PCs
android.useAndroidX=true
```

## Gradle tasks (commands)

Run from the `android/` folder:

| Command | What it does | Output |
|---|---|---|
| `./gradlew assembleDebug` | Debug APK | `app/build/outputs/apk/debug/app-debug.apk` |
| `./gradlew installDebug` | Build + install debug on the connected phone | - |
| `./gradlew assembleRelease` | Release APK | `app/build/outputs/apk/release/app-release.apk` |
| `./gradlew bundleRelease` | Release AAB for Play | `app/build/outputs/bundle/release/app-release.aab` |
| `./gradlew clean` | Delete the `build/` folders | - |
| `./gradlew tasks` | List all tasks | - |
| `./gradlew --stop` | Stop background Gradle daemons (frees memory) | - |

📌 The first build is slow (downloads Gradle and libraries). Later builds are faster thanks to the cache and the **Gradle daemon** (a background process that stays warm).

## AndroidManifest.xml

The app's "ID card" for Android.

| Part | Example | Meaning |
|---|---|---|
| `<uses-permission>` | `INTERNET`, `POST_NOTIFICATIONS` | What the app may do |
| `<application>` | icon, label, `allowBackup`, theme | App-wide settings |
| `<activity>` | `MainActivity`, `screenOrientation="portrait"` | A screen. The `LAUNCHER` one opens from the icon |
| `<meta-data>` | AdMob App ID, Firebase settings | Values for libraries |
| `<provider>`, `<receiver>`, `<service>` | FileProvider, boot receiver | Other components |

📌 The final manifest is **merged**: every library adds its own parts. See it in Android Studio: open the manifest → "Merged Manifest" tab.

## `res/` folder

| Folder | Holds |
|---|---|
| `mipmap-*` | App icons per density |
| `drawable` | Images, vector shapes, splash, notification icon |
| `values/strings.xml` | App name and text |
| `values/styles.xml` | Themes (launch theme, status bar) |
| `xml/` | Config files (file paths, backup rules, network security) |

## `MainActivity`

- The one Android screen that holds your app.
- In Capacitor it extends `BridgeActivity`, which creates the WebView and loads `assets/public/index.html`.
- In Flutter it extends `FlutterActivity`, which starts the Flutter engine.
- You add native code here only for special cases.

## The SDK levels

| Setting | Meaning | Example |
|---|---|---|
| `minSdk` | Oldest Android that can install the app | 24 = Android 7.0 |
| `targetSdk` | Android version whose rules and behaviour the app follows | 36 = Android 16 |
| `compileSdk` | Android APIs available when compiling | 36 |

| API level | Android version |
|---|---|
| 24 | 7.0 |
| 26 | 8.0 |
| 29 | 10 |
| 31 | 12 |
| 33 | 13 |
| 34 | 14 |
| 35 | 15 |
| 36 | 16 |

🔄 Google Play requires a **recent `targetSdk`** for new apps and updates. The requirement goes up about once a year (usually by end of August). Check Play Console's policy page before each release.

## `applicationId` vs `namespace`

| | `applicationId` | `namespace` |
|---|---|---|
| Used for | App identity on the phone and Play Store | Java/Kotlin package of the generated `R` class |
| Can change after release | ❌ Never (it would be a new app) | ✅ (code change only) |
| Usually | Same value as `namespace` | |

## Key takeaways

- Gradle builds Android apps. Always use the wrapper `./gradlew`; it needs a JDK.
- `app/build.gradle` holds the app id, SDK levels, versions, build types and dependencies.
- Main tasks: `assembleDebug`, `bundleRelease`, `clean`.
- `AndroidManifest.xml` = permissions, activities, meta-data; final version is merged from all libraries.
- `minSdk` = oldest supported, `targetSdk` = behaviour level (Play raises it yearly), `compileSdk` = APIs to compile with.

## Quick questions

1. Why run `./gradlew` and not `gradle`?
   - The wrapper uses the exact Gradle version the project needs and downloads it if missing.
2. Where does the release AAB end up?
   - `app/build/outputs/bundle/release/app-release.aab`.
3. `minSdk 24`: can Android 6 users install it?
   - No. Android 6 is API 23.
4. Should `local.properties` be in git?
   - No. It holds the SDK path of your own computer.
