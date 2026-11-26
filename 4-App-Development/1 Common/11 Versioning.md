# Versioning

📌 Every app release has **two** version values: one for the store (a number that only goes up) and one for people (like `1.2.0`).

## The two values

| | For the store | For people |
|---|---|---|
| Android name | `versionCode` | `versionName` |
| iOS name | Build number (`CFBundleVersion`) | Version (`CFBundleShortVersionString`) |
| Type | Whole number: 1, 2, 3 ... | Text: `1.0.0`, `1.2.3` |
| Shown to users | ❌ | ✅ in store and app info |
| Must go up every upload | ✅ | Not enforced, but you should |

```gradle
// android/app/build.gradle
defaultConfig {
    versionCode 7
    versionName "2.2.1"
}
```

```yaml
# Flutter pubspec.yaml:  versionName + versionCode
version: 2.2.1+7
```

## Rules

- **`versionCode` must be higher** than every code already uploaded to Play, on any track.
- A code **can never be reused**, even if that release was deleted or never published.
- Users **cannot downgrade** through the store; an install with a lower code than the one on the phone fails.
- Max `versionCode` on Play: 2100000000.

📌 Uploading a build with an old `versionCode` gives: "Version code 7 has already been used. Try another version code."

## Semantic versioning for `versionName`

```
 MAJOR . MINOR . PATCH
   2   .   2   .   1
```

| Part | Raise when | Example |
|---|---|---|
| MAJOR | Big change, new look, save format change | 1.4.0 → 2.0.0 |
| MINOR | New feature | 2.1.0 → 2.2.0 (added dark mode) |
| PATCH | Bug fix only | 2.2.0 → 2.2.1 |

## Checklist for each release

| Where | What |
|---|---|
| `build.gradle` | `versionCode` + 1, new `versionName` |
| iOS project (Xcode → General) | Build + 1, new Version |
| App code (if it shows the version in Settings) | Same version text |
| Changelog / release notes | What changed, in user language |

📌 Keep all of these in one place or one script, so they never get out of sync.

## A simple scheme

| Release | `versionName` | `versionCode` |
|---|---|---|
| First release | 1.0.0 | 1 |
| Bug fix | 1.0.1 | 2 |
| New feature | 1.1.0 | 3 |
| Test build that failed review | 1.1.1 | 4 |
| Fixed and shipped | 1.1.1 | 5 |

The code goes up by 1 for **every upload**, even test uploads.

## Key takeaways

- Two values: `versionCode` (store, integer, always up) and `versionName` (people, `x.y.z`).
- A `versionCode` is used once, forever. No downgrades.
- iOS has the same pair: build number and version.
- Raise them in every place before each upload.

## Quick questions

1. Can two uploads have `versionName` 1.2.0?
   - Yes, if their `versionCode` differs. The code must be unique.
2. You deleted a draft release with code 9. Can you reuse 9?
   - No. Use 10.
3. Flutter `version: 3.0.0+15`: which is the code?
   - `15`.
