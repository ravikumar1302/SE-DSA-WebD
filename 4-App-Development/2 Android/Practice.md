# Practice: Android

Scenarios, not coding tasks. For each one, work out the cause and the fix using the notes in this folder before checking the hint.

---

### 1. Build fails: "Unsupported class file major version" or "requires Java 17"

`./gradlew assembleDebug` stops with a Java version error.

**Think through**: what does Gradle run on, and which Java is it using?

**Hint**: the JDK version is wrong for this Gradle / Android Gradle Plugin. Point `JAVA_HOME` to the right JDK (Android Studio ships one), file 1.

---

### 2. Gradle runs out of memory on a low-RAM PC

The build stops with "Java heap space" or the PC freezes.

**Think through**: where is Gradle's memory set, and what else is using memory?

**Hint**: adjust `org.gradle.jvmargs` in `gradle.properties`, close other apps, run `./gradlew --stop` to kill old daemons, file 1.

---

### 3. Changing the app id in a later version

Someone asks whether they can change `applicationId` from `com.example.myapp` to `com.example.notes` in version 3.

**Think through**: what does Play use as the app's identity, and what happens to users' data?

**Hint**: it becomes a new app on Play; existing users stay on the old one with their data. Never change it after release, file 1.

---

### 4. The release APK will not install on your phone

`adb install app-release.apk` fails with `INSTALL_FAILED_UPDATE_INCOMPATIBLE`.

**Think through**: what is already installed, and which key signed it?

**Hint**: a debug build (debug key) is installed. Uninstall it first, knowing it deletes its data, file 2.

---

### 5. Works in debug, crashes in release

A feature that uses a plugin works in debug but crashes right away in the release build.

**Think through**: what is different in release that changes the code itself?

**Hint**: R8 (`minifyEnabled true`) removed or renamed classes used by reflection. Add keep rules to `proguard-rules.pro`, file 2.

---

### 6. Release build is unsigned

The release build succeeds, but Play rejects the AAB as unsigned.

**Think through**: where does Gradle get the signing details, and what if that file is missing?

**Hint**: `keystore.properties` is missing or has wrong paths, so the `signingConfig` was skipped. Check with `keytool -printcert -jarfile`, file 2.

---

### 7. You lost the upload key

The `.jks` file is gone and you need to ship an update.

**Think through**: who holds the key that signs users' APKs?

**Hint**: with Play App Signing, Google holds the app signing key. Request an upload key reset in Play Console, file 2.

---

### 8. `adb devices` shows nothing

The phone is plugged in, but the list is empty.

**Think through**: what needs to be on for the phone to talk to adb?

**Hint**: Developer options and USB debugging on, a data cable (not charge-only), accept the popup, try another USB mode, file 3.

---

### 9. `localhost:5173` does not load on the phone

The dev server runs on the PC, but the phone's browser cannot open `localhost:5173`.

**Think through**: on the phone, what does `localhost` point to?

**Hint**: the phone itself. Run `adb reverse tcp:5173 tcp:5173`, file 3.

---

### 10. AdMob cannot link to the store listing

AdMob says it cannot find the app on Google Play.

**Think through**: is the app public yet, and does the package name match?

**Hint**: the app must be live on Play and the package name must be the same in all three services, file 4.

---

### 11. Google Sign-In fails only in the Play version

Sign-in works from your debug build but fails for users who installed from Play.

**Think through**: which certificate signed the Play version?

**Hint**: add the **app signing key** SHA-1 / SHA-256 from Play Console → App integrity to Firebase, file 4.

---

### 12. Production access is still locked

Your personal account ran a closed test, but Play will not let you apply for production.

**Think through**: what are the exact rules of the closed test?

**Hint**: at least 12 testers opted in for 14 days in a row (check the current rule on the Dashboard). If the count dropped, the days may restart, file 5.

---

### 13. A bad bug went out in the new version

Crash reports jump right after a release that is at 20% rollout.

**Think through**: how do you stop more users getting it?

**Hint**: halt the staged rollout, fix, raise `versionCode`, upload a new release, file 5.

---

### 14. Play shows a warning on your store page

Android vitals shows a user-perceived ANR rate of 0.8%.

**Think through**: what is the threshold, and what causes ANRs?

**Hint**: the overall ANR threshold is 0.47% (as of late 2026). Find the main-thread blocking work (long sync work at startup, heavy loops) using vitals and Crashlytics, file 5.
