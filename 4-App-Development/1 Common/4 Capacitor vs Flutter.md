# Capacitor vs Flutter

📌 Both let you write **one codebase** for Android and iOS (cross-platform). They work in very different ways.

## How each one draws the screen

```
 Capacitor                                  Flutter
 ─────────                                  ───────
 Your HTML / CSS / JS (React, Vue...)       Your Dart code (widgets)
          │                                          │
          ▼                                          ▼
 WebView (a browser without the address bar)  Flutter engine draws every pixel
 Android: System WebView (Chrome)           (Impeller / Skia renderer)
 iOS: WKWebView (Safari)                              │
          │                                          ▼
          ▼                                  Canvas on the screen
 Native plugins via a JS bridge
 (camera, storage, ads...)
```

- **Capacitor:** your app is a **website packed inside a native app**. Native features are reached through plugins (`Preferences.set(...)` calls Android/iOS code).
- **Flutter:** your app is **compiled Dart**. Flutter does not use the phone's buttons or a browser. It paints its own UI, like a game engine.

## Side by side

| | Capacitor | Flutter |
|---|---|---|
| Made by | Ionic | Google |
| Language | JavaScript / TypeScript | Dart |
| UI | HTML + CSS, any web framework (React, Vue, Angular, plain JS) | Flutter widgets (`Text`, `Row`, `Column`, `Container`) |
| Rendering | Phone's WebView | Own engine |
| Release code | JS running in the WebView | Compiled to native machine code (AOT) |
| Performance | Good for most apps; heavy animation depends on WebView | Smooth 60/120 fps animations, consistent |
| Looks the same on all phones? | Mostly (WebView versions differ a little) | ✅ Yes, Flutter draws everything |
| App size (minimum) | Small, the WebView is already on the phone | Bigger, ships the Flutter engine (a few MB extra) |
| Website from same code | ✅ It is already a website | 🟡 Flutter web works, but heavy and not great for SEO |
| Dev loop | Browser + hot reload, very fast | Hot reload on device, very fast |
| Native features | Plugins (`@capacitor/...`, community plugins) | Packages from pub.dev |
| Custom native code | Write a plugin in Kotlin/Java and Swift | Platform channels in Kotlin/Java and Swift |
| Learning curve if you know web | Very low | Medium (new language and widget model) |

## Same task in both

**Save a value:**

```ts
// Capacitor
import { Preferences } from '@capacitor/preferences';
await Preferences.set({ key: 'theme', value: 'dark' });
```

```dart
// Flutter
final prefs = await SharedPreferences.getInstance();
await prefs.setString('theme', 'dark');
```

**A button:**

```tsx
// Capacitor + React
<button className="save" onClick={saveNote}>Save</button>
```

```dart
// Flutter
ElevatedButton(onPressed: saveNote, child: const Text('Save'))
```

## Project folders

| Capacitor | Flutter |
|---|---|
| `src/` your web code | `lib/` your Dart code |
| `dist/` web build output | `build/` build output |
| `android/`, `ios/` native projects (generated, you can edit) | `android/`, `ios/` native projects |
| `capacitor.config.ts` | `pubspec.yaml` (dependencies, assets, version) |
| `package.json` | `pubspec.yaml` |

## Where React Native fits

| | Capacitor | React Native | Flutter |
|---|---|---|---|
| UI drawn by | WebView | Real native views (Android `View`, iOS `UIView`) | Own engine |
| Language | JS / TS | JS / TS | Dart |
| Web skills reused | HTML + CSS + JS | JS + React (no HTML/CSS) | None directly |

## When to pick which

**Pick Capacitor when:**
- You already know web (React, CSS) and want to ship fast.
- You want the same app as a website too.
- The UI is mostly screens, forms, lists, simple canvas games.

**Pick Flutter when:**
- You need very smooth, heavy animations everywhere.
- You want pixel-identical UI on every phone.
- You are fine learning Dart.

**Neither (use a game engine like Unity or Godot) when:**
- 3D, physics or a real-time action game.

## Key takeaways

- Capacitor = a web app in a WebView plus native plugins. Flutter = compiled Dart with its own rendering engine.
- Capacitor reuses web skills and gives a website for free. Flutter gives consistent, smooth UI.
- Storage, ads, analytics and store publishing work the same way for both (same Android and iOS underneath).
- The choice is mainly about your skills, animation needs and whether you want a website from the same code.

## Quick questions

1. Why is a Capacitor app usually smaller than a Flutter app?
   - It uses the WebView already on the phone; Flutter ships its own engine.
2. Does a Capacitor app run JS on the phone?
   - Yes, inside the WebView. Flutter release builds run compiled machine code.
3. Which one makes it easier to also publish a website?
   - Capacitor, because the app already is a website.
