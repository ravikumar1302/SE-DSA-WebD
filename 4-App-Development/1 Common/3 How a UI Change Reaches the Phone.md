# How a UI Change Reaches the Phone

📌 You change a button colour in your code. How does that change end up on your phone, and later on every user's phone?

## Capacitor: the full path

```
 src/ (React, CSS)
     │  npm run build          (Vite bundles everything)
     ▼
 dist/  (index.html, JS, CSS)
     │  npx cap sync android   (copies dist into the Android project)
     ▼
 android/app/src/main/assets/public/
     │  ./gradlew assembleDebug   (or "Run" in Android Studio)
     ▼
 app-debug.apk
     │  adb install / Android Studio installs it
     ▼
 📱 phone shows the new colour
```

| Step | Command | What it does |
|---|---|---|
| 1. Build the web app | `npm run build` | Vite turns `src/` into plain HTML, JS and CSS in `dist/` |
| 2. Copy into native project | `npx cap sync android` | Copies `dist/` into the Android project and updates native plugins |
| 3. Build the app | `./gradlew assembleDebug` | Gradle packages web files + native code into an APK |
| 4. Install | `adb install -r app-debug.apk` | Puts the APK on the phone |

📌 The app is a **web page inside a WebView**. The phone runs the copy of `dist/` that was packed into the APK. If you skip step 1 or 2, the phone still shows the **old** UI.

### `cap copy` vs `cap sync`

| Command | Copies web files | Updates native plugins | Use when |
|---|---|---|---|
| `npx cap copy` | ✅ | ❌ | Only web code changed |
| `npx cap sync` | ✅ | ✅ | You added or removed a Capacitor plugin (or not sure) |

### Shortcut: `npx cap run android`

Does sync + build + install + open in one command.

## Faster while developing

Rebuilding the APK for every colour change is slow. Options:

| Way | How | Speed | Good for |
|---|---|---|---|
| PC browser | `npm run dev`, open `localhost:5173` | Instant (hot reload) | Most UI work |
| Phone browser | `adb reverse tcp:5173 tcp:5173`, then open `localhost:5173` in Chrome on the phone | Instant | Touch, real screen size |
| Live reload in the app | `npx cap run android -l --external` | Instant | Testing native plugins with live UI changes |
| Full rebuild | Steps 1 to 4 | 1 to 3 minutes | Final check before release |

📌 **Hot reload / HMR** (Hot Module Replacement): the dev server pushes only the changed file to the page, often keeping the current state.

## What needs a full native rebuild?

| Change | Web build + sync enough? |
|---|---|
| CSS, React components, images in `src/` | ✅ |
| Added a Capacitor plugin (`npm install @capacitor/haptics`) | Needs `cap sync` + Gradle build |
| `AndroidManifest.xml`, permissions, app icon | Needs Gradle build |
| `capacitor.config.ts` | Needs `cap sync` + Gradle build |
| `versionCode` / `versionName` | Needs Gradle build |

## Flutter: a different path

Flutter does not use a WebView. Dart code is compiled and Flutter draws the UI itself.

| Action | Command / key | What happens | Keeps app state? |
|---|---|---|---|
| Hot reload | `r` in `flutter run` | Injects changed Dart code into the running app, rebuilds widgets | ✅ |
| Hot restart | `R` | Restarts the Dart code from `main()` | ❌ |
| Full rebuild | Stop and `flutter run` again | Rebuilds native parts too | ❌ |
| Release build | `flutter build apk` / `flutter build appbundle` | Compiles Dart ahead of time (AOT) to machine code | - |

📌 Hot reload works only in **debug** mode. Native changes (new plugin, manifest, icons) need a full rebuild.

## How a change reaches users

```
 your code ──► release build (AAB) ──► upload to Play Console ──► review
                                                                    │
                       users' phones ◄── Play Store update ◄────────┘
```

- Users get the change only when you **publish a new version** (with a higher `versionCode`) and their phone updates.
- Store review takes hours to a few days.
- 📌 **Live updates** (over-the-air): services such as Capgo or Ionic Appflow can push new web files to a Capacitor app without a store update. Store rules still apply: big behaviour changes should go through a normal release.

