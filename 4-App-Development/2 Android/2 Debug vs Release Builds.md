# Debug vs Release Builds, APK vs AAB and Signing

📌 The same code can be built two ways: **debug** for you while developing, **release** for users. Release can be an **APK** (install directly) or an **AAB** (upload to Play).

## Debug vs release

| | Debug | Release |
|---|---|---|
| Command | `./gradlew assembleDebug` | `./gradlew assembleRelease` / `bundleRelease` |
| Signed with | **Debug key**, made automatically (`~/.android/debug.keystore`) | **Your upload key** (`.jks` file you create) |
| `debuggable` | ✅ true | ❌ false |
| Can upload to Play | ❌ | ✅ (AAB) |
| WebView debugging (`chrome://inspect`) | ✅ | ❌ (by default) |
| `adb shell run-as` (read app files) | ✅ | ❌ |
| Code shrinking (R8) | Off | Optional (`minifyEnabled true`) |
| Ads | Test ad units | Real ad units |
| Speed | Slower, extra checks | Optimised |
| Flutter | JIT, hot reload, debug banner | AOT compiled, no banner, fastest |

```
            same source code
                  │
      ┌───────────┴────────────┐
      ▼                        ▼
   debug build             release build
   debug key               upload key
   test ads                real ads
   inspectable             not inspectable
      │                        │
   your phone           Play Store / testers
```

## Choosing test or real ads by build type

Never use a manual switch you can forget. Let the build decide:

```gradle
// app/build.gradle
buildTypes {
    debug   { buildConfigField "boolean", "REAL_ADS", "false" }
    release { buildConfigField "boolean", "REAL_ADS", "true" }
}
```

Or in code, ask Android if the app is debuggable:

```java
boolean isDebug = (getApplicationInfo().flags & ApplicationInfo.FLAG_DEBUGGABLE) != 0;
```

📌 Then the web code picks `TEST_UNITS` or `REAL_UNITS`. A debug build can never show real ads by mistake.

## APK vs AAB

| | APK (Android Package) | AAB (Android App Bundle) |
|---|---|---|
| What it is | A ready-to-install app file | A publishing format with everything for all devices |
| Install directly on a phone | ✅ | ❌ (needs `bundletool`) |
| Upload to Google Play | Old apps only | ✅ **Required** for new apps (since Aug 2021) |
| Size users download | Everything for every device | Play builds **split APKs** per device: only that phone's screen density, CPU type and language |
| Who signs the final app | You | Google (Play App Signing) |

```
 You upload  app-release.aab
                 │
                 ▼
          Google Play
   ┌─────────┼──────────┐
   ▼         ▼          ▼
 phone A   phone B    phone C
 xxhdpi    xhdpi      xxxhdpi
 arm64     armv7      arm64
 Hindi     English    English
 (each gets only the parts it needs → smaller download)
```

Why build a release **APK** too? To install the exact release build on your own phone and test it before uploading.

## Signing

📌 Every Android app must be **signed**. The signature proves updates come from the same developer. Android only installs an update if it has the **same signature** as the installed app.

### The three keys

| Key | Who has it | Used for |
|---|---|---|
| **Debug key** | Your PC, auto created | Debug builds |
| **Upload key** | You (a `.jks` keystore file + password) | Signing the AAB you upload |
| **App signing key** | Google (Play App Signing) | Signing the APKs users actually install |

```
 you ──sign with upload key──► AAB ──► Play checks upload key
                                          │
                              Play re-signs with app signing key
                                          │
                                          ▼
                                    users' phones
```

- **Lost the upload key?** Ask Google support to reset it (Play App Signing makes this possible).
- Keep the `.jks` file and password **backed up offline**, and **never in git**.

### Creating an upload key

```bash
keytool -genkeypair -v -keystore myapp-upload.jks -storetype PKCS12 \
  -alias myapp-upload -keyalg RSA -keysize 2048 -validity 10000
```

### Giving it to Gradle without putting passwords in git

```properties
# android/keystore.properties   (add to .gitignore)
storeFile=../../keys/myapp-upload.jks
storePassword=*****
keyAlias=myapp-upload
keyPassword=*****
```

```gradle
// app/build.gradle
def props = new Properties()
def file = rootProject.file('keystore.properties')
if (file.exists()) file.withInputStream { props.load(it) }

android {
    signingConfigs {
        release {
            storeFile file(props['storeFile'])
            storePassword props['storePassword']
            keyAlias props['keyAlias']
            keyPassword props['keyPassword']
        }
    }
    buildTypes { release { signingConfig signingConfigs.release } }
}
```

### Certificate fingerprints (SHA-1, SHA-256)

- Each key has fingerprints. Services like Firebase Auth and Google Sign-In ask for them.
- See them:

```bash
keytool -list -v -keystore myapp-upload.jks -alias myapp-upload   # upload key
./gradlew signingReport                                                      # debug + release
```

- The **app signing key** fingerprint is in Play Console → Test and release → App integrity.

### Why release won't install over debug

```
 phone has: debug build (debug key)
 you try:   adb install app-release.apk (upload key)
 result:    INSTALL_FAILED_UPDATE_INCOMPATIBLE (signatures do not match)
 fix:       adb uninstall com.example.myapp  → deletes the app's data
```

## R8: shrinking and obfuscation

| What R8 does | Effect |
|---|---|
| **Shrink** | Removes unused code and resources → smaller app |
| **Obfuscate** | Renames classes to `a`, `b`, `c` → harder to reverse engineer |
| **Optimise** | Simplifies code |

```gradle
release {
    minifyEnabled true          // turn on R8
    shrinkResources true
    proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
}
```

📌 R8 can remove code that is only used by reflection (common in plugins). Then the release build crashes while debug works. Fix with **keep rules** in `proguard-rules.pro`, and always test the release build.

- R8 makes a `mapping.txt` file to turn `a.b.c` back into real names in crash reports. Crashlytics uploads it; Play Console accepts it too.
- In Capacitor apps, most code is JS in the WebView, so R8 saves less than in native apps.

## Release checklist

1. Raise `versionCode` and `versionName`.
2. `npm run build` and `npx cap sync android` (Capacitor).
3. `./gradlew bundleRelease assembleRelease`.
4. Check it is signed: `keytool -printcert -jarfile app-release.aab`.
5. Uninstall debug, install `app-release.apk` on your phone, test every screen (look at ads, never tap them).
6. Upload the AAB to Play Console.

## Key takeaways

- Debug = debug key, debuggable, test ads. Release = your upload key, not debuggable, real ads.
- AAB is what Play wants; Play turns it into small split APKs per device. Build a release APK to test on your phone.
- Updates need the same signature. Keep the upload key safe and out of git; Play App Signing holds the final key.
- R8 shrinks and obfuscates; it can break plugins, so test release builds.

## Quick questions

1. Can you install an AAB directly on a phone?
   - No. It is a publishing format. Use the release APK or `bundletool`.
2. Why does a feature work in debug but crash in release?
   - Often R8 removed or renamed code; add keep rules.
3. Who signs the APK that users install from Play?
   - Google, with the app signing key (Play App Signing).
4. You lost the upload key. Is the app dead?
   - No, with Play App Signing you can request an upload key reset.
