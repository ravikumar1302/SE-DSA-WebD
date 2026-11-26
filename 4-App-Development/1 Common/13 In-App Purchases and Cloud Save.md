# In-App Purchases and Cloud Save

📌 Two features many apps add later: selling things inside the app (like "Remove ads") and keeping the user's data in sync across phones.

## Part 1: In-app purchases (IAP)

### Product types

| Type | Bought | Example |
|---|---|---|
| **Consumable** | Many times, used up | 100 AI credits, 50 coins in a game |
| **Non-consumable** | Once, forever | Remove ads, unlock all themes |
| **Subscription** | Repeats (weekly, monthly, yearly) | Premium plan |

### Who handles the payment 🔄

| Platform | System | Fee to the store |
|---|---|---|
| Android | Google Play Billing | 15% on the first $1M earned per year, 30% after (subscriptions 15%) |
| iOS | Apple In-App Purchase (StoreKit) | 30%, or 15% in the Small Business Program |

Fee rates and programs change, and some countries have their own rules. Check Google's and Apple's current pages before setting prices.

📌 Digital items sold inside the app **must** use the store's billing system. You cannot use your own card form for them.

### The flow

```
 user taps "Remove ads"
        │
        ▼
 store's payment sheet (Google / Apple) ──► user pays
        │
        ▼
 app gets a purchase (with a token / receipt)
        │
        ▼
 verify (ideally on a server)  ──►  give the item  ──►  acknowledge / finish the purchase
```

Rules:
- **Acknowledge** the purchase on Android within 3 days 🔄, or Google refunds it automatically.
- **Restore purchases**: a button that gets back non-consumables on a new phone. Required by Apple.
- Store the "ads removed" state locally, but re-check with the store on start (so refunds and new phones work).
- Test with **test accounts** (license testers on Play, Sandbox on iOS), never real money.

Plugins: Capacitor `@capgo/native-purchases` or RevenueCat (`@revenuecat/purchases-capacitor`). Flutter: `in_app_purchase` or `purchases_flutter` (RevenueCat).

📌 **RevenueCat** is a service that wraps both stores, verifies receipts and gives a dashboard. Free up to a revenue limit.

## Part 2: Cloud save

📌 Android Auto Backup (see [1 Storage and Save Data](1%20Storage%20and%20Save%20Data.md)) is **not** a cloud save. It restores once on install. A cloud save syncs whenever you want, across devices.

### Options

| Option | Platforms | Login | Effort |
|---|---|---|---|
| **Google Play Games Services, Saved Games** (games only) | Android (and PC Play Games) | Google Play Games profile | Medium |
| **iCloud** (key-value store or CloudKit) | iOS / macOS | Apple ID, automatic | Medium |
| **Firebase** (Auth + Firestore) | All, plus web | Your own sign-in | Higher |
| **Your own backend** | All | Your own sign-in | Highest |

### The hard part: conflicts

Two phones both changed data offline, then both upload. Which version wins?

| Rule | Problem |
|---|---|
| Most progress wins | A "Reset" never sticks (the old phone uploads more data) |
| **Newest version wins** | Simple and predictable. Usually the right choice |
| Merge fields | Best result, most code (union of notes, highest lesson or level, union of daily dates) |

### For games: Play Games Services also gives

- **Achievements** ("Win 100 levels").
- **Leaderboards** (best daily time).
- iOS has the same idea in **Game Center**.
- Automatic sign-in on Android.

📌 Achievements and leaderboard scores cannot be reset by the app for normal users.

## Key takeaways

- IAP types: consumable, non-consumable, subscription. Digital goods must use Play Billing / Apple IAP.
- Acknowledge purchases (Android), offer Restore (iOS), test with test accounts.
- Auto Backup is not cloud save. Cloud sync options: Firebase or your own server (any app), iCloud (Apple only), Play Games Saved Games (games).
- Decide the conflict rule early; "newest wins" is the usual one.

## Quick questions

1. "Remove ads" is which product type?
   - Non-consumable.
2. What happens if an Android purchase is not acknowledged?
   - It is refunded after 3 days.
3. Why is "most progress wins" a bad conflict rule?
   - A reset on one phone gets overwritten by the other phone's older, bigger data.
