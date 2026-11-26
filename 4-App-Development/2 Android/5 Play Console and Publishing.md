# Play Console and Publishing

📌 **Google Play Console** is the website where you create your app's store page, upload builds, run tests and release to users.

## Step 0: developer account

| | Personal account | Organisation account |
|---|---|---|
| For | Individuals | Companies |
| Fee 🔄 | $25, paid **once** (not yearly) | $25, paid **once** (not yearly) |
| Verification | Government ID | D-U-N-S number (company ID from Dun & Bradstreet) + documents |
| Shown on Play as | Your name | Company name |
| Closed test needed before production? | ✅ Yes, for accounts created after 13 Nov 2023 | ❌ No |
| Contact details shown | Email (and address if you sell) | Email, phone, address |

📌 Common mix-up: the **Play** fee is paid once. The fee paid **every year** is Apple's ($99 per year, see [iOS Setup and Project Structure](../3%20iOS/1%20iOS%20Setup%20and%20Project%20Structure.md)). The Play fee is charged in US dollars, so the amount in rupees depends on the exchange rate and the bank's charges.

🔄 Still changing: Google has started a separate developer verification for apps installed from **outside** Play, with its own account options (including a free limited one). Check the current rules if you plan to share APKs outside Play.

📌 Inactive accounts (no app published or updated for a long time) can be closed by Google. Keep at least one app updated.

## The testing tracks

```
 Internal ──► Closed ──► Open ──► Production
 (you, team)  (invited)  (anyone   (everyone)
                          can join)
```

| Track | Who | Testers | Review | Use for |
|---|---|---|---|---|
| **Internal testing** | Up to 100 testers by email | Your team | Quick, usually minutes | Check the store build on your phone |
| **Closed testing** | Email lists or Google Groups | Friends, beta users | Yes | Required test for new personal accounts, early feedback |
| **Open testing** | Anyone, from the store page | Public beta | Yes | Large beta |
| **Production** | Everyone | All users | Yes | Real release |

### The 12 testers for 14 days rule 🔄

For **personal** accounts created after 13 November 2023:
- Run a **closed test** with at least **12 testers** who **opted in**.
- They must stay opted in for **14 days in a row**.
- Then **apply for production access** (answer questions about the test).
- 📌 Recruit 15 to 20 testers: if the count drops below 12, the 14 days can restart. (The number was 20 until December 2024, so it can change again. The app's Dashboard in Play Console shows the current requirement.)

## Step 1: create the app

Play Console → **Create app**:
- App name (max 30 characters).
- Default language.
- App or game, free or paid (free → paid later is not allowed).
- Accept policies.

## Step 2: "Set up your app" (App content)

All these must be done before the first release:

| Section | What you answer |
|---|---|
| **Privacy policy** | URL of your policy page |
| **App access** | Is any part behind a login? Give test credentials |
| **Ads** | Does the app contain ads? |
| **Content rating** | IARC questionnaire (violence, language, gambling...) → age ratings per country |
| **Target audience** | Age groups (children triggers Families policy) |
| **Data safety** | What data is collected and shared (see [8 Privacy and Consent](../1%20Common/8%20Privacy%20and%20Consent.md)) |
| **Advertising ID** | Does the app use it? |
| **Government / financial / health apps** | Usually "No" for a simple app or game |
| **App category and contact details** | Category (for example Productivity, Education or Game → Puzzle), support email, website |

## Step 3: store listing

| Field | Limit |
|---|---|
| App name | 30 characters |
| Short description | 80 characters |
| Full description | 4000 characters |
| App icon | 512 x 512 PNG |
| Feature graphic | 1024 x 500 |
| Phone screenshots | 2 to 8 |

Rules:
- No "#1", "Best", "Top", "Free" style claims or emoji spam in the title.
- No keyword stuffing; no other brands' names.
- Details: [10 Icons, Splash and Store Graphics](../1%20Common/10%20Icons%20Splash%20and%20Store%20Graphics.md).

## Step 4: upload and release

1. Test and release → choose a track → **Create new release**.
2. First time: accept **Play App Signing** (Google keeps the app signing key).
3. Upload `app-release.aab`.
4. Release name (auto filled from `versionName`) and **release notes** ("What's new", max 500 characters per language).
5. Choose countries.
6. **Review and roll out**.

### Review times 🔄

| Case | Typical time |
|---|---|
| Internal testing | Minutes |
| First production release of a new app | A few days, can be up to 7 days or more |
| Updates | Hours to 1 to 2 days |

These are typical times, not promises. Reviews can take longer, especially for new accounts or apps with sensitive permissions.

## Step 5: after the upload

### Pre-launch report

- Play installs your build on real test devices and runs it automatically.
- Shows crashes, ANRs, accessibility issues, screenshots on many phones.
- Ready usually within an hour of upload. Free.

### Staged rollout

```
 1% ──► 5% ──► 20% ──► 50% ──► 100%
 watch crashes and reviews at each step
```

- Release to a **percentage** of users first.
- Found a bad bug? **Halt** the rollout: no new users get that version (users who have it keep it).
- Fix, raise `versionCode`, upload a new release.

### Android vitals 🔄

Play Console → Monitor and improve → **Android vitals**. Bad behaviour thresholds (last 28 days):

| Metric | Overall threshold | Per phone model |
|---|---|---|
| User-perceived **crash rate** | 1.09% | 8% |
| User-perceived **ANR rate** (app not responding) | 0.47% | 8% |

📌 Above these, Play can show your app less in search and show a warning on the store page.

## Common reasons for rejection

| Problem | Fix |
|---|---|
| Privacy policy missing or does not match the app | Add a proper page listing ads and analytics SDKs |
| Data safety answers do not match SDK behaviour | Re-check AdMob / Firebase disclosures |
| Misleading title or screenshots | Remove claims, show real app |
| Target API too old | Raise `targetSdk` |
| Exact alarm / sensitive permission without reason | Remove the permission |
| Ads in a way that interrupts (ads at app open without warning, ads covering content) | Follow AdMob placement policy |

## Key takeaways

- $25 one-time account fee, not yearly 🔄. Personal accounts (new) need a closed test with 12 opted-in testers for 14 days.
- Tracks: internal (fast, for you) → closed → open → production.
- Fill all of App content (privacy, ads, rating, audience, data safety) before releasing.
- Upload an AAB with Play App Signing, add release notes, roll out in stages.
- Watch the pre-launch report, Android vitals (crash 1.09%, ANR 0.47%) and reviews.

## Quick questions

1. Fastest way to get the store build on your own phone?
   - Internal testing track.
2. Your closed test dropped to 10 testers on day 9. What happens?
   - The 14-day count may restart. Keep 12+ opted in.
3. Halting a staged rollout: do users who already updated get rolled back?
   - No. They keep the version; only new installs and updates stop.
4. Can a paid app become free? A free app become paid?
   - Paid → free yes; free → paid no.
5. Is the Google Play developer fee paid every year?
   - No. It is $25 once. Apple's $99 is the yearly one.

## Resources

- Play Console registration and fee: https://support.google.com/googleplay/android-developer/answer/6112435
- Android vitals: https://developer.android.com/topic/performance/vitals
