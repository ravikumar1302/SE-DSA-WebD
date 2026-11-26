# iOS vs Android Differences

📌 With Capacitor or Flutter most code is shared, but some behaviour and rules are different on iOS. This note lists the ones that matter most.

## Quick comparison

| Topic | Android | iOS |
|---|---|---|
| Key-value storage | `SharedPreferences` | `UserDefaults` |
| WebView | Android System WebView (Chrome based, updates from Play) | WKWebView (Safari engine, updates with iOS) |
| Web storage (`localStorage`) in the app | Kept | Can be **cleared by iOS** when space is low |
| Backup | Auto Backup to Google Drive | iCloud / device backup includes app data |
| Back navigation | System Back button / gesture | No Back button; swipe from left edge or your own back button |
| Notification permission | Needed from Android 13 | Always needed |
| Ad tracking permission | No prompt (Advertising ID) | **ATT prompt** required for tracking |
| Install outside the store | Possible (APK) | Not for normal users (TestFlight or store) |
| Safe areas (notch, home bar) | Status bar, cutouts, gesture bar | Notch / Dynamic Island, home indicator |
| Purchases | Play Billing | StoreKit, "Restore purchases" required |
| Review | Mostly automated, hours to days | Human review, usually about a day, stricter |

## Storage

- Use **Capacitor Preferences** (`UserDefaults` on iOS), not `localStorage`, for anything important.
- `UserDefaults` is included in iCloud / device backups, so a new iPhone restored from backup keeps progress.
- For bigger data use files or SQLite; same as Android.

## App Tracking Transparency (ATT)

📌 Since iOS 14.5 an app must **ask permission** before tracking users across other companies' apps and websites (for example, personalised ads using the IDFA, the iOS advertising ID).

```
 ┌────────────────────────────────────────────┐
 │ Allow "My App" to track your activity      │
 │ across other companies' apps and websites? │
 │                                            │
 │ (your text from NSUserTrackingUsageDescription)
 │                                            │
 │   [ Ask App Not to Track ]   [ Allow ]     │
 └────────────────────────────────────────────┘
```

| Point | Detail |
|---|---|
| Info.plist key | `NSUserTrackingUsageDescription`: why you ask ("Used to show ads that are more relevant to you") |
| When | After the consent form (UMP), before loading ads |
| If denied | Ads still show, but not personalised (usually lower earnings) |
| Shown | Once. Later the user can change it only in iOS Settings |
| Measuring installs without tracking | **SKAdNetwork** (list ad networks in `SKAdNetworkItems`) |

📌 Google's UMP consent form can show an explainer and then trigger the ATT prompt for you.

## Privacy manifest

- `PrivacyInfo.xcprivacy`: a file that lists the data your app and its SDKs collect, and "required reason" APIs they use (like `UserDefaults`, file timestamps).
- Apple asks for it on upload. Up-to-date SDKs (Firebase, AdMob, Capacitor) include their own.
- Your App Store "App Privacy" labels must match.

## Layout: safe areas

- iPhones have a notch or Dynamic Island at the top and a home indicator at the bottom.
- In a Capacitor app use CSS safe area values:

```css
.top-bar    { padding-top: env(safe-area-inset-top); }
.bottom-bar { padding-bottom: env(safe-area-inset-bottom); }
```

- Also needed in `index.html`: `<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">`.
- Flutter: wrap screens in `SafeArea`.

## Navigation and gestures

- No Back button: every screen needs a visible way back (a back arrow or close button).
- Swipe from the left edge often means "back"; avoid putting your own swipe gestures there (carousels, drawing, game controls).
- Android's `backButton` listener simply never fires on iOS.

## Icons, splash and look

| | Android | iOS |
|---|---|---|
| App icon | Adaptive, two layers, many shapes | One 1024 px image, iOS rounds corners, no transparency |
| Splash | Android 12+ system splash (icon on colour) | `LaunchScreen.storyboard` |
| Haptics | Vibration patterns vary by phone | Taptic Engine, very consistent |
| Fonts | Roboto default | San Francisco default |

## Testing differences

| | Android | iOS |
|---|---|---|
| Share a test build quickly | Send an APK or internal track | TestFlight only |
| Simulator / emulator | Android Emulator | Xcode Simulator (no real camera, no push on older versions) |
| Debug the WebView | `chrome://inspect` | Safari → Develop → your device |

## Key takeaways

- Storage: `UserDefaults` on iOS; never rely on `localStorage` there.
- Tracking for personalised ads needs the ATT prompt and a usage string.
- Ship a privacy manifest (mostly from SDKs) and matching App Privacy labels.
- Handle safe areas and give every screen a visible back control.
- iOS review is stricter, test builds go through TestFlight.

## Quick questions

1. Why can saving progress in `localStorage` be risky on iOS?
   - iOS can clear WKWebView storage when the phone is low on space.
2. User taps "Ask App Not to Track". Can you still show ads?
   - Yes, non-personalised ads.
3. Content is hidden behind the notch in a Capacitor app. Fix?
   - `viewport-fit=cover` and `env(safe-area-inset-top)` padding.
