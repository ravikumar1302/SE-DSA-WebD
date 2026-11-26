# Privacy and Consent

📌 If your app shows ads or sends analytics, it collects data. Stores and laws require you to **say what you collect** and, in some regions, **ask first**.

## What you need

| Item | Where | Required when |
|---|---|---|
| **Privacy policy** (a web page) | Your website, link in the store listing and inside the app | Ads, analytics or any data collection (in practice: almost always) |
| **Consent form** | Shown in the app | Personalised ads for users in the EU/EEA, UK, Switzerland; some US states |
| **Data safety form** | Play Console | Every Android app |
| **App privacy (nutrition labels)** | App Store Connect | Every iOS app |
| **Advertising ID declaration** | Play Console | Every Android app (yes / no) |
| **Tracking prompt (ATT)** | Shown in the iOS app | iOS apps that track users across apps (personalised ads) |

## The consent form (UMP)

📌 **UMP** = Google's User Messaging Platform. It shows a ready-made consent popup and remembers the answer.

```
 App start
    │
    ▼
 requestConsentInfo()  ──►  user in a region that needs consent?
    │                               │
    no                              yes
    │                               ▼
    │                       show consent form (first time)
    │                               │
    ▼                               ▼
 load ads  ◄──────────────  answer saved (TC string)
```

Setup:
1. In AdMob: **Privacy & messaging** → create and **publish** a GDPR message (and a US states message).
2. In the app: request consent info on every start, show the form if required, then load ads.
3. Give users a way to change their choice later ("Privacy settings" / "Ad choices" in Settings).

```ts
// Capacitor, @capacitor-community/admob
const info = await AdMob.requestConsentInfo();
if (info.isConsentFormAvailable && info.status === AdmobConsentStatus.REQUIRED) {
  await AdMob.showConsentForm();
}
```

📌 If the message is not published in AdMob, the form fails with an error like "Publisher misconfiguration".

## Laws in one table

| Law | Where | Main idea |
|---|---|---|
| **GDPR** | EU / EEA (+ UK GDPR) | Ask before personal data is used for ads; let users withdraw |
| **CCPA / CPRA** and other state laws | US states (California and others) | Let users opt out of "sale or sharing" of data |
| **COPPA** | US, children under 13 | Strict rules if the app targets children |

## Privacy policy: what to write

Keep it simple and true:

- Who you are and how to contact you.
- What data is collected (device ID, approximate location from IP, app usage, crash logs).
- Who it is shared with (Google AdMob, Firebase).
- Why (ads, analytics, fixing crashes).
- How users can opt out or delete data.
- Children's policy.
- Date last updated.

📌 It must be a public **web page** (not a PDF) and match what the app really does.

## Data safety form (Google Play)

Play asks, for each data type: **collected?** **shared?** **why?** **optional?**

Typical answers for an app (or game) with AdMob and Firebase:

| Data type | Collected | Shared | Purpose |
|---|---|---|---|
| Device or other IDs (Advertising ID) | ✅ | ✅ (with ad network) | Advertising, analytics |
| App interactions | ✅ | ❌ | Analytics |
| Crash logs, diagnostics | ✅ | ❌ | App functionality, analytics |
| Approximate location | ✅ (from IP, by ads SDK) | ✅ | Advertising |

Also: "Data encrypted in transit: Yes" and whether users can request deletion.

📌 You are responsible for what your **SDKs** collect too. Check the AdMob and Firebase "data disclosure" pages when filling this in.

## Advertising ID

- A resettable ID on Android used for ads (`AD_ID`).
- Apps targeting Android 13+ need the `com.google.android.gms.permission.AD_ID` permission to read it. The ads SDK adds it for you.
- In Play Console: **App content → Advertising ID** → "Yes, uses Advertising ID" if you show ads.

## Children and target audience

- Play Console asks your **target age groups**.
- If children are included, the **Families policy** applies: only certified ad SDK settings, no personalised ads, stricter rules.
- Choosing "13 and over" avoids most of this, but the app must not look like it is made for kids.

## Permissions (ask only what you need)

| Permission | Why an app asks | Runtime prompt? |
|---|---|---|
| `INTERNET` | Ads, analytics | No (granted at install) |
| `POST_NOTIFICATIONS` | Reminders (Android 13+) | ✅ Yes |
| `CAMERA`, location, contacts | Only if the feature needs it | ✅ Yes |

📌 Every permission must be explained and declared. Unused ones (added by plugins) can be removed in the manifest with `tools:node="remove"`.

## Key takeaways

- Ads or analytics → you need a privacy policy, Play Data safety form and Advertising ID declaration.
- EU/UK users → show Google's UMP consent form before personalised ads; publish the message in AdMob first.
- Your answers must include what SDKs (AdMob, Firebase) collect.
- Ask for the fewest permissions; explain each one.

## Quick questions

1. The consent form never appears in testing. Why?
   - You are outside the EU, or the message is not published. Use UMP debug settings to simulate EEA.
2. Does a free offline app with no ads need a privacy policy?
   - Not required by Play if no data is collected, but recommended. With ads or analytics, yes.
3. Who is responsible for data collected by the AdMob SDK?
   - You, the app developer. It must be in your Data safety answers.
