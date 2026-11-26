# Common - Introduction

## What is it

Ideas that apply to both Android and iOS: how an app stores data, how app logic and content work, how a code change reaches the phone, Capacitor vs Flutter, ads, analytics and privacy.

## Why it matters

Cross-platform tools (Capacitor, Flutter) share one codebase across Android and iOS, so most concepts are shared. Only the build, signing and store steps differ per platform (see [2 Android](../2%20Android/0%20Intro.md) and [3 iOS](../3%20iOS/0%20Intro.md)).

## Topics

| # | Note | Covers |
|---|---|---|
| 1 | [Storage and Save Data](1%20Storage%20and%20Save%20Data.md) | RAM vs disk vs cloud, which storage for which data, Preferences, app close, update, uninstall, Auto Backup |
| 2 | [Progress Daily and Weekly Content](2%20Progress%20Daily%20and%20Weekly%20Content.md) | Main path vs daily vs weekly items, why dailies do not count as lessons or levels done, item ids, content from the date or a server |
| 3 | [How a UI Change Reaches the Phone](3%20How%20a%20UI%20Change%20Reaches%20the%20Phone.md) | Build, `cap sync`, Gradle, install, live reload, Flutter hot reload, manual vs automatic (CI/CD) releases |
| 4 | [Capacitor vs Flutter](4%20Capacitor%20vs%20Flutter.md) | WebView vs own engine, comparison, when to pick which |
| 5 | [App Lifecycle](5%20App%20Lifecycle.md) | Active, background, killed; pause and resume; Back button |
| 6 | [Ads with AdMob](6%20Ads%20with%20AdMob.md) | App ID vs unit IDs, each ad format in detail, test vs real, pacing, other ad networks and mediation, `app-ads.txt` |
| 7 | [Firebase Analytics and Crashlytics](7%20Firebase%20Analytics%20and%20Crashlytics.md) | `google-services.json`, events, crash reports, consent mode |
| 8 | [Privacy and Consent](8%20Privacy%20and%20Consent.md) | UMP consent form, privacy policy, Data safety, Advertising ID |
| 9 | [Notifications](9%20Notifications.md) | Local vs push, permission, exact vs inexact alarms |
| 10 | [Icons Splash and Store Graphics](10%20Icons%20Splash%20and%20Store%20Graphics.md) | Adaptive icons, densities, splash, store image sizes |
| 11 | [Versioning](11%20Versioning.md) | `versionCode` vs `versionName`, semantic versioning |
| 12 | [Ratings and In-App Review](12%20Ratings%20and%20In-App%20Review.md) | In-app review API, when to ask, rules |
| 13 | [In-App Purchases and Cloud Save](13%20In-App%20Purchases%20and%20Cloud%20Save.md) | Product types, billing, restore, cloud save options and conflicts |

## Practice and commands

- [Practice](Practice.md): scenarios to test yourself on this folder
- [Commands Cheatsheet](../Commands%20Cheatsheet.md): every command in one place

## Facts that change over time

🔄 marks numbers and rules that Google and Apple change from time to time: fees, tester rules, review times and limits. They reflect the rules as of late 2026 and may have changed since. Before a real release, confirm them on the official page.

## Resources

- Capacitor docs: https://capacitorjs.com/docs
- Flutter docs: https://docs.flutter.dev
- AdMob help: https://support.google.com/admob
- Firebase docs: https://firebase.google.com/docs
