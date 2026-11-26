# Storage and Save Data

📌 How a mobile app remembers things (settings, the user's own data, progress) and what happens to that data when the app is closed, updated, uninstalled or moved to a new phone through Google Play. The ideas are the same for a to-do app, a learning app or a game.

Examples use Capacitor (TypeScript). Flutter does the same thing in Dart (section 9).

---

## 1. Three places data can live

| Place | What lives there | Survives closing the app? | Survives uninstall? |
|---|---|---|---|
| **RAM** (memory of the running app) | UI state, the current screen, text being typed, timers, loaded content | ❌ No. Gone when the process ends | ❌ |
| **App's private storage on disk** | Saved data (settings, user data, progress) | ✅ Yes | ❌ No, deleted with the app |
| **Cloud backup** (Android Auto Backup to the user's Google Drive) | A copy of the app's private storage | ✅ | 🟡 Restored only if a backup exists when the app is installed again |

Rule to remember: **anything only in RAM is lost the moment the OS kills the app.** So data should be written to disk after every important change (a task added, a setting changed, a step finished), not "when the app closes". There is no reliable "app is closing" moment on a phone.

```
 User taps  ──►  UI state (RAM)  ──►  update data  ──►  save JSON  ──►  disk
                                                                   (Preferences)
                                                                        │
                                                 about once a day ──►  Google Drive
                                                                   (Auto Backup)
```

---

## 2. Which storage for which data

| Data | Good choice | Capacitor | Flutter |
|---|---|---|---|
| Settings and small app state (a few KB) | **Key-value storage** | `@capacitor/preferences` | `shared_preferences` |
| Many records (notes, tasks, offline lists, history) | **Database** (SQLite) | `@capacitor-community/sqlite` | `sqflite`, `drift` |
| Images, downloads, exports | **Files** in the app folder | `@capacitor/filesystem` | `path_provider` + `dart:io` |
| Login tokens, passwords | **Secure storage** (iOS Keychain, Android Keystore) | A secure storage plugin | `flutter_secure_storage` |
| Data shared between users or devices | **Server** (your own API, Firebase) | HTTP or Firebase SDK | HTTP or Firebase SDK |

📌 This note focuses on **key-value storage**, because almost every app has settings and some small state. The rules about closing, updating and uninstalling (sections 6 to 8) apply to all on-device storage.

---

## 3. Where key-value data is stored

A simple and common design: **one data document** under **one key** (for example `app.data`), stored as JSON text.

| Running as | Storage | Real location |
|---|---|---|
| Android app | Capacitor **Preferences** plugin | Android `SharedPreferences`: an XML file in the app's private folder, `/data/data/<applicationId>/shared_prefs/CapacitorStorage.xml` |
| iOS app | Capacitor **Preferences** plugin | iOS `UserDefaults` |
| Website (same code in a browser) | Browser `localStorage` | The browser's storage for that site |

```ts
import { Capacitor } from '@capacitor/core';
import { Preferences } from '@capacitor/preferences';

interface KeyValueBackend {
  get(key: string): Promise<string | null>;
  set(key: string, value: string): Promise<void>;
}

const nativeBackend: KeyValueBackend = {
  async get(key) { return (await Preferences.get({ key })).value; },
  async set(key, value) { await Preferences.set({ key, value }); },
};

const webBackend: KeyValueBackend = {
  async get(key) { return localStorage.getItem(key); },
  async set(key, value) { localStorage.setItem(key, value); },
};

const backend = Capacitor.isNativePlatform() ? nativeBackend : webBackend;
```

The rest of the app only calls `load()` and `save()`. This is the **adapter** pattern: same interface, different backend per platform (and an in-memory one for tests).

### Why not just use `localStorage` inside the app too?

A Capacitor app is a web page running inside a **WebView**, so `localStorage` does work there. It is still the wrong place for important data:

- The OS can clear web storage (iOS does this when the phone is low on space). Capacitor's docs warn about this.
- Web storage belongs to the WebView and is treated like browser data, not the app's own data.
- `SharedPreferences` / `UserDefaults` are native app storage: never evicted, and Android Auto Backup includes `SharedPreferences` by default.

Preferences is meant for **small** data (settings, a document of a few KB). For large data (thousands of records, images) use a database or files (section 2).

---

## 4. What is inside the saved data

```ts
type AppData = {
  version: 1;
  settings: { theme: 'light' | 'dark' | 'system'; sound: boolean; reminders: boolean };
  onboardingDone: boolean;            // show the welcome screens only once
  favourites: string[];               // ids of items the user starred
  points: number;                     // rewards earned (XP in a learning app, coins in a game)
  progress: {
    next: number;                     // next lesson or level. 12 means 1 to 11 are done
    dailyDone: string[];              // dates of finished daily items: ["2026-11-25", "2026-11-26"]
    weeklyDone: string[];             // finished weekly challenges: ["W2026-11-23"]
  };
  draft: Draft | null;                // unfinished work, so "Continue" works
};
```

Not every app needs every field. What different apps keep:

| App | Settings | User's own data | Progress | Unfinished work |
|---|---|---|---|---|
| To-do or notes | Theme, sort order | Tasks or notes (in a database if many) | Streak of days with a task done | A half-typed note |
| Learning | Daily goal, reminder time | Saved words, bookmarks | Lessons done, daily practice, streak | A half-finished quiz |
| Fitness | Units (kg or lb) | Workout history | Program day, weekly challenge | A paused workout |
| Shopping | Language, currency | Wishlist, recent searches | Onboarding done | Cart (often also on the server) |
| Game | Sound, vibration | Coins, unlocked items | Levels done, daily puzzle, streak | A half-finished level |

📌 Progress with "main path vs daily vs weekly" (lessons, levels, challenges) has its own note: [2 Progress Daily and Weekly Content](2%20Progress%20Daily%20and%20Weekly%20Content.md). It explains why a daily item does not count in "lessons done" or "levels done".

### Key insight: store what the user did, not the app's content

The app's **content** (lessons, levels, articles, product lists) is usually **not** in the saved data. It ships inside the app as data files, comes from a server or is generated in code. The saved data only remembers what **this user** did with it: "finished lesson 11", "starred article 42", "done 2026-11-26".

This keeps the saved data small, and lets an app update improve the content without touching anyone's progress.

### Drafts and a fingerprint

Unfinished work (a half-finished quiz, form or level) can be saved with a **fingerprint** (a short hash) of the content it belongs to. On Continue, if an app update changed that content, the fingerprint no longer matches, so the draft is discarded and a fresh start is shown. Without this, an update could replay old answers onto different questions and break the screen.

---

## 5. Writing the data safely

| Rule | Why |
|---|---|
| Write **after every change** | The OS can kill the app at any time without warning |
| Put writes in a **queue** | Two quick changes reach the disk in order; an older write never overwrites a newer one |
| A **failed write must not crash** the app | The next change writes the whole document again |
| A **failed or broken read gives defaults** | Corrupt data must not cause a blank screen on every launch |
| **Validate every field** when loading | A damaged or missing field gets its default, the rest is kept |
| Keep a **`version` field** | A future update can recognise an old data shape and convert it (migration) |

```ts
let queue = Promise.resolve();

function writeData(data: AppData): Promise<void> {
  const text = JSON.stringify(data);
  queue = queue.then(() => backend.set('app.data', text)).catch(() => undefined);
  return queue;
}

async function loadData(): Promise<AppData> {
  const raw = await backend.get('app.data').catch(() => null);
  try { return parseData(raw ? JSON.parse(raw) : null); }   // checks each field
  catch { return defaultData(); }
}
```

Writing the whole document each time (not only the changed field) is fine when it is a few KB, and much simpler.

**Migration example:** version 1 had `darkMode: true | false`. Version 2 has `theme: 'light' | 'dark' | 'system'`. When loading old data, convert `darkMode: true` into `theme: 'dark'`, so users who update keep their choice.

---

## 6. What happens when the app is closed

| What the user does | What happens to the app | Data on disk | What is lost |
|---|---|---|---|
| Presses Home or switches app | App goes to the **background**, process usually stays alive | ✅ Kept | Nothing |
| Comes back later, but the OS killed it to free memory | App starts again from scratch | ✅ Kept | The screen they were on (unfinished work comes back only if it was saved as a draft) |
| Swipes the app away from Recents | Process ends | ✅ Kept | RAM only |
| Force stop in Settings | Process ends | ✅ Kept | RAM only |
| Phone restarts or battery dies | Everything ends | ✅ Kept | At most the last change, if it was being written at that instant |

Android writes `SharedPreferences` through a backup copy of the old file, so a cut-off write usually leaves the previous version. And if the text is damaged anyway, safe loading (section 5) falls back to defaults instead of crashing.

---

## 7. Google Play installs, updates and new phones

| Event | Data |
|---|---|
| **Update** from Google Play | ✅ Kept. An update replaces the code, not the app's data, as long as the `applicationId` and signing key are the same |
| **Uninstall** | ❌ Deleted with the app's private folder |
| **Reinstall** later | 🟡 Comes back only if Auto Backup had made a backup (section 8) |
| Settings → Storage → **Clear cache** | ✅ Kept (only the cache folder is cleared) |
| Settings → Storage → **Clear storage / Clear data** | ❌ Deleted. Same as a fresh install |
| **New phone**, same Google account | 🟡 Restored from the Google Drive backup or a phone-to-phone transfer during setup |
| Change the **`applicationId`** in a new version | ❌ Play treats it as a **different app**. Users' data stays with the old one. Never change it after the first release |
| Install a **release** APK over a **debug** build | ❌ Android refuses (different signing key). Uninstalling the debug build first deletes its data |

📌 If the user signs in and the data lives on your **server**, none of this matters as much: the app downloads it again after a reinstall or on a new phone. On-device data is only as safe as the phone.

More in [Debug vs Release Builds](../2%20Android/2%20Debug%20vs%20Release%20Builds.md): debug and release builds are signed with different keys, and Android only allows an update signed by the same key.

---

## 8. Android Auto Backup

In `AndroidManifest.xml`:

```xml
<application android:allowBackup="true" ...>
```

| Point | Detail |
|---|---|
| What it is | Android copies the app's private data (including `SharedPreferences` and databases) to the user's Google Drive |
| Size limit 🔄 | 25 MB per app |
| How often | About once a day when the phone is idle and on Wi-Fi. Only if the user has backup turned on |
| When it restores | When the app is installed (from Play, during new phone setup or with `adb`), before the first launch |
| Default | `allowBackup` is `true` if not set, so it is on unless turned off on purpose |
| Fine control | `dataExtractionRules` (Android 12 and newer) and `fullBackupContent` (Android 11 and older) list what to include or exclude |
| Cost | Free, no code, does not count against the user's Drive quota |

📌 Exclude things that must not move to another phone, such as login tokens or a device id, using the rules above.

Auto Backup is **not** a cloud sync: it runs about once a day, it cannot keep two phones in sync and the user cannot choose a version. Real cloud save and sync options are in [13 In-App Purchases and Cloud Save](13%20In-App%20Purchases%20and%20Cloud%20Save.md).

**Reset or delete data:** if the app has a "Reset" or "Delete my data" option, the next Auto Backup picks up the fresh state, so an old backup does not bring the data back on a new phone after that.

---

## 9. Same idea in Flutter

Flutter apps usually use the `shared_preferences` package:

```dart
final prefs = await SharedPreferences.getInstance();
await prefs.setString('app.data', jsonEncode(data.toJson()));
final raw = prefs.getString('app.data');
```

| | Capacitor | Flutter |
|---|---|---|
| Package | `@capacitor/preferences` | `shared_preferences` |
| Android storage | `SharedPreferences` | `SharedPreferences` |
| iOS storage | `UserDefaults` | `UserDefaults` (`NSUserDefaults`) |
| Language | TypeScript / JavaScript | Dart |

The **storage on the phone is the same**; only the language that writes it changes. Sections 6 to 8 apply to both.

---

## 10. Try it with adb

These work on a **debug** build only (`run-as` needs a debuggable app, one more debug vs release difference). Replace `com.example.myapp` with your app's id.

```bash
# Read the saved data directly from the phone
adb shell run-as com.example.myapp cat shared_prefs/CapacitorStorage.xml

# Kill the app the hard way, then open it again: data should still be there
adb shell am force-stop com.example.myapp

# Wipe all app data, same as "Clear storage"
adb shell pm clear com.example.myapp

# Ask Android to make an Auto Backup now
adb shell bmgr backupnow com.example.myapp
```

Restore test: change some settings or add some data, run `bmgr backupnow`, uninstall, install again, open: the data should be back.

---

## 11. Quick revision

- Pick storage by data type: key-value for settings and small state, a database for many records, files for media, secure storage for tokens, a server for shared data.
- Key-value: one document, one key, JSON text. Preferences in the app, `localStorage` only on the website.
- Preferences = `SharedPreferences` on Android, `UserDefaults` on iOS. Native storage, not evicted, included in Auto Backup.
- Store **what the user did**, not the app's content. Content ships with the app or comes from a server.
- Save after **every change**, through a queue; bad reads give defaults; validate every field; a fingerprint protects drafts across updates.
- Close, kill, restart, update: data kept. Uninstall, Clear storage, new `applicationId`: data gone. Reinstall or new phone: back only through Auto Backup or your server.

## Questions

1. Why is "save when the app closes" not a safe design on Android?
   - There is no guaranteed callback before the OS kills a background app. Save after every change instead.
2. A notes app has 5,000 notes. Should they go in Preferences?
   - No. Preferences is for small data. Use SQLite (or files), and keep only settings in Preferences.
3. An update changes the questions of quiz 42. A user had it half finished. What happens on Continue?
   - The saved fingerprint does not match the new content, so the draft is discarded and a fresh quiz starts.
4. Why does a release APK fail to install over a debug build?
   - They are signed with different keys. Android only accepts an update with the same signature. Uninstalling first deletes the data.
5. Auto Backup vs cloud sync?
   - Auto Backup is a once-a-day, one-way copy restored on install. Cloud sync works on demand across devices and handles conflicts.
6. Where should a login token be stored?
   - In secure storage (Keychain or Keystore), not in Preferences or `localStorage`. Also exclude it from Auto Backup.

## Resources

- Capacitor Preferences: https://capacitorjs.com/docs/apis/preferences
- Android data storage overview: https://developer.android.com/training/data-storage
- Android Auto Backup: https://developer.android.com/identity/data/autobackup
- Android SharedPreferences: https://developer.android.com/training/data-storage/shared-preferences
- Flutter shared_preferences: https://pub.dev/packages/shared_preferences