## Two ways to build and release: manual vs automatic (CI/CD)

So far every step above is run **by hand on your PC**. That is option 1. Option 2 is to let a server run the same steps for you, automatically, every time you push code.

### Option 1: Manual (on your PC)

```
 your PC:  npm run build → npx cap sync → ./gradlew bundleRelease → sign → upload AAB in Play Console
```

You type the commands (or click in Android Studio / Xcode) and upload the file yourself in the store's website.

### Option 2: Automatic (CI/CD)

**CI/CD** = Continuous Integration / Continuous Delivery. A cloud machine runs the build every time you push to GitHub:

```
 git push ──► GitHub Actions (a cloud machine)
                 ├── install, run tests
                 ├── build the AAB (Android) / IPA (iOS)
                 ├── sign it with keys stored as secrets
                 └── upload to the Play internal track / TestFlight
```

| Term | Meaning | For mobile apps |
|---|---|---|
| **Continuous Integration (CI)** | Every push is built and tested automatically | Catches "it does not build" and failing tests early |
| **Continuous Delivery (CD)** | Every good build is delivered to testers automatically | Uploads to the Play internal track or TestFlight |
| **Continuous Deployment** | Every good build goes to **all users** automatically | Rare for apps, because of store review and the risk. Production is usually a manual button press |

### Manual vs automatic

| | Manual (option 1) | Automatic CI/CD (option 2) |
|---|---|---|
| Setup | None | A few hours to a day the first time |
| Each release | 10 to 30 minutes of your time | Push code (or a tag) and wait |
| Same result every time | ❌ Depends on your PC and memory | ✅ Same clean machine, same steps |
| Forgetting a step (`cap sync`, `versionCode`) | Easy | Not possible once the script is right |
| Runs tests | Only if you remember | ✅ On every push |
| iOS without a Mac | ❌ | ✅ Cloud macOS machines |
| Where the signing key lives | On your PC | Encrypted secret on the CI service (plus your own backup) |
| Cost | Free | 🔄 Free tiers exist; macOS minutes cost more and run out faster |
| Fixing a broken build | Easy, everything is on your PC | Slower: read logs from a remote machine |
| Works for a team | ❌ One person is the "release person" | ✅ Anyone can trigger a release |

### Pros and cons

**Manual**
- ✅ Nothing to learn or set up, so you can release today.
- ✅ Full control and easy to see what went wrong.
- ✅ Free.
- ❌ Slow and boring when repeated every week.
- ❌ Easy to make mistakes: skipped `cap sync`, old `versionCode`, test ads left in.
- ❌ "Works on my machine": the build depends on your PC's Java, Node and SDK versions.
- ❌ iOS needs a Mac.

**Automatic**
- ✅ The same build every time, from a clean machine.
- ✅ Tests run on every push, so bugs are caught before release.
- ✅ A test build reaches your phone (internal track or TestFlight) without you doing anything.
- ✅ iOS builds without owning a Mac.
- ✅ Every build is logged: you can see which commit made which version.
- ❌ Setup and learning: YAML files, secrets, often Fastlane.
- ❌ Secrets need care: a mistake in the workflow can print a password in the logs.
- ❌ 🔄 Can cost money, mainly for macOS (iOS) builds on private repos.
- ❌ The cloud machine images update, so a build can break without you changing anything.
- ❌ It does not remove all manual work: the **first** upload of a new app to Play is done by hand in Play Console, and store listings and reviews are still yours to handle.

### When to use which

| Situation | Choose |
|---|---|
| Learning, first app, first release | **Manual**. Learn each step by hand first, so you understand what CI later does |
| Solo developer, a release once a month or less | **Manual**, maybe with a small script |
| Releasing every week or more | **Automatic** |
| Two or more people on the project | **Automatic** |
| Need iOS builds but have no Mac | **Automatic** (cloud macOS) |
| The app has tests you want to run on every push | **Automatic**, at least the CI part |

**Why not go automatic from day one?** For a small, new app the setup can take longer than all your manual releases for months. And if you have never built by hand, a failing CI build is very hard to understand.

### A middle step: one local script

Before full CI, put the manual steps in one script, so a release is one command on your PC:

