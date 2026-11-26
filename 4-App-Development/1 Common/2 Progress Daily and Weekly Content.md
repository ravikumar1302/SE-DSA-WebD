# Progress, Daily and Weekly Content

📌 Builds on [1 Storage and Save Data](1%20Storage%20and%20Save%20Data.md). Many apps have a **main path** (lessons, levels, program days) plus **daily** and **weekly** items (daily practice, daily puzzle, weekly challenge). Often a daily item is the same kind of thing as a main item, so why does finishing it not count in "lessons done" or "levels done"?

## Same pattern in many kinds of apps

| App | Main path | Daily item | Weekly item |
|---|---|---|---|
| Language learning | Lesson 1, 2, 3 ... | Daily practice | Weekly review quiz |
| Fitness | Program day 1, 2, 3 ... | Daily workout | Weekly step challenge |
| Reading or news | Chapters of a course | Article of the day | Weekly digest quiz |
| Habit tracker | Setup steps (onboarding) | Today's check-in | Weekly goal |
| Puzzle game | Level 1, 2, 3 ... | Daily puzzle | Weekly puzzle |

The rest of this note uses a **learning app** as the main example, with the **game** version next to it. The code is the same for both.

## Three kinds of item, three different jobs

| | Main path | Daily | Weekly |
|---|---|---|---|
| Purpose | A path that gets harder step by step | A reason to open the app every day | A bigger goal once a week |
| How many | Fixed list (say 200 lessons or 500 levels) | One per date, never ends | One per week, never ends |
| Order matters? | ✅ Yes, finishing one unlocks the next | ❌ No, it is tied to the calendar | ❌ No, tied to the calendar |
| Can repeat? | Yes, but progress does not move again | Usually only today's, or past days from a calendar | This week's |
| Reward | Next item unlocked, score or stars | Streak, monthly badge | Points, coins or a badge, once |

📌 Same screen and engine, different **tracking**. A daily practice looks like a lesson and a daily puzzle looks like a level, but each kind is stored and counted on its own.

## Step 1: every item has an id that says what it is

```
L0042         → lesson 42 (or level 42 in a game)
D2026-11-26   → the daily item of 26 Nov 2026
W2026-11-23   → the weekly item of the week starting Monday 23 Nov 2026
```

- The first letter is the **kind**.
- The rest is **which one**: a number in the path or a date.
- One look at the id tells the code what to do when the user finishes it.

## Step 2: finishing is routed by kind

```ts
function recordDone(data: AppData, itemId: string): AppData {
  const p = data.progress;

  if (itemId.startsWith('D')) {
    const date = itemId.slice(1);
    return p.dailyDone.includes(date)
      ? data                                         // already done, nothing new
      : { ...data, progress: { ...p, dailyDone: [...p.dailyDone, date] } };
  }

  if (itemId.startsWith('W')) {
    return p.weeklyDone.includes(itemId)
      ? data
      : { ...data, points: data.points + 50,         // reward once
          progress: { ...p, weeklyDone: [...p.weeklyDone, itemId] } };
  }

  // Only a main path item reaches this line
  const n = Number(itemId.slice(1));
  return n === p.next ? { ...data, progress: { ...p, next: p.next + 1 } } : data;
}
```

```
          finished
             │
     ┌───────┼────────┐
     ▼       ▼        ▼
   "D..."  "W..."   "L..."
     │       │        │
 dailyDone weeklyDone  next + 1
  += date   += id     (only if it was the current one)
```

So the daily and weekly **return early** and never touch `next`.

## Why keep them separate? (the real answer)

1. **`next` is a pointer, not a counter.**
   - `next: 12` means "the next lesson (or level) to do is 12", so 1 to 11 are done.
   - If a daily did `next + 1`, the user would skip lesson 12 without ever seeing it.
2. **The main path is a fixed, ordered list. Dailies are endless and calendar based.**
   - "Lessons done: 11 / 200" only makes sense for the fixed list.
   - Dailies have their own numbers: "Daily practice: 34 days", a streak, a calendar.
3. **Difficulty or learning curve.**
   - The path is designed to build up step by step. A daily is not part of that curve, so counting it would make "lesson 40" mean a different level of skill for different users.
4. **Fairness and comparison.**
   - Everyone gets the same daily on the same day. It should not change anyone's main progress, or leaderboards would mix two different things.

## Rewards are given once (idempotent)

📌 **Idempotent** = doing it twice has the same result as doing it once.

