# App Store Connect and TestFlight

📌 **App Store Connect** is Apple's version of Play Console: store page, builds, testers, review and release. **TestFlight** is Apple's beta testing app.

## The path

```
 Xcode Archive ──► upload ──► App Store Connect (processing)
                                     │
                     ┌───────────────┼────────────────┐
                     ▼               ▼                ▼
             TestFlight internal  TestFlight external  App Review
             (team, no review)    (beta review)        │
                                                       ▼
                                                  App Store
```

## Step 1: create the app record

App Store Connect → Apps → **+ New App**:

| Field | Meaning |
|---|---|
| Platform | iOS |
| Name | Store name, max 30 characters, must be unique on the App Store |
| Primary language | Default listing language |
| Bundle ID | Must match the Xcode project (`com.example.myapp`) |
| SKU | Your own internal code (users never see it) |

## Step 2: TestFlight

| | Internal testers | External testers |
|---|---|---|
| Who | Members of your App Store Connect team | Anyone with an email or a public link |
| Max 🔄 | 100 | 10,000 |
| Review needed | ❌ | ✅ Beta App Review for the first build of a version |
| Speed | As soon as the build is processed | After beta review (usually about a day) |

- Testers install the **TestFlight** app, then your app from it.
- Each build works for **90 days** 🔄.
- Testers can send screenshots and feedback from inside TestFlight.

📌 Unlike new personal Play accounts, Apple has **no minimum testers rule** before release.

## Step 3: fill the version page

| Section | What to add |
|---|---|
| **Screenshots** | Required for the largest iPhone display size (and iPad if the app supports iPad). Up to 10 |
| Promotional text | 170 characters, can change without a new build |
| Description | Up to 4000 characters |
| Keywords | 100 characters, comma separated (hidden, used for search) |
| Support URL | Required |
| Privacy policy URL | Required |
| Build | Pick an uploaded build |
| **Age rating** | Questionnaire |
| **App Privacy** ("nutrition labels") | What data you collect and whether it is used for tracking |
| Export compliance | Does the app use encryption? Most apps: only standard HTTPS → exempt |
| Review notes | Test login, how to reach features |
| Pricing and availability | Free / price, countries |

## Step 4: App Review

- Submit for review. Most apps are reviewed in **about a day** 🔄 (typical, not promised: sometimes faster, sometimes several days).
- Apple checks against the **App Review Guidelines**.
- If rejected, you get a message in **Resolution Center**. Fix and resubmit, or reply if you think it is a mistake.

### Common rejections

| Guideline | Problem |
|---|---|
| 2.1 App completeness | Crashes, broken buttons, placeholder content |
| 4.2 Minimum functionality | App is just a website in a wrapper with nothing app-like |
| 5.1.1 Data collection | Missing privacy policy or permission purpose strings |
| 5.1.2 Tracking | Personalised ads without the ATT prompt |
| 3.1.1 In-app purchase | Selling digital items outside Apple IAP, or no "Restore purchases" |
| 2.3 Accurate metadata | Screenshots do not show the real app |

📌 For Capacitor apps, 4.2 matters: the app should feel like a real app (offline use, native features), not just your website.

## Step 5: release

| Option | Meaning |
|---|---|
| Manual release | You press release after approval |
| Automatic | Goes live right after approval |
| Scheduled | On a date you pick |
| **Phased release** | Automatic updates roll out over 7 days (1%, 2%, 5%, 10%, 20%, 50%, 100%). Users can still update manually. Like Play's staged rollout |

## Play Console vs App Store Connect

| | Google Play | Apple App Store |
|---|---|---|
| Fee 🔄 | $25 once | $99 every year |
| Upload format | AAB | IPA (from Xcode Archive) |
| Beta testing | Internal, closed, open tracks | TestFlight internal / external |
| Testers rule before release 🔄 | 12 testers for 14 days (new personal accounts) | None |
| Review time 🔄 | Hours to days (first one longer) | Usually about a day |
| Gradual release | Staged rollout (any %) | Phased release (fixed 7 days) |
| Privacy form | Data safety | App Privacy labels |
| Store screenshots | 2 to 8 | Up to 10 per size |
| Reply to reviews | ✅ | ✅ |

## Key takeaways

- App Store Connect = Apple's Play Console. Create the app with the same Bundle ID as Xcode.
- TestFlight: internal (100, no review) and external (10,000, beta review); builds last 90 days.
- Fill screenshots, privacy URL, App Privacy labels, age rating and export compliance.
- App Review usually takes about a day; watch for guideline 4.2, privacy and IAP rules.
- Use phased release for updates.

## Quick questions

1. Fastest way to get your iOS build to a teammate?
   - TestFlight internal testing (no review).
2. How long does a TestFlight build work?
   - 90 days.
3. Why might Apple reject a Capacitor app that Google accepted?
   - Guideline 4.2: it feels like a website wrapper. Also missing ATT or purpose strings.
