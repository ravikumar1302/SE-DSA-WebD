# Notifications

📌 A notification is a message shown outside your app (status bar, lock screen). Used for things like "Time for today's practice" or "Your order has shipped".

## Local vs push

| | Local notification | Push notification |
|---|---|---|
| Who creates it | The app itself, on the phone | Your server, through Google / Apple |
| Needs internet / server | ❌ | ✅ (FCM for Android, APNs for iOS) |
| Example | Daily reminder at 7 PM | "Your order has shipped", "New event started!" |
| Works if app never opened again | ✅ if already scheduled | ✅ |
| Plugin (Capacitor) | `@capacitor/local-notifications` | `@capacitor/push-notifications` + Firebase Cloud Messaging |
| Package (Flutter) | `flutter_local_notifications` | `firebase_messaging` |

For a daily reminder, **local** is enough.

## Scheduling a daily reminder

```ts
import { LocalNotifications } from '@capacitor/local-notifications';

const perm = await LocalNotifications.requestPermissions();
if (perm.display === 'granted') {
  await LocalNotifications.schedule({
    notifications: [{
      id: 1,
      title: 'Daily reminder',
      body: "Time for today's practice",
      schedule: { on: { hour: 19, minute: 0 }, allowWhileIdle: true },  // every day 19:00
    }],
  });
}
```

To change the time: `cancel({ notifications: [{ id: 1 }] })`, then schedule again.

## Permission

| Platform | Needs a prompt? |
|---|---|
| Android 12 and lower | ❌ Allowed by default |
| Android 13 and higher | ✅ `POST_NOTIFICATIONS` runtime permission |
| iOS | ✅ Always |

📌 You usually get **one chance**. If the user says no, Android may stop showing the prompt and they must turn it on in Settings.

Good practice:
- Do **not** ask on first launch.
- Ask at a meaningful moment: after the user finishes their first daily item, "Want a reminder tomorrow?"
- Show your own small card first, then the system prompt only if they tap Yes.

## Exact vs inexact alarms (Android)

| | Inexact | Exact |
|---|---|---|
| Timing | Around the time (can be minutes late, phone batches work to save battery) | At the exact minute |
| Permission | None extra | `SCHEDULE_EXACT_ALARM` / `USE_EXACT_ALARM` |
| Play policy | ✅ Fine for any app | Restricted to alarm clock and calendar style apps |
| Use for | Reminders | Alarms, calendar events |

📌 A daily reminder does not need to be exact. Use inexact and remove the exact alarm permission if a plugin adds it:

```xml
<uses-permission android:name="android.permission.SCHEDULE_EXACT_ALARM" tools:node="remove" />
```

## Things that surprise people

| Topic | What to know |
|---|---|
| **Small icon** (Android) | Must be a white shape on transparent background. A coloured icon shows as a white square |
| **Channels** (Android 8+) | Every notification belongs to a channel ("Reminders"). Users can mute a channel in Settings |
| **Doze / battery saver** | Phone may delay notifications when idle. `allowWhileIdle` helps |
| **Phone restart** | Android clears scheduled alarms on reboot. Good plugins schedule them again after boot |
| **Phone maker battery rules** | Some brands kill background work aggressively; reminders can be late or missed |
| **Tapping it** | Opens the app. Listen to the "action performed" event to open the right screen |

## Key takeaways

- Local notifications need no server and are enough for daily reminders.
- Android 13+ and iOS need a permission prompt. Ask at a good moment, not on first launch.
- Use inexact alarms for reminders; exact alarms are restricted by Play policy.
- Use a white small icon and a named channel.

## Quick questions

1. Daily reminder: local or push?
   - Local. It is scheduled on the phone, no server needed.
2. Why might the notification icon be a white square?
   - The small icon is not a white-on-transparent shape.
3. Why avoid exact alarms for a reminder?
   - They need a restricted permission and are not needed for "about 7 PM".