- The done list (`dailyDone`, `weeklyDone`) is also the "already rewarded" list.
- Before giving a reward, the code checks: is this id already in the list?
  - No → add it, give the reward.
  - Yes → it is a repeat, give nothing.
- The reward is given **at the moment the item is finished** and saved immediately. If the user closes the app on the result screen, nothing is lost and nothing is given twice.

📌 The same idea applies anywhere a reward or payment could be repeated: a referral bonus, a promo code, an in-app purchase (see [13 In-App Purchases and Cloud Save](13%20In-App%20Purchases%20and%20Cloud%20Save.md)).

## Where does the daily and weekly content come from?

The content is **not** stored in the user's data, only what they did with it. Three common ways to get it:

### a) Pick from a list using the date (no server)

```ts
const dayNumber = daysBetween('2026-01-01', today);      // 329 on 26 Nov 2026
const todaysWord = words[dayNumber % words.length];      // same word on every phone
```

- Good for content picked from a fixed list: word of the day, quote, tip, workout.

### b) Generate it from a seed (no server)

```ts
// Same seed → same random numbers → same result on every phone
const seed = daysBetween('2026-01-01', today);
const quiz = buildQuiz(seededRandom(seed));      // or buildPuzzle(...) in a game
```

- **Seeded random** = a random number generator that always gives the same sequence for the same starting number (seed). Example: `mulberry32(seed)`.
- Date → seed → content. Every phone builds the same daily on the same day.
- Good for content made by code: a random set of practice questions, a puzzle board.

### c) Download it from a server

- A backend or CMS decides what today's item is. The app fetches it and caches it for offline use.
- Content can be changed at any time without an app update.

A mix is common: a **pack built at build time** (a script creates one item per date for the next year and ships it as `dailies.json`), with (a) or (b) as a fallback when the pack runs out.

### Built in vs downloaded from a server

| | Built into the app (a, b or a pack) | Downloaded from a server (c) |
|---|---|---|
| Works offline | ✅ | ❌ (unless cached) |
| Needs a backend | ❌ | ✅ |
| Change content without an app update | ❌ | ✅ |
| Cheating by changing the phone date | Possible | Server decides "today" |
| Good for | Offline apps, simple daily tips, puzzle games | News, live events, leaderboards, content teams |

## Days and weeks: which "today"?

- **Local time:** the phone's own date. Simple, works offline. A new daily appears at the user's midnight.
- **UTC:** same moment worldwide. Needed for a global leaderboard or a "live" event.
- A **week** usually starts on Monday (ISO week). The weekly id uses that Monday's date: any day from 23 to 29 Nov 2026 maps to `W2026-11-23`.

```ts
function weekStart(d: Date): Date {
  const day = (d.getDay() + 6) % 7;     // Monday = 0 ... Sunday = 6
  const monday = new Date(d);
  monday.setDate(d.getDate() - day);
  return monday;
}
```

📌 Changing the phone's date lets a user open a future daily. Most offline apps accept this; apps with rewards that matter check the date on a server.

## Streaks and badges come from the same list

- **Streak:** count back from today while each date is in `dailyDone`.
- **Monthly badge:** count `dailyDone` dates in that month (say all 30 → gold).
- No extra fields needed: one list of dates gives the calendar, the streak and the badges.

## Key takeaways

- The pattern (main path + daily + weekly) appears in learning, fitness, habit and game apps alike.
- The **item id** says the kind (L, D, W) and which one.
- Finishing is routed by kind. Daily and weekly write to their own lists and return early, so they never move `next`.
- `next` is "the next item to do". Counting a daily would skip a real lesson or level.
- Done lists double as "already rewarded" lists, so rewards are given once.
- Daily content comes from the date (pick or seed), a built-in pack or a server, never from the user's saved data.

## Quick questions

1. A user is on lesson 12 and finishes today's daily practice. What is `next` now?
   - Still 12. Only `dailyDone` changed.
2. They repeat lesson 5. Does `next` change?
   - No. Only finishing the current item (`n === p.next`) moves it.
3. Why can two users on different phones get the same word of the day with no server?
   - The word is picked from the list using the date, which is the same on both phones.
4. How do you stop a weekly reward being given twice?
   - Check whether the weekly id is already in `weeklyDone` before giving it.
5. A news app wants to change today's featured article at noon. Which content source fits?
   - A server (c). Built-in content can only change with an app update.
