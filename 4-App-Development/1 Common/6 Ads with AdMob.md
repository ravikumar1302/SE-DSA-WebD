# Ads: AdMob, Ad Formats and Other Ad Networks

📌 **AdMob** is Google's ad network for mobile apps. You show ads in your app, advertisers pay Google, Google pays you a share. Other ad networks (AppLovin, Unity and more) can be added later through **mediation**, so they compete to fill your ads and you earn more.

---

## 1. The pieces

```
 AdMob account (one per developer)
   └── App  "My App (Android)"      App ID:     ca-app-pub-1111111111111111~2222222222
         ├── Ad unit "Interstitial"      Unit ID:    ca-app-pub-1111111111111111/3333333333
         ├── Ad unit "Rewarded bonus"    Unit ID:    ca-app-pub-1111111111111111/4444444444
         └── Ad unit "Home banner"       Unit ID:    ca-app-pub-1111111111111111/5555555555
```

| Thing | Looks like | Where it goes |
|---|---|---|
| **Publisher ID** | `pub-1111111111111111` | Your account. Used in `app-ads.txt` |
| **App ID** | `ca-app-pub-...~...` (with `~`) | Android: `AndroidManifest.xml`. iOS: `Info.plist` |
| **Ad unit ID** | `ca-app-pub-.../...` (with `/`) | In your code, one per ad placement |

📌 Android and iOS versions of the same app are **two apps** in AdMob, each with its own App ID and units.

```xml
<!-- AndroidManifest.xml: without this the app crashes on start -->
<meta-data
    android:name="com.google.android.gms.ads.APPLICATION_ID"
    android:value="ca-app-pub-1111111111111111~2222222222" />
```

📌 These IDs are **not secrets**. They ship inside the app and anyone can read them. Your AdMob login is the secret.

---

## 2. Ad formats at a glance

| Format | What it is | When to show | User choice? | Earns (rough) | Annoys (rough) |
|---|---|---|---|---|---|
| **Banner** | Small strip at top or bottom | Always visible on a screen | No | Low | Low |
| **Interstitial** | Full screen, closable after a few seconds | At natural breaks | No | Medium to high | High |
| **Rewarded** | Full screen video, user gets a reward for watching | When the user taps "Watch an ad for ..." | ✅ Yes, opt in | High | Low |
| **Rewarded interstitial** | Rewarded, shown at a break after an intro screen with a skip option | Between steps (articles, levels) | Partly | Medium to high | Medium |
| **App open** | Full screen when the app is opened or brought back | App launch or return | No | Medium | Medium to high |
| **Native** | Ad built from parts to match your UI | Inside lists and feeds | No | Medium | Low |

🔄 "Earns" and "Annoys" are rough comparisons, not fixed numbers. Real earnings depend a lot on the country of the users, the app category and the season.

📌 Rewarded ads usually earn the most and annoy users the least, because the user chose to watch.

---

## 3. Each format in detail

### Banner

```
 ┌──────────────────────────┐
 │  App content             │
 │                          │
 │                          │
 ├──────────────────────────┤
 │ [Ad] Banner 320 x 50     │  ← stays while the screen is open
 └──────────────────────────┘
```

- **Adaptive banner**: Google picks the best height for the screen width. Use this instead of fixed sizes.
- Fixed sizes also exist, for example 320 x 50 (standard) and 300 x 250 (medium rectangle, inside content).
- 🔄 **Collapsible banner**: opens larger, then the user can shrink it. Newer format, check current AdMob support.
- **Do:** reserve space for it, so it never covers your content or buttons.
- **Don't:** put it right next to buttons. Accidental taps break AdMob policy.

### Interstitial

```
 user finishes a task ──► [ full screen ad, X after a few seconds ] ──► next screen
```

- Shown at a **natural break**: after finishing a task, an article, a workout or a game level.
- **Don't:** show it when the user is about to tap something, on every action or right when the app opens unexpectedly.
- Preload it well before the break so there is no waiting.
- On Android, the Back button closes it.

### Rewarded

```
 [ Watch an ad to unlock this filter for today ▶ ]
                 │ user taps
                 ▼
      full screen video ──► "reward" event ──► give reward, save
```

- Always **optional**: the user must choose to watch.
- Say clearly **what they get** before they watch.
- Give the reward on the **reward event** (section 4), not when the ad closes.
- Examples: unlock a premium feature for a day, extra exports, remove ads for an hour; in a game: a hint, an extra life, double coins.

### Rewarded interstitial

- Shown at a break, like an interstitial, but it gives a reward.
- AdMob requires an **intro screen** first that says what the reward is and lets the user **skip** ("Ad starts in 5 seconds. Skip").
- Good when users would not often tap a rewarded button, but you still want an opt-out.

### App open

```
 app launched / returned to ──► loading screen ──► [ full screen ad ] ──► app
```

- Shown over your loading or splash screen, when the app starts or returns from the background.
- **Don't** show it on the very first launch, or every time the user switches back for a second.
- A common rule: only after the app was in the background for a while (for example 4 hours or more).

### Native

