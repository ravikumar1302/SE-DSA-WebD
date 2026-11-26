# Practice: iOS

Scenarios, not coding tasks. For each one, work out the cause and the fix using the notes in this folder before checking the hint.

---

### 1. You only have a Windows PC

You want to ship the same app on iOS.

**Think through**: what does an iOS build need, and what are the options without buying a Mac?

**Hint**: Xcode only runs on macOS. Use a cloud Mac or a CI service with macOS machines, plus the $99/year Developer Program, file 1.

---

### 2. The app on your own iPhone stops opening after a week

It was installed from Xcode with a free Apple ID.

**Think through**: how long does a free provisioning profile last?

**Hint**: 7 days. A paid membership and TestFlight avoid this, file 1.

---

### 3. Build fails with missing modules after adding a plugin

Xcode cannot find a plugin's native module.

**Think through**: which file did you open, and were native dependencies installed?

**Hint**: with CocoaPods run `pod install` (or `npx cap sync ios`) and open the `.xcworkspace`, not the `.xcodeproj`, file 1.

---

### 4. Rejected: "missing purpose string"

App Review rejects the build because of a permission.

**Think through**: where does iOS read the text shown in permission prompts?

**Hint**: add the matching `NS...UsageDescription` key to `Info.plist`, file 1.

---

### 5. A teammate needs the build today

**Think through**: which TestFlight group needs no review?

**Hint**: add them as an internal tester (team member), file 2.

---

### 6. Rejected under guideline 4.2

Apple says the app has minimum functionality.

**Think through**: what makes a WebView app look like "just a website"?

**Hint**: show offline use and native features (storage, haptics, notifications), no browser-like links out, file 2.

---

### 7. Ads earn much less on iOS than on Android

Same app, same ad placements.

**Think through**: what does iOS require before personalised ads?

**Hint**: the ATT prompt. If it is missing or users deny it, only non-personalised ads show. Add `NSUserTrackingUsageDescription` and ask after the consent form, file 3.

---

### 8. Users lose their data on iPhones with full storage

Android users never report this.

**Think through**: where is the data stored, and can iOS clear it?

**Hint**: the data is in `localStorage`, which iOS can clear for WKWebView. Use Preferences (`UserDefaults`), file 3.

---

### 9. The top bar is hidden behind the notch

**Think through**: which CSS values give the safe area size?

**Hint**: `viewport-fit=cover` in the viewport meta and `padding-top: env(safe-area-inset-top)`, file 3.

---

### 10. iOS users cannot leave the settings screen

It works on Android.

**Think through**: how did Android users go back?

**Hint**: they used the system Back button, which iOS does not have. Add a visible back or close button, file 3.
