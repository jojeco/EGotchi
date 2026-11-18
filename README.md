# EGotchi

Virtual pet browser game built with React Native. Raise and care for a digital pet — feed it, play with it, and keep it happy. Character stats evolve based on how well you care for it.

## Tech Stack

- **React Native** (Expo) — cross-platform mobile
- **React hooks** — state-driven pet lifecycle

## Gameplay

The pet has three stats from 0 to 100: **fullness**, **energy** and **fun**. Each one drains over time, and the pet's face is picked from the average of the three.

| Action | Fullness | Energy | Fun | Cooldown |
| ------ | -------- | ------ | --- | -------- |
| Feed   | +25      | -2     | +2  | 20s      |
| Play   | -8       | -12    | +25 | 15s      |
| Rest   | -5       | +35    | -5  | 45s      |

Buttons are disabled (and show the seconds left) while an action is cooling down.

Decay is timestamp-based, so time that passes while the app is closed is applied on the next load. Offline decay is capped at 12 hours so a pet is never permanently wiped out by a long absence.

Neglect a stat for too long and the pet gets sick. If any stat sits at 0 for two straight minutes, a "Sick!" banner appears and the pet's mood is capped near the bottom of the range no matter how good its other stats look. Sickness doesn't clear the moment the neglected stat is topped back up — every stat has to climb back to at least 40 before the pet recovers. This check runs on the same timestamp-based decay as everything else, so a pet left closed for hours comes back correctly marked sick (or not) based on exactly when a stat would have hit zero, not just whether it's at zero right now.

## Evolution

The pet ages through five stages — **Egg → Baby → Child → Teen → Adult** — driven by cumulative care-time (the same timestamp-based `elapsed` that drives decay, so it's also capped by `MAX_OFFLINE_MS`; a long offline gap can't fast-forward the pet past more than 12 hours of aging). A stage, once reached, never goes back down.

At the Teen → Adult transition the pet locks in one of three adult forms, based on its long-run average care level (`careSum / ageMs`) up to that point:

| Form | Long-run average care |
| --- | --- |
| Radiant | 70+ |
| Steady | 40+ |
| Scruffy | below 40 |

Once an adult form is set it's permanent — later neglect (or later great care) no longer changes it. Time spent sick counts for less: each care sample taken while the pet is sick is capped at 20, so riding out sickness doesn't inflate the long-run average. `Components/StageBadge.js` shows the current stage (plus form, once adult) and a countdown to the next stage, with a brief "Evolved!" highlight the moment a boundary is crossed.

## Achievements

The pet tracks a running `history` of care (feed/play/rest counts, times it's gotten sick,
recoveries, and how long it's gone without any stat hitting zero). `game/achievements.js` checks
that history against ~10 milestones: a first feed, 25 feeds/plays/rests, reaching the Baby and
Adult stages, growing into the Radiant adult form, recovering from sickness, keeping every stat
healthy for 30 minutes straight, and getting all three stats to 95+ at the same time.

Achievements only ever unlock, never re-lock — once a milestone is hit its timestamp is permanent,
even if the pet is neglected afterward. `Components/AchievementsPanel.js` shows a tappable
"Achievements X/Y" summary that expands into the full list, and a brief "Unlocked: ...!" toast
appears the moment a new one lands.

## Activity Log

`game/eventLog.js` derives a timestamped feed/play/rest/sick/recovered/evolved/achievement log by
diffing the pet's state before and after each tick, action or load, so nothing has to be emitted
by hand. Only the newest 50 events are kept. `Components/EventLogPanel.js` shows a tappable
"Recent activity" summary that expands into the 10 newest entries with a relative "Xm ago" time.
Sick and evolved events that happened while the app was closed carry the real offline moment they
occurred, not the moment the save was loaded. Achievements unlocked by that same offline decay
(reaching Baby/Adult, the Radiant form, a 30-minute care streak) are backdated the same way.

## Persistence

The persistence layer is built and unit tested: `game/petState.js` serializes and deserializes the pet (versioned, falls back to a fresh pet on bad data), and `game/storage.js` provides `loadPet`/`savePet` on top of an injectable storage adapter (memory, localStorage, or an AsyncStorage-like module).

Durable persistence works on both platforms: `game/storage.js`'s `pickStorage` picks `localStorage` on web and `@react-native-async-storage/async-storage` on native, falling back to an in-memory store only if neither is available.

## Running

```bash
npm install
npx expo start
```

## Tests

The game logic lives in dependency-free CommonJS modules under `game/`, so the tests run with plain Node (no Expo install needed):

```bash
npm test
```