```
 ┌──────────────────────────────────┐
 │ [icon] Headline of the ad    Ad  │  ← "Ad" label is required
 │ Short body text                  │
 │ [ image or video ]               │
 │                     [ Install ]  │  ← call to action button
 └──────────────────────────────────┘
```

- You get the **parts** (headline, body, icon, image, button) and build the layout yourself, to match your list or feed.
- It must be **clearly marked** as an ad (the "Ad" label and the AdChoices icon).
- More work than other formats, but fits the app best. Good for news, shopping and social feeds.

### Which formats fit which app

| App type | Good formats | Notes |
|---|---|---|
| News, reading, social feed | Native in the feed, banner | Many screens, long sessions |
| To-do, notes, utility | Banner, rewarded to unlock a feature | Offer "Remove ads" as an in-app purchase |
| Learning, fitness | Rewarded for extras, interstitial after a lesson or workout | Never interrupt a lesson or a workout |
| Game | Rewarded for hints or lives, interstitial between levels | Rewarded is usually the main income |

---

## 4. How showing an ad works

```
 load()  ──►  ad ready  ──►  show()  ──►  user watches  ──►  closed
   │                                         │
   └─ failed? just skip, never block the app └─ rewarded: "reward" event → give reward
```

```ts
// Capacitor, with @capacitor-community/admob
await AdMob.initialize();
await AdMob.prepareRewardVideoAd({ adId: REWARDED_UNIT_ID });

AdMob.addListener('onRewardedVideoAdReward', () => {
  giveReward();        // give the reward HERE
  saveNow();
});

await AdMob.showRewardVideoAd();
```

Rules:
- **Load ahead of time** (preload) so the ad is ready when needed.
- Give the reward on the **reward event**, not when the ad closes (the user may close it after earning).
- If an ad fails to load, the app must continue normally.

Flutter uses the `google_mobile_ads` package with the same ideas (load, show, reward callback).

---

## 5. Test ads vs real ads

| | Test ads | Real ads |
|---|---|---|
| Unit IDs | Google's public sample IDs (start `ca-app-pub-3940256099942544`) | Your own IDs |
| Shows "Test Ad" label | ✅ | ❌ |
| Earns money | ❌ | ✅ |
| Safe to tap | ✅ | ❌ Never tap your own real ads |
| Use in | Debug builds, development | Release builds |

```ts
const units = isDebugBuild() ? TEST_UNITS : REAL_UNITS;
```

📌 Tapping your own real ads is **invalid traffic**. Google can limit or close your AdMob account. To test real ads on your phone, register it as a **test device** in AdMob first.

---

## 6. Pacing (how often)

Too many ads = bad reviews and uninstalls. Common rules for interstitials:

- Not in the first session.
- Only at natural breaks (after a task, an article or a level), never in the middle of something.
- At least N breaks and M minutes apart (for example 3 breaks and 3 minutes).
- After a rewarded ad the user chose, wait before the next forced one.
- AdMob also has **frequency capping** settings per ad unit.

---

## 7. Other ad networks besides AdMob

### Do you need them?

**Not to start.** AdMob alone is enough for a new app. Other networks are added later to **earn more**, because more buyers competing for each ad slot means higher prices and fewer empty slots.

🔄 A common rule of thumb: think about mediation once the app has steady daily users (thousands, not tens). With small traffic, extra SDKs add app size, setup work and privacy paperwork for very little extra money.

### Mediation: how many networks work together

```
                      ad request from your app
                               │
                               ▼
                 Mediation platform (one per app)
                 e.g. AdMob mediation, AppLovin MAX, Unity LevelPlay
                               │
          ┌──────────┬─────────┼──────────┬───────────┐
          ▼          ▼         ▼          ▼           ▼
       AdMob     AppLovin   Unity Ads   Liftoff    Meta Audience
                                                   Network ...
                               │
                 highest price wins, that ad is shown
```

| Way | How it works |
|---|---|
| **Bidding** (in-app bidding) | All networks bid at the same moment. The highest bid wins. Modern and simpler to manage |
| **Waterfall** | Networks are asked one by one in a fixed price order until one fills. Older, needs manual price tuning |

📌 Pick **one mediation platform** per app. The others plug in as **adapters** (an extra SDK per network).

### Common networks and mediation platforms

