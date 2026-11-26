# iOS Setup and Project Structure

📌 Building for iOS needs Apple's tools, which only run on **macOS**. The idea is the same as Android (build, sign, upload); the names are different.

## What you need

| Need | Detail |
|---|---|
| **A Mac** | Xcode runs only on macOS. No Mac? Use a cloud Mac (MacinCloud, MacStadium) or a CI with macOS machines (GitHub Actions, Codemagic, Bitrise) |
| **Xcode** | Free from the Mac App Store. Includes the iOS SDK and the Simulator |
| **Apple ID** | Free. Enough to run on your own iPhone (app expires after 7 days 🔄) |
| **Apple Developer Program** 🔄 | $99, paid **every year** (unlike Play's one-time $25). Needed for TestFlight and the App Store |
| An iPhone | Optional, the Simulator covers most testing |

Organisation membership needs a D-U-N-S number, like Play.

## Adding iOS to a project

**Capacitor:**

```bash
npm install @capacitor/ios
npx cap add ios          # creates the ios/ folder
npm run build
npx cap sync ios         # copies web build + plugins
npx cap open ios         # opens Xcode
```

**Flutter:** the `ios/` folder already exists. Run `flutter run` with an iPhone or Simulator, or open `ios/Runner.xcworkspace` in Xcode.

## Folder structure (Capacitor)

```
 ios/App/
 ├── App.xcodeproj / App.xcworkspace   open this in Xcode
 ├── App/
 │   ├── AppDelegate.swift              app start (like MainActivity)
 │   ├── Info.plist                     app settings (like AndroidManifest)
 │   ├── Assets.xcassets/               app icon, colours, images
 │   ├── Base.lproj/LaunchScreen.storyboard   splash
 │   ├── GoogleService-Info.plist       Firebase (like google-services.json)
 │   └── public/                        copied web build
 └── Podfile  or  Package.swift         native dependencies
```

### Android ↔ iOS names

| Android | iOS |
|---|---|
| Android Studio | Xcode |
| Gradle | Xcode build system + CocoaPods / Swift Package Manager |
| `build.gradle` dependencies | `Podfile` (CocoaPods) or Swift packages (SPM) |
| `AndroidManifest.xml` | `Info.plist` |
| `applicationId` | **Bundle Identifier** |
| `versionName` / `versionCode` | Version / Build |
| `res/mipmap` | `Assets.xcassets/AppIcon` |
| `MainActivity` | `AppDelegate` + view controller |
| Emulator | Simulator |
| APK / AAB | `.ipa` (built through an **Archive**) |
| Keystore (`.jks`) | Certificate + provisioning profile |
| `adb logcat` | Xcode console |
| `chrome://inspect` | Safari → Develop menu |

### Dependency managers

| | CocoaPods | Swift Package Manager (SPM) |
|---|---|---|
| File | `Podfile` | Packages in the Xcode project / `Package.swift` |
| Install command | `pod install` | Xcode resolves automatically |
| Status | Older, still common | Apple's own, the new default in recent Capacitor and Flutter versions |

📌 With CocoaPods, always open the **`.xcworkspace`**, not the `.xcodeproj`.

## Info.plist: what goes in it

| Key | Meaning |
|---|---|
| `CFBundleDisplayName` | Name under the icon |
| `CFBundleShortVersionString` | Version (`1.2.0`) |
| `CFBundleVersion` | Build number (`7`) |
| `NSUserTrackingUsageDescription` | Text for the tracking (ATT) prompt |
| `NSCameraUsageDescription` etc | Why you need each permission (**required**, app is rejected without it) |
| `GADApplicationIdentifier` | AdMob App ID (like the Android manifest meta-data) |
| `SKAdNetworkItems` | Ad networks allowed to measure installs |
| `UISupportedInterfaceOrientations` | Portrait / landscape |

## Signing: certificates and profiles

📌 Android signs with one key you make. iOS uses **three things** Apple issues together:

| Thing | What it is | Like on Android |
|---|---|---|
| **Certificate** | Proves who you are (Development or Distribution) | The keystore |
| **App ID** | Registered bundle identifier + enabled capabilities (push, iCloud...) | The `applicationId` |
| **Provisioning profile** | Joins certificate + App ID (+ test devices) and allows the app to run | No direct equivalent |

```
 Certificate (you)  +  App ID (com.example.myapp)  +  Devices (for dev)
                              │
                              ▼
                    Provisioning profile
                              │
                              ▼
                  Xcode signs the app with it
```

📌 Easiest: Xcode → target → **Signing & Capabilities** → tick **Automatically manage signing** and pick your team. Xcode creates and renews everything.

## Building for release

1. Xcode: choose **Any iOS Device (arm64)** as target.
2. **Product → Archive**.
3. Organizer opens → **Distribute App** → **App Store Connect** → Upload.
4. The build appears in App Store Connect after processing (minutes to an hour).

Flutter shortcut: `flutter build ipa`, then upload with Xcode or the Transporter app.

## Key takeaways

- iOS builds need macOS + Xcode. $99/year Apple Developer Program for TestFlight and the store.
- `Info.plist` is the iOS manifest; every permission needs a usage description.
- Bundle Identifier = `applicationId`. Version + Build = `versionName` + `versionCode`.
- Signing = certificate + App ID + provisioning profile; let Xcode manage it automatically.
- Release: Archive → Distribute → App Store Connect.

## Quick questions

1. Can you build an iOS app on Windows?
   - Not directly. Use a Mac, a cloud Mac or a macOS CI service.
2. App is rejected: "missing purpose string". Which file?
   - `Info.plist`, add the `NS...UsageDescription` key.
3. With CocoaPods, which file do you open in Xcode?
   - The `.xcworkspace`.
