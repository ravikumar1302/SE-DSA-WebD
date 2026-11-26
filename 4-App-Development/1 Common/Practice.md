# Practice: Common

These are scenarios, not coding tasks. For each one, work out the cause and the fix using the notes in this folder before checking the hint.

---

### 1. Data is lost after the phone restarts

A user adds three tasks (or finishes level 8 in a game), the phone's battery dies and after restarting the new data is gone.

**Think through**: when does the app write its data, and what was only in RAM?

**Hint**: the data was probably written only on some events (like going back to the home screen), not after every change. Write after every change, file 1.

---

### 2. Progress is gone after an update from Play

Users report that the new version reset their settings and progress, as if it were a fresh install.

**Think through**: an update normally keeps app data. What would make Android or Play treat it as a different app, or make the app ignore the old data?

**Hint**: check whether the `applicationId` changed, or whether the new code fails to read the old data shape (missing `version` check or migration), file 1.

---

### 3. Daily items move the main progress

After finishing today's daily practice, a user on lesson 12 finds lesson 13 unlocked without having done 12. (In a game: a daily puzzle win moves the level counter.)

**Think through**: how is finishing an item routed, and which line moves `next`?

**Hint**: the handler does not check the item id kind before `next + 1`. Daily and weekly must return early, file 2.

---

### 4. Two users get different dailies on the same day

Friends compare today's word of the day (or daily puzzle) and they are different.

**Think through**: what is the daily item made from, and what could differ between two phones?

**Hint**: the pick or generator uses `Math.random()` (not seeded) or the seed uses something other than the date. Or one phone is in a different time zone, so its "today" is a different date, file 2.

---

### 5. The CSS change does not show on the phone

You changed a button colour, rebuilt with Gradle and installed, but the old colour is still there.

**Think through**: which copy of the web files is inside the APK?

**Hint**: `npm run build` and `npx cap sync` were skipped, file 3.

---

### 6. A new plugin crashes with "plugin not implemented"

You installed `@capacitor/haptics`, ran `npx cap copy`, rebuilt and calling it fails.

**Think through**: does `copy` register native plugins?

**Hint**: use `npx cap sync`, which updates native plugins too, then rebuild, file 3.

---

### 7. The timer keeps running while the app is in the background

A timed quiz (or game level) shows 0 seconds left after the user answered a phone call.

**Think through**: which lifecycle event should pause the timer?

**Hint**: listen to `appStateChange` (Capacitor) or `didChangeAppLifecycleState` (Flutter), pause on background, resume on active, file 5.

---

### 8. The rewarded ad sometimes gives no reward

Users watch the full ad, close it and sometimes get nothing.

**Think through**: when is the reward given, and in what order do ad events fire?

**Hint**: the reward is tied to the close event or given before the data is saved. Give it on the reward event and save right away, file 6.

---

### 9. Real ads appear in your debug build

While testing, you see real ads with no "Test Ad" label.

**Think through**: what decides which ad units are used, and what is the risk?

**Hint**: the units are chosen by a manual flag, not the build type. Choose by debug vs release automatically, and do not tap them, file 6.

---

### 10. No analytics events after one hour

You logged `note_created` from a test build, but the Firebase dashboard shows nothing.

**Think through**: how long do reports take, and where can you see events instantly?

**Hint**: reports can take up to 24 hours. Turn on DebugView with `adb shell setprop debug.firebase.analytics.app ...`, file 7.

---

### 11. Crashlytics shows no errors, but users report a broken screen

A screen fails for many users, yet Crashlytics is empty.

**Think through**: is a JS error in a WebView a native crash?

**Hint**: JS errors do not crash the app. Catch them (`window.onerror`, error boundary) and send `recordException` as non-fatal, file 7.

---

### 12. The consent form never shows for EU users

Ads work, but nobody in Europe ever sees the consent popup.

**Think through**: what must exist in AdMob for the UMP form to show?

**Hint**: the GDPR message was not created and published in AdMob → Privacy & messaging. Test with UMP debug geography set to EEA, file 8.

---

### 13. The reminder icon is a white square

The daily reminder works, but the icon in the status bar is a plain white square.

**Think through**: what must the small notification icon look like on Android?

**Hint**: it must be a white shape on a transparent background, file 9.

---

### 14. Play rejects the upload: "Version code 7 has already been used"

**Think through**: which value must go up on every upload, even for a deleted draft?

**Hint**: raise `versionCode` (and `versionName`), file 11.

---

### 15. The "Rate us" button does nothing

A button in Settings calls the in-app review API, and most of the time nothing happens.

**Think through**: who decides whether the review popup appears?

**Hint**: Google and Apple limit it, and you are never told. For a button, open the store page instead, file 12.

---

### 16. "Remove ads" is lost on a new phone

A user bought "Remove ads", got a new phone and now sees ads again.

**Think through**: where is the purchase kept, and how does a new install learn about it?

**Hint**: check purchases with the store on start and offer "Restore purchases", file 13.
