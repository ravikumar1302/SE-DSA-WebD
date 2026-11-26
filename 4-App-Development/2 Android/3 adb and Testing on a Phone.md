# adb and Testing on a Phone

📌 **adb** (Android Debug Bridge) is a command line tool that talks to an Android phone from your PC: install apps, read logs, copy files, run commands.

## Setup

1. On the phone: Settings → About phone → tap **Build number 7 times** → Developer options unlocked.
2. Settings → Developer options → turn on **USB debugging**.
3. Connect with a USB cable, tap **Allow** on the phone.
4. On the PC:

```bash
adb devices
# List of devices attached
# R58N12ABCDE    device        ← good
# R58N12ABCDE    unauthorized  ← accept the popup on the phone
```

adb comes with Android Studio (Android SDK `platform-tools`).

### Wireless (Android 11+)

Developer options → **Wireless debugging** → Pair device with pairing code:

```bash
adb pair 192.168.1.20:37000      # enter the code shown on the phone
adb connect 192.168.1.20:41000
```

## Everyday commands

| Task | Command |
|---|---|
| List phones | `adb devices` |
| Install (replace if present) | `adb install -r app-debug.apk` |
| Uninstall (deletes app data) | `adb uninstall com.example.myapp` |
| Open the app | `adb shell monkey -p com.example.myapp 1` |
| Force stop | `adb shell am force-stop com.example.myapp` |
| Clear app data | `adb shell pm clear com.example.myapp` |
| Logs (all) | `adb logcat` |
| Logs of WebView / JS | `adb logcat \| grep -i chromium` |
| Logs of your app only | `adb logcat --pid=$(adb shell pidof com.example.myapp)` |
| Screenshot | `adb exec-out screencap -p > shot.png` |
| Screen recording | `adb shell screenrecord /sdcard/demo.mp4` then `adb pull /sdcard/demo.mp4` |
| Read app files (debug only) | `adb shell run-as com.example.myapp ls shared_prefs` |
| Android version | `adb shell getprop ro.build.version.release` |

## Testing the web app on the phone's browser

The dev server runs on your PC. `adb reverse` makes the phone's `localhost:5173` point to the PC's port 5173:

```bash
npm run dev                         # PC: dev server on 5173
adb reverse tcp:5173 tcp:5173       # link the port over USB
# phone: open Chrome at http://localhost:5173
```

Fast way to check touch, real screen size and performance without building the app.

## Debugging the WebView (Capacitor)

1. Run a **debug** build on the phone.
2. On the PC, open Chrome at `chrome://inspect`.
3. Your app appears under the phone. Click **inspect**.
4. You get normal Chrome DevTools: console, elements, network, performance.

📌 Works only for debug builds. Safari does the same for iOS (Develop menu).

## What to test, and on which build

| Check | Browser | Debug app | Release app |
|---|---|---|---|
| Layout, app logic | ✅ | ✅ | ✅ |
| Touch and gestures | Phone browser | ✅ | ✅ |
| Native plugins (storage, haptics, notifications) | ❌ | ✅ | ✅ |
| Test ads | Fake card | ✅ | ❌ |
| Real ads (look, never tap) | ❌ | ❌ | ✅ (register test device first) |
| R8 problems | ❌ | ❌ | ✅ |
| True performance | ❌ | 🟡 slower | ✅ |
| Install as users get it | ❌ | ❌ | ✅ (or internal test track) |

## A real phone test list

- First launch on a fresh install (`pm clear` first).
- Kill the app in the middle of a task (`force-stop`), reopen: data kept?
- Background for a while, come back: timers paused, video or music OK?
- Rotate / split screen / font size large / dark mode.
- No internet (airplane mode): app still works, no ad errors shown.
- Back button on every screen.
- Notification arrives, tapping it opens the right screen.
- Low end phone: smooth enough?

## Key takeaways

- Enable Developer options and USB debugging, check with `adb devices`.
- Main commands: `install -r`, `uninstall`, `logcat`, `force-stop`, `pm clear`, `reverse`.
- `chrome://inspect` gives DevTools for the WebView in debug builds.
- Some things (real ads, R8, real performance) only show in a release build: always test one before uploading.

## Quick questions

1. `adb devices` shows `unauthorized`. Fix?
   - Unlock the phone and accept the "Allow USB debugging" popup.
2. How do you open your PC's dev server on the phone over USB?
   - `adb reverse tcp:5173 tcp:5173`, then `localhost:5173` on the phone.
3. Why does `run-as` fail on the release build?
   - It only works for debuggable apps.