```json
// package.json
"scripts": {
  "release:android": "npm run build && npx cap sync android && cd android && ./gradlew bundleRelease"
}
```

- ✅ Removes "I forgot a step" mistakes.
- ✅ Free and easy to change.
- ❌ Still runs on your PC, so no iOS without a Mac and no automatic tests.

### A typical growth path

```
 1. Manual by hand  ──►  2. One local script  ──►  3. CI: build + test on every push
                                                             │
         5. Production release: still a manual click  ◄──  4. CD: upload to internal track / TestFlight
```

### What a CI workflow looks like (Android, GitHub Actions)

```yaml
# .github/workflows/android-release.yml
name: Android release
on:
  push:
    tags: ['v*']                    # runs when you push a tag like v1.2.0

jobs:
  build:
    runs-on: ubuntu-latest          # a fresh Linux machine every time
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 20 }
      - uses: actions/setup-java@v4
        with: { distribution: temurin, java-version: 21 }   # match your project
      - run: npm ci
      - run: npm test
      - run: npm run build && npx cap sync android
      - name: Restore the upload key from a secret
        run: echo "${{ secrets.UPLOAD_KEY_BASE64 }}" | base64 -d > android/upload.jks
      - name: Build the signed AAB
        run: ./gradlew bundleRelease
        working-directory: android
        env:                         # build.gradle reads these instead of keystore.properties
          KEYSTORE_PASSWORD: ${{ secrets.KEYSTORE_PASSWORD }}
          KEY_PASSWORD: ${{ secrets.KEY_PASSWORD }}
      - uses: actions/upload-artifact@v4
        with:
          name: app-release
          path: android/app/build/outputs/bundle/release/app-release.aab
```

- **Secrets** (Settings → Secrets in GitHub) hold the key file (as base64 text) and passwords. They are never written in the repo.
- This workflow stops at "AAB ready to download". To also **upload** to Play, add a step using **Fastlane** (`supply`) or Gradle Play Publisher with a Play Console **service account** key, also stored as a secret.
- 🔄 Action versions (`@v4`) and Java or Node versions change over time. Use the versions your project needs.

### Common tools

| Tool | What it does |
|---|---|
| **GitHub Actions** | General CI built into GitHub. Linux, Windows and macOS machines |
| **Fastlane** | Open source tool that automates signing, screenshots and uploads to Play and App Store Connect |
| **Codemagic** | CI made for mobile apps (strong Flutter support), macOS machines included |
| **Bitrise** | CI made for mobile apps, many ready-made steps |
| **Xcode Cloud** | Apple's own CI for iOS, inside Xcode and App Store Connect |
| **Ionic Appflow** | Build service for Capacitor and Ionic apps |

🔄 Free plans, minute limits and prices of these services change often. Check each one's pricing page.

## Key takeaways

- Capacitor: `npm run build` → `npx cap sync` → Gradle build → install. Skip a step and you see old UI.
- Use the browser dev server for daily UI work; rebuild the app only to check native behaviour.
- Native changes (plugins, manifest, icons, config) always need a native rebuild.
- Flutter: hot reload keeps state, hot restart does not, native changes need a full rebuild.
- Users see your change only after a new version is published and installed.
- Two ways to build and release: **manual** on your PC (simple, best while learning) or **automatic CI/CD** (same build every time, tests on every push, iOS without a Mac). Production release usually stays a manual click.

## Quick questions

1. You changed CSS, ran `./gradlew assembleDebug`, but the phone shows the old colour. Why?
   - You skipped `npm run build` and `npx cap sync`, so the APK still has the old `dist/`.
2. When is `cap copy` not enough?
   - When a native plugin was added or removed. Use `cap sync`.
3. Hot reload vs hot restart in Flutter?
   - Reload keeps app state, restart starts again from `main()`.
4. CI vs CD for a mobile app?
   - CI builds and tests every push. CD also delivers the build to testers (Play internal track, TestFlight).
5. You are a solo developer releasing once a month. Manual or CI/CD?
   - Manual (or a one-command local script) is fine. CI/CD pays off with frequent releases, a team or iOS without a Mac.
6. Where does the signing key live in CI?
   - As an encrypted secret on the CI service, restored into a file during the build. Never in the repo.
