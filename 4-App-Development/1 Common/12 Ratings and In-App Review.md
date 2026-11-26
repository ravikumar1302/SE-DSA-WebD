# Ratings and In-App Review

📌 Ratings decide how many people install your app. The **in-app review** API lets users rate without leaving the app.

## How it looks

```
 ┌───────────────────────────────┐
 │  Enjoying My App?             │   ← drawn by Google / Apple,
 │  ☆ ☆ ☆ ☆ ☆                    │     not by you
 │  [ Write a review ]  [Submit] │
 └───────────────────────────────┘
```

## Android vs iOS

| | Google Play In-App Review | Apple `SKStoreReviewController` / `requestReview` |
|---|---|---|
| Who decides if it shows | Google (quota) | Apple |
| Limit 🔄 | Not published; shown rarely per user | Up to 3 times in 365 days |
| Tells you if user rated? | ❌ | ❌ |
| Shows in debug / test? | Only for apps installed from Play (use internal app sharing / internal test) | Always shows in development, never submits |

Capacitor plugin example: `@capawesome/capacitor-app-review`. Flutter: `in_app_review`.

```ts
await AppReview.requestReview();
// continue as normal: you do not know if anything appeared
```

📌 The call may show **nothing**. Never put it behind a button like "Rate us", because the button may do nothing. For a button, open the store page instead.

## When to ask

✅ Good moments:
- Right after a happy moment: finished a task, reached a goal, an order arrived, won a level.
- After the user has used the app a while (for example 5+ happy moments, 2+ days).

❌ Bad moments:
- First launch.
- After an error, a failed payment or a loss in a game; in the middle of a task.
- Right after an ad.

## Rules

- Do **not** ask "Do you like the app?" first and only show the review to people who say yes (review gating). Google discourages it and Apple's rules forbid manipulating reviews.
- Do **not** offer rewards for ratings (against both stores' policies).
- Keep your own count in the saved data (happy moments since last ask, last ask date) so you do not call it too often.

```ts
review: { happyMoments: number; asks: number; lastAskAt: number | null }
```

## Replying to reviews

- Play Console → **Ratings and reviews**: reply to users publicly.
- Users can update their rating after you fix their problem.
- Rating shown on Play is weighted towards **recent** ratings, so improvements show up over time.

## Key takeaways

- Use the official in-app review API; the store decides whether it appears.
- You never know if the user rated. Never attach it to a button.
- Ask after a happy moment, not on first launch or after an error.
- No gating, no rewards for reviews. Reply to reviews in the console.

## Quick questions

1. Why does the review popup not show when I test my debug build on Android?
   - It only works for an app installed from Play, and quota limits apply.
2. Can I give a free premium week (or 5 hints in a game) for a 5-star review?
   - No. Incentivised reviews break store policy.
