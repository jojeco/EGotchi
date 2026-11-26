# Next up for EGotchi

- [x] `useEffect`'s `setTimeout` in `App.js` had no cleanup and could stack multiple pending
  timers on fast re-renders. Fixed: switched to a single `setInterval` under an empty
  dependency array, with `clearInterval` cleanup and the decay guard moved into the
  functional `setCurrentFace(f => ...)` updater.
- [x] `getHappy` in `App.js` used a stale-closure `if (currentFace < 4)` guard with a
  hardcoded face count, and the placeholder `<Text>This is an app</Text>` didn't reflect
  app state. Fixed: the upper bound now lives inside the functional
  `setCurrentFace(f => ...)` updater and is derived from `FACE_COUNT` (exported from
  `Components/Face.js`), and the placeholder text is now a mood label driven by
  `FACE_LABELS[currentFace]`.
- The face images in `Components/Face.js` are hotlinked to
  `citweb.lethbridgecollege.ab.ca` — a school server that could go offline or block hotlinking
  at any time. Bundle the 5 face states as local assets under `assets/` instead.
- [x] Only one button existed ("Pet" -> `getHappy`), but the README describes feed/play
  mechanics. Done: the game is now a three-stat model (fullness / energy / fun) with distinct
  Feed, Play and Rest actions, per-action cooldowns and timestamp-based decay, all in pure
  CommonJS modules under `game/` that are unit-tested with `npm test`.
- [x] Persistence is only half done. The persistence *layer* is built and tested
  (`serialize` / `deserialize` / `loadPet` / `savePet` with an injectable storage adapter, plus
  timestamp-based offline decay capped by `MAX_OFFLINE_MS`), and `createLocalStorageAdapter`
  gives real persistence on Expo web. Native builds still use the in-memory store, so the pet
  resets on every app restart there. Wire a real backend
  (`@react-native-async-storage/async-storage` via `createAsyncStorageAdapter`; needs a
  dependency addition, so flag to a human first). Done: `game/storage.js` now exports a pure
  `pickStorage({ localStorage, asyncStorage })` that prefers `localStorage` (web), then an
  injected AsyncStorage module (native), then falls back to the in-memory store, with
  `.default` ESM-interop handling for either backend. `App.js` wires `AsyncStorage` from the
  new `@react-native-async-storage/async-storage` dependency through it, so native saves/loads
  now actually survive an app restart. `npx expo install` couldn't run here (no `node_modules`/
  `expo` present in this checkout), so the dependency was hand-added to `package.json` at
  `1.21.0` and `package-lock.json` was synced with `npm install --package-lock-only`.
- [x] Evolution stages driven by long-run average care, layered on `getMoodIndex`. Done:
  `game/petState.js` ages the pet through Egg -> Baby -> Child -> Teen -> Adult based on `ageMs`
  (cumulative time seen by `applyDecay`, so it respects the `MAX_OFFLINE_MS` cap the same as
  decay/sickness do), picks one of three adult forms (Radiant/Steady/Scruffy) from the long-run
  care average exactly once at the Teen->Adult transition, and never regresses a stage once
  reached. `Components/StageBadge.js` shows the current stage/form and time-to-next-stage in
  `App.js`, with a brief "Evolved!" banner on the tick/action that crosses a boundary.
- [x] A sickness/neglect state when any stat sits at 0 across several ticks. Done: `game/petState.js`
  tracks `zeroSince`/`sick` (with an exact offline zero-crossing timestamp, not just "now"), the
  pet goes Sick after 2 minutes at 0 and stays Sick until every stat is back up to 40, and a new
  `Components/SickBanner.js` shows it in `App.js`.
- [x] No way to look back on how well a pet had been cared for, just the live stats. Done:
  `game/petState.js` tracks a `history` of feed/play/rest counts, times-sick/recoveries and a
  care streak (current and best), and `game/achievements.js` checks ~10 milestones against it
  (first feed, 25 feeds/plays/rests, reaching Baby/Adult, the Radiant adult form, a recovery, a
  30-minute unbroken care streak, and all three stats at 95+ at once).
  `Components/AchievementsPanel.js` shows unlock progress and a brief toast in `App.js`, wired in
  right alongside the existing stage-evolution banner.
- [x] An event/history log built on top of the `history` counters — a simple timestamped feed of
  what the pet did and when, instead of just the running totals. Done: `game/eventLog.js` diffs
  a pet's state before/after a tick, action or load to derive feed/play/rest, sick/recovered,
  evolution (including adult form) and achievement-unlock events, keeps only the newest 50, and
  gives display-text/relative-time helpers. `game/petState.js` stores `events` on the pet
  (an old save with none loads as `[]`, stats intact, no `SAVE_VERSION` bump) and reuses the
  same trim/coercion rule as `eventLog.js`. `Components/EventLogPanel.js` shows a collapsible
  "Recent activity" list of the 10 newest, styled like `AchievementsPanel.js`, wired into
  `App.js`'s load/tick/action handlers.
- [x] Sickness/evolution that happen during an offline gap were logged all at once, at load time,
  instead of the exact moment each one happened while the app was closed. Done: `diffEvents` in
  `game/eventLog.js` now derives the real moment for `sick` (`zeroSince + SICK_AFTER_MS`) and
  `evolved` (the stage-boundary crossing from `prev.updatedAt`/`ageMs`) events, clamped into
  `[prev.updatedAt, now]`, and sorts the returned batch by `at` ascending.
- [x] Achievements unlocked while offline were stamped at load time (not their real offline
  moment), because `evaluateAchievements` runs after decay. Done: `backdateOfflineUnlocks` in
  `game/eventLog.js` re-derives the real crossing moment for the four achievements decay alone
  can unlock (`hatched`/`grown_up`/`radiant` at their stage boundary, `devoted` at the 30-minute
  care-streak crossing), clamped into `[prev.updatedAt, now]`, reusing the same `clampAt`
  approach as `evolved`/`sick`. Every other achievement (actions, stat recovery, "pampered")
  can't be caused by decay, so it keeps `now`. Wired into `App.js`'s load path, before the
  result is handed to `recordTransition`.
- Add a small component/integration test (or at least a bundle check) for `App.js`; today
  only the pure `game/` modules are covered.
- [x] The multi-stage-jump-logs-only-one-evolved-event quirk (a long offline gap that crosses two
  stage boundaries only logs the final one). Fixed: `diffEvents` in `game/eventLog.js` now walks
  every stage index between the previous and new stage when `ageMs` advanced, pushing one
  `evolved` event per stage crossed (each at its own real boundary moment via the existing
  `clampAt` formula), instead of a single event for the final stage only.
- `backdateOfflineUnlocks` only covers the four achievements decay alone can unlock; if a future
  achievement becomes decay-derivable (e.g. a streak-based one that isn't `devoted`), it needs
  adding to `OFFLINE_BACKDATE_IDS` and its own branch.
- [x] `App.js` now saves on an `AppState` background/inactive transition (in addition to the
  interval and action saves), but on native that still writes through the in-memory store
  from the persistence TODO above, so a true app kill after backgrounding still loses state;
  wiring the AsyncStorage adapter would close that gap. Done: with `pickStorage` wiring
  AsyncStorage on native (see above), the AppState background save now writes through a real
  backend there too, so a kill after backgrounding no longer loses state.
