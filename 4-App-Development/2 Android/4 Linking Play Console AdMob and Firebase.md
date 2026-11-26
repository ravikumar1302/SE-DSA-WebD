# Linking Play Console, AdMob and Firebase

📌 Play Console, AdMob and Firebase are separate Google products. **Linking** them lets data flow between them, so you see ads, users and crashes together.

## The shared key: the package name

```
                    com.example.myapp
                              │
       ┌──────────────────────┼──────────────────────┐
       ▼                      ▼                      ▼
 Play Console app        AdMob app             Firebase Android app
 (store listing,        (App ID, ad units)     (google-services.json,
  releases, reviews)                            Analytics, Crashlytics)
```

Everything is matched by the **package name** (`applicationId`). If it differs in one place, the link cannot be made.

## What each link gives you

| Link | Where to set it up | What you get |
|---|---|---|
| **AdMob ↔ Play Store** | AdMob → Apps → App settings → "Link to app store" (after the app is live) | AdMob knows the real store listing; needed for `app-ads.txt` verification and app review in AdMob |
| **AdMob ↔ Firebase** | AdMob → App settings → Link to Firebase | User metrics (retention, sessions) inside AdMob; ad revenue events in Analytics |
| **Firebase ↔ Google Play** | Firebase → Project settings → Integrations → Google Play | Play data in Firebase (in-app purchase revenue, crash info in Play vitals linked) |
| **Firebase ↔ AdMob** (same as above, from the other side) | Firebase → Integrations → AdMob | Ad revenue in Analytics |
| **Google Analytics** | Part of Firebase (a GA4 property per Firebase project) | Event reports, audiences |

## Order to do it in

```
 1. Choose package name (never change it)
 2. Firebase project + Android app + google-services.json   → Analytics, Crashlytics work
 3. AdMob app + ad units (App ID in manifest)               → ads work (test units first)
 4. Link AdMob ↔ Firebase                                    → revenue + user data together
 5. Publish on Play (at least to a test track, then production)
 6. Link AdMob ↔ Play listing, add app-ads.txt              → AdMob verified
 7. Link Firebase ↔ Google Play                             → Play data in Firebase
```

📌 AdMob can only link to the store listing once the app is **public on Play**. Before that, ads still work in the app; serving may be limited until the app is reviewed in AdMob.

## SHA certificate fingerprints

Firebase asks for SHA-1 / SHA-256 fingerprints when you add an Android app. Are they needed?

| Feature | Needs SHA fingerprints? |
|---|---|
| Analytics, Crashlytics | ❌ |
| Google Sign-In, Firebase Auth with phone | ✅ |
| Play Integrity / App Check | ✅ |

If needed, add **all** of them:

| Fingerprint | Where to get it |
|---|---|
| Debug key | `./gradlew signingReport` |
| Upload key | `keytool -list -v -keystore upload.jks` |
| **App signing key** (what users have) | Play Console → Test and release → App integrity |

📌 A very common bug: Google Sign-In works in debug but fails from Play, because only the debug SHA was added, not the Play **app signing** SHA.

## Where to look for what

| Question | Look in |
|---|---|
| How much did ads earn today? | AdMob |
| How many users open it daily? D1 / D7 retention? | Firebase Analytics |
| Which crash affects most users? | Firebase Crashlytics (details), Play Console → Android vitals (rates) |
| Is my crash rate above Google's threshold? | Play Console → Android vitals |
| What do reviews say? | Play Console → Ratings and reviews |
| How many installs and uninstalls? | Play Console → Statistics |

## Accounts and access

- One Google account can own all three, or you can invite others.
- Play Console: Users and permissions.
- Firebase: Project settings → Users and permissions.
- AdMob: Settings → Access and authorisation.
- Give team members the least access they need (for example "view reports" only).

## Key takeaways

- The package name is the key that connects Play Console, AdMob and Firebase.
- Link AdMob ↔ Firebase for user and revenue data together; AdMob ↔ Play once the app is live.
- SHA fingerprints are only needed for sign-in, App Check and similar; add the Play app signing SHA too.
- AdMob = money, Firebase = users and crashes, Play Console = store, installs and vitals.

## Quick questions

1. Why can't AdMob find my app in the store?
   - It is not public yet, or the package name differs.
2. Analytics works without adding any SHA fingerprint. Is that a problem?
   - No. Analytics and Crashlytics do not need it.
3. Google Sign-In works in debug, fails from Play. Likely cause?
   - The Play app signing key SHA is missing in Firebase.
