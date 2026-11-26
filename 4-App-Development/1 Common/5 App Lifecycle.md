# App Lifecycle

📌 A phone app is not always "running". It is opened, sent to the background, brought back and sometimes killed by the OS without warning. The **lifecycle** is this set of states.

## The states

```
   tap icon
      │
      ▼
 ┌──────────┐   Home / switch app   ┌────────────┐   OS needs memory   ┌────────┐
 │ Active   │ ────────────────────► │ Background │ ──────────────────► │ Killed │
 │(on screen)│ ◄──────────────────── │ (paused)   │                     └────────┘
 └──────────┘    user comes back     └────────────┘                          │
      ▲                                                                       │
      └──────────────── tap icon again: starts fresh ────────────────────────┘
```

| State | What the user sees | Your code |
|---|---|---|
| **Active / foreground** | App on screen | Runs normally |
| **Background** | Another app or home screen | Paused: timers and JS may stop, no UI |
| **Killed** | App closed (by OS, swipe or force stop) | Nothing runs. RAM is gone, disk storage stays |

📌 The OS **does not tell you** before killing a background app. So save progress when the app goes to the background (and after every important change).

## Android Activity lifecycle (what is under the hood)

An Android screen is an **Activity**. Android calls these methods:

| Method | When |
|---|---|
| `onCreate` | Activity created (first launch or after being killed) |
| `onStart` | About to become visible |
| `onResume` | On screen and interactive |
| `onPause` | Losing focus (dialog over it, going away) |
| `onStop` | No longer visible (background) |
| `onDestroy` | Being destroyed |

You usually do not write these in Capacitor or Flutter. The framework turns them into simple events.

## Listening to it

**Capacitor** (`@capacitor/app`):

```ts
import { App } from '@capacitor/app';

App.addListener('appStateChange', ({ isActive }) => {
  if (isActive) {
    resumeMedia();
    refreshIfStale();     // new data, a new day, an expired session
  } else {
    pauseTimer();
    pauseMedia();
    saveNow();
  }
});
```

**Web** (also works in the WebView):

```ts
document.addEventListener('visibilitychange', () => {
  if (document.hidden) pauseTimer();
});
```

**Flutter:**

```dart
class _HomePageState extends State<HomePage> with WidgetsBindingObserver {
  @override
  void didChangeAppLifecycleState(AppLifecycleState state) {
    if (state == AppLifecycleState.paused) saveNow();
    if (state == AppLifecycleState.resumed) refreshIfStale();
  }
}
```

Flutter states: `resumed`, `inactive`, `hidden`, `paused`, `detached`.

## What to do on each change

| Going to background | Coming back |
|---|---|
| Pause timers: a workout, a quiz, a game level (do not count time while away) | Resume timers |
| Pause video, music and sounds | Resume them (if they were playing) |
| Save unsaved work (a draft, a form, the game state) | Check if the date changed (new daily item, streak) |
| Stop animations | Refresh anything time based (new data from the server, session expiry, lives refill in a game) |

## The Android Back button

- Android phones have a Back button or back gesture. iOS has no system Back button.
- Default in a Capacitor app: Back closes the app if there is no web history.
- Handle it yourself to close a dialog first, then go to the previous screen:

```ts
App.addListener('backButton', ({ canGoBack }) => {
  if (dialogOpen) closeDialog();
  else if (canGoBack) window.history.back();   // previous screen
  else App.exitApp();
});
```

📌 Users expect Back to close the top thing first (popup → screen → app). Never trap them.

## Screen rotation and config changes

- By default Android **recreates** the Activity when the phone rotates or the language changes.
- Capacitor apps keep the WebView alive (the manifest lists `configChanges`), so the page is not reloaded.
- Apps built for one layout (most games, some simple apps) lock orientation: `android:screenOrientation="portrait"`.

## Key takeaways

- States: active, background, killed. The OS can kill a background app silently.
- Save and pause on going to background; resume and check the date on coming back.
- Capacitor: `appStateChange` and `backButton` from `@capacitor/app`. Flutter: `WidgetsBindingObserver`.
- Handle Android Back so it closes popups first, then screens, then the app.

## Quick questions

1. Why save on background and not on "app close"?
   - A killed app gets no close event. Background is the last safe moment.
2. A timed quiz or game level: the user leaves for 10 minutes. What should happen to the timer?
   - Pause it on background, resume on coming back.
3. What should Back do when a popup is open?
   - Close the popup only.