| Name | What it is | Known for |
|---|---|---|
| **Google AdMob** | Network + mediation | Biggest demand, easiest start, works for any app type |
| **AppLovin MAX** | Mediation platform (+ AppLovin network) | Very common in games |
| **Unity LevelPlay** (formerly ironSource) | Mediation platform | Games |
| **Unity Ads** | Network | Rewarded video in games |
| **Meta Audience Network** | Network (Facebook's advertisers) | Bidding through mediation |
| **Liftoff Monetize** (formerly Vungle) | Network | Video ads |
| **InMobi**, **Pangle**, **Mintegral**, **Chartboost**, **DT Exchange** | Networks | Extra demand, often strong in some regions |
| **Amazon Publisher Services** | Bidding demand | Banners and interstitials |

🔄 Ad tech companies merge and rename often, and their terms change. Treat this list as a starting point and check each network's current site before adding it.

### What you need for each extra network

| Need | Why |
|---|---|
| The network's **adapter SDK** in the app | So the mediation platform can call it |
| An account and app set up in that network | To get IDs and payments |
| A line in **`app-ads.txt`** for that network | Otherwise its ads may earn less or not serve |
| **Consent**: listed as an ad partner in the consent form | Required in the EU/UK (see [8 Privacy and Consent](8%20Privacy%20and%20Consent.md)) |
| **Privacy policy and Data safety** updated | You are responsible for what each SDK collects |
| iOS: its **SKAdNetwork IDs** in `Info.plist` | So the network can measure installs on iOS |

### Other ways to earn (not ad networks)

| Option | Idea |
|---|---|
| **"Remove ads" purchase** | One-time in-app purchase (see [13 In-App Purchases and Cloud Save](13%20In-App%20Purchases%20and%20Cloud%20Save.md)) |
| **Subscription** | Premium plan with no ads and extra features |
| **House ads** (cross-promotion) | Show ads for your own other apps in the same slots, for free |
| **Direct sponsorship** | A brand pays you directly to appear in the app. Usually only for apps with a big, focused audience |

📌 Many apps mix them: ads for free users, plus a purchase or subscription to remove ads.

---

## 8. app-ads.txt

📌 A text file on your website that says "these ad networks are allowed to sell ads in my apps". It stops others from selling fake inventory in your name.

- Put it at the **root** of the developer website listed on your Play Store page: `https://example.com/app-ads.txt`.
- Content (one line per network; each network gives you its own line):

```
google.com, pub-1111111111111111, DIRECT, f08c47fec0942fa0
```

- AdMob checks it and shows the app as "verified". Without it, ads may earn less.

---

## 9. Words you will see in ad dashboards

| Term | Meaning |
|---|---|
| **Request** | App asked for an ad |
| **Fill rate** | % of requests that got an ad |
| **Impression** | Ad actually shown |
| **eCPM** | Earnings per 1000 impressions |
| **CTR** | % of impressions that were clicked |
| **ARPDAU** | Average revenue per daily active user |
| **Mediation** | Let other ad networks compete to fill your ad requests |
| **Bidding / waterfall** | The two ways mediation chooses the winning network (section 7) |

🔄 Payment: AdMob pays monthly once your balance passes the payment threshold (about $100 in many countries). Other networks have their own thresholds.

---

## 10. Before real ads go live

- Consent form for EU/UK and US states (see [8 Privacy and Consent](8%20Privacy%20and%20Consent.md)).
- Play Console: "Contains ads: Yes" and the Advertising ID declaration.
- `app-ads.txt` on your website, with a line for every network you use.
- iOS: the ATT prompt before personalised ads (see [iOS vs Android Differences](../3%20iOS/3%20iOS%20vs%20Android%20Differences.md)).
- Link the AdMob app to the store listing once the app is published (see [Android: Linking Play Console, AdMob and Firebase](../2%20Android/4%20Linking%20Play%20Console%20AdMob%20and%20Firebase.md)).

---

## Key takeaways

- Account → App (App ID with `~`) → Ad units (with `/`). IDs are public, not secrets.
- Formats: banner, interstitial, rewarded, rewarded interstitial, app open, native. Rewarded is the friendliest.
- Show full screen ads only at natural breaks; banners must never cover content or sit next to buttons.
- Preload, give rewards on the reward event, never block the app on a failed ad.
- Test IDs in debug, real IDs in release. Never tap your own real ads.
- Start with AdMob only. Add other networks later through **one** mediation platform, and update `app-ads.txt`, consent and privacy for each.

## Quick questions

1. App ID vs ad unit ID?
   - App ID identifies the app (in the manifest). Ad unit ID identifies one placement (in code).
2. Why give the reward on the reward event and not on close?
   - Closing happens after earning; tying the reward to close can lose or double it.
3. What happens if the App ID meta-data is missing on Android?
   - The ads SDK crashes the app at start.
4. A to-do app wants ads that do not interrupt. Which formats?
   - A banner that does not cover content, and rewarded ads to unlock extras. Avoid frequent interstitials.
5. Rewarded vs rewarded interstitial?
   - Rewarded starts only when the user taps a button. Rewarded interstitial starts at a break, after an intro screen that lets the user skip.
6. Your new app has 50 daily users. Should you add five ad networks?
   - No. AdMob alone is enough. Mediation adds SDKs and privacy work, and pays off only with more traffic.
7. You added AppLovin through mediation. What else must change?
   - Add its adapter SDK, its line in `app-ads.txt` and its SKAdNetwork IDs on iOS. Also update the consent form's ad partners, the privacy policy and Data safety.

## Resources

- AdMob help: https://support.google.com/admob
- AdMob ad formats: https://developers.google.com/admob/android/quick-start
- AdMob mediation: https://developers.google.com/admob/android/mediation
- app-ads.txt (IAB Tech Lab): https://iabtechlab.com/ads-txt
