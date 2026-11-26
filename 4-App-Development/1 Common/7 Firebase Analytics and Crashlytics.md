# Firebase Analytics and Crashlytics

📌 **Firebase** is Google's set of backend tools for apps. Two free ones almost every app uses:

| Tool | Answers |
|---|---|
| **Google Analytics for Firebase** | What do users do? How many use it daily? Where do they quit? |
| **Crashlytics** | Where does the app crash, on which phones, how often? |

## Setup in one picture

```
 Firebase Console
   └── Project "My App"
         ├── Android app  (package: com.example.myapp) ──► google-services.json
         └── iOS app      (bundle id: com.example.myapp) ──► GoogleService-Info.plist
                                                                       │
                     put in android/app/  and  ios/App/App/  ◄──────────┘
```

Steps (Android):
1. Create a Firebase project.
2. Add an Android app with the **package name** (`applicationId`). It must match exactly.
3. Download `google-services.json` into `android/app/`.
4. Add the Gradle plugins:

```gradle
// android/build.gradle
classpath 'com.google.gms:google-services:4.4.x'
classpath 'com.google.firebase:firebase-crashlytics-gradle:3.0.x'

// android/app/build.gradle
apply plugin: 'com.google.gms.google-services'
apply plugin: 'com.google.firebase.crashlytics'
```

5. Install the plugin for your framework:
   - Capacitor: `@capacitor-firebase/analytics`, `@capacitor-firebase/crashlytics`
   - Flutter: `firebase_core`, `firebase_analytics`, `firebase_crashlytics`

📌 `google-services.json` tells the app **which Firebase project** to send data to. It is not a password, but many developers keep it out of public repos.

## Analytics

### Events

Everything is an **event** with optional **parameters**.

| Type | Examples | Who sends it |
|---|---|---|
| Automatic | `first_open`, `session_start`, `app_update`, `screen_view` | Firebase SDK by itself |
| Recommended | `sign_up`, `tutorial_complete`, `purchase` (any app); `level_end` (games) | You, using Google's names |
| Custom | `note_created`, `reminder_set`, `daily_done` | You, your own names |

```ts
await FirebaseAnalytics.logEvent({
  name: 'note_created',
  params: { source: 'home_button', has_image: false },
});
```

Rules:
- Event names: letters, numbers, underscores; start with a letter; max 40 characters 🔄.
- Up to 500 distinct event names per app 🔄.
- **Never send personal data** (names, emails, exact IDs) in events.

### Where to see it

| View | Delay | Use |
|---|---|---|
| **DebugView** | Seconds | Testing your events from a debug build |
| **Realtime** | Minutes | "Is anyone using it now?" |
| **Reports / Dashboard** | Up to 24 hours | Daily users, retention, events, countries |

Turn on DebugView for Android:

```bash
adb shell setprop debug.firebase.analytics.app com.example.myapp
```

### Useful numbers

| Metric | Meaning |
|---|---|
| **DAU / MAU** | Daily / monthly active users |
| **Retention (D1, D7, D30)** | % of new users who come back after 1, 7, 30 days |
| **Funnel** | % who go from step 1 to step 2 to step 3 (e.g. open → sign up → first purchase, or level 1 → 5 → 10 in a game) |
| **Engagement time** | Average time in app |

## Crashlytics

### What it catches

| Kind | Example | How |
|---|---|---|
| **Fatal crash** (native) | Java/Kotlin exception, app closes | Automatic |
| **ANR** | App frozen for 5+ seconds (Android) | Shown in Play Console vitals |
| **Non-fatal** | A JS error you caught, app keeps running | You send it with `recordException` |

```ts
window.addEventListener('error', (e) => {
  FirebaseCrashlytics.recordException({ message: e.message });
});
```

📌 In Capacitor, most bugs are **JS errors inside the WebView**. They do not crash the app, so Crashlytics only sees them if you report them as non-fatal.

### How a crash report travels

```
 app crashes ──► report saved on the phone ──► next app launch ──► sent to Firebase
```

- A crash report is sent on the **next launch**, not at the moment of the crash.
- With R8 code shrinking on, upload the **mapping file** so stack traces show real names (the Crashlytics Gradle plugin does this).

### Test it

```ts
await FirebaseCrashlytics.crash({ message: 'Test crash' });
// open the app again, wait a few minutes, check the Crashlytics dashboard
```

## Consent mode

📌 In the EU/UK (and some US states) you need the user's consent before collecting data for ads and analytics. Consent mode tells Firebase what it may do.

| Consent type | Controls |
|---|---|
| `analytics_storage` | Analytics cookies / identifiers |
| `ad_storage` | Ad cookies / identifiers |
| `ad_user_data` | Sending user data to Google for ads |
| `ad_personalization` | Personalised ads |

Common approach:
1. Start with everything **denied** (set in the manifest, applies before any code runs).
2. Show the consent form (see [8 Privacy and Consent](8%20Privacy%20and%20Consent.md)).
3. Set each type to granted or denied from the answer.

```xml
<meta-data android:name="google_analytics_default_allow_analytics_storage" android:value="false" />
<meta-data android:name="google_analytics_default_allow_ad_storage" android:value="false" />
```

Denied does not mean nothing is sent. Firebase sends limited, cookieless data and models the rest.

## Key takeaways

- One Firebase project, one app entry per platform, matched by package name / bundle id.
- `google-services.json` + Gradle plugin connect the Android app to the project.
- Analytics = events with parameters. Use DebugView to test, reports update within 24 hours.
- Crashlytics catches native crashes automatically; report JS errors yourself as non-fatal. Reports arrive on next launch.
- Use consent mode: start denied, update from the user's answer.

## Quick questions

1. You see no events in reports an hour after testing. Is it broken?
   - Not necessarily. Reports can take 24 hours. Use DebugView to check instantly.
2. A JS error happens in a Capacitor app. Does Crashlytics show it?
   - Only if you catch it and call `recordException`.
3. Why must the package name match in Firebase?
   - `google-services.json` is tied to it; a mismatch makes the Gradle build fail.
