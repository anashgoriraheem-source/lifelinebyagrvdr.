# Lifeline development status

Last updated: 2026-11-26
Branch: `feature/dual-mode-android-sos`
Baseline commit: `808f922` ("chore: baseline import before dual-mode work")
Work state: all dual-mode and SOS changes are on this branch, uncommitted when
this file was written and committed together with it. Nothing has been pushed.

## Snapshot

Lifeline now has two separate experiences. The learning experience is the
black/gold educational app from the supplied reference (`/learn`, `/guide`,
`/assistant`, `/practice`, `/account`, `/schedule`, …). The emergency experience
is the plain, high-contrast SOS app (`/emergency`, `/monitor`, `/contacts`,
`/alerts`, `/settings`). `/` is a chooser with no navigation.

The SOS workflow is real on the web: press-and-hold, absolute-deadline
countdown, alarm and vibration, silence without cancelling, cancel, an honest
call log, test mode that cannot dial, and a device-local session record. The
Android container, plugin and foreground service exist as source and are
internally consistent, but **no APK was built and no phone was used** — see
"Blocked" below.

## Deliverable status

| # | Deliverable | Status | Evidence / limit |
| --- | --- | --- | --- |
| 1 | Two distinct experiences, independent dashboards and navigation | **Done (web)** | `LearnChrome` / `EmergencyChrome`, `modeForPath()` in `src/lib/mode.ts`, `mode.test.ts`; verified in Edge at 390 px and 1265 px |
| 2 | `/` as a mode chooser with no nav | **Done** | `Nav` returns `null` for `choose`; verified |
| 3 | Premium black/gold learning UI matching `draft UI lifeline.pdf` | **Done** | `/learn`, `/guide`, `/assistant` shells, `src/styles/lifeline.css` |
| 4 | Separate black/red emergency UI, large targets, no decoration | **Done** | `/emergency`, `/settings`, emergency chrome |
| 5 | Original open-book + graduation-cap logo preserved | **Done** | `public/brand/lifeline-mark.png` is the unmodified PDF crop; `BrandMark` does not recolour it; illustrations are PDF crops, no generated art |
| 6 | Press-and-hold SOS (pointer + keyboard), tap does nothing | **Done** | `PressHoldSos.tsx`, 1.6 s hold; both input paths driven in the browser |
| 7 | Countdown, default 15 s, clamped 5–60 s | **Done** | `emergencySession.ts` (absolute deadline), 17 unit tests, `00:15 → 00:14` observed |
| 8 | Alarm + vibration, mute without cancel | **Done (code), audio not heard** | `siren.ts` (Web Audio two-tone + vibration, independent switches); "Silence alarm" observed without ending the session; headless browser has no audible output |
| 9 | Cancel an SOS safely | **Done** | Cancel button shows "SOS cancelled. No call was placed."; cancelling now also stops server-side escalation for that incident |
| 10 | Call trusted contacts | **Partial** | Web opens the dialler (`manual` status, never claimed as connected); native `ACTION_CALL` path is written but unbuilt/untested |
| 11 | Escalation only where reliable | **Partial** | Web offers the next contact manually; native schedules escalation after an observed call end. No automatic escalation on web |
| 12 | Test mode never places a real call | **Done (web), source-only on Android** | Test SOS badge, no dial, no contact messaged; native service returns `simulated` before `ACTION_CALL` (not executed) |
| 13 | Background / locked-screen behaviour | **Blocked** | Foreground service, full-screen notification and `specialUse` manifest entry exist in source; no build, no device, so nothing is claimed |
| 14 | Android APK/AAB | **Blocked** | No JDK, Gradle distribution, Android SDK or `adb` in this environment (checked 2026-11-26); no Gradle wrapper jar on the machine |
| 15 | Preserve auth, Supabase, APIs, deployment config | **Done** | No migrations, API routes or deploy configs were removed; `npm run build` passes |
| 16 | `LIFELINE_DEVELOPMENT_STATUS.md` maintained | **Done** | This file |

## Completed

- **Mode shell**
  - `src/lib/mode.ts`: `modeForPath()` with whole-segment prefix matching.
  - `src/components/Nav.tsx`: renders the right chrome and sets
    `data-mode` on `<html>`.
  - `src/components/chrome/LearnChrome.tsx`, `EmergencyChrome.tsx`.
  - `src/routes/index.tsx`: mode chooser.
  - `/schedule` is a **learning** route (care calendar reached from `/account`
    and the field guide) — it previously rendered the emergency chrome; fixed.
- **Learning UI**
  - `src/routes/learn.tsx`: gold hero, feature tiles, progress ring, quick
    access, popular topics.
  - `src/routes/guide.tsx`: field-guide layout over the real `GUIDE_TOPICS`.
  - `src/routes/assistant.tsx`: existing assistant wrapped in the gold shell.
  - `src/styles/lifeline.css`: scoped `.ll-learn` / `.ll-em` design system.
- **Emergency UI**
  - `src/routes/emergency.tsx`: SOS control, readiness, contacts, location,
    emergency numbers.
  - `src/routes/settings.tsx`: countdown, alarm sound/vibration, primary
    contact, consent, automatic calling, escalation delay, permissions, test
    mode, test SOS.
  - `src/hooks/usePermissions.ts`: real permission state, no invented grants.
- **SOS**
  - `src/lib/emergencySession.ts` + 17 tests: clamping, deadline countdown,
    progress, call-candidate order, escalation rules, readiness, honest
    descriptions and log lines.
  - `src/components/emergency/PressHoldSos.tsx`: 1.6 s hold, pointer and
    keyboard, accessible progress copy.
  - `src/components/emergency/SosSessionScreen.tsx`: countdown ring, alarm,
    silence, cancel, call handoff, escalation, location status, honest errors.
  - `src/lib/store.ts`: `sos` state and `startSos` / `updateSos` / `cancelSos` /
    `completeSos` / `closeSos`; SOS raises the existing `sos` alarm so
    `AlertRecorder` can create the opted-in server incident.
  - `src/components/AlarmOverlay.tsx`: suppressed while an SOS screen exists, so
    there is never a second emergency screen.
- **Alarm**
  - `src/lib/siren.ts`: Web Audio two-tone siren and vibration with independent
    switches; mute/unmute restores the alarm.
- **Settings and persistence**
  - `src/lib/settings.ts`: new fields (`primaryContactId`, `alarmSound`,
    `alarmVibration`, `autoCallConsent`, `autoCallEnabled`,
    `escalationSeconds`, `emergencyTestMode`) in the shared Zod schema,
    persisted under `lifeline:settings:v1`.
- **Native bridge and Android source**
  - `src/lib/native.ts`: conservative web fallbacks (`native: false`,
    `directCall: false`, `backgroundService: false`), typed failures.
  - `android/`: `MainActivity`, `LifelineNativePlugin`, `EmergencySessionService`,
    `CallStateReceiver`, manifest, resources, Gradle files (SDK 24–35).
  - `capacitor.config.json`.
- **Docs**
  - `docs/dual-mode.md` (routing, design system, SOS/settings reference).
  - `docs/android-native.md` (build path, permissions, hard limits).
  - `docs/testing-report.md` (what was run and what was not).
  - `README.md` and `AGENTS.md` updated for the dual-mode app.

## In progress

Nothing. The branch is feature-complete for what this environment can verify.

## Pending / blocked

1. **Android build (blocked by toolchain).** No JDK, Gradle, Android SDK or
   `adb` is installed, and no Gradle wrapper jar exists on this machine. The
   wrapper properties point at Gradle 8.11.1, but the wrapper cannot bootstrap
   itself without `gradle-wrapper.jar` (or an installed Gradle).
2. **Physical-device verification (blocked by hardware).** Real `ACTION_CALL`,
   ringing/answered callbacks, keypad acknowledgement, foreground service under
   screen lock, Doze, reboot and force-stop, vibration and audio output.
3. **Real SMS/voice provider (blocked by credentials).** No Twilio credentials
   are configured, so automatic alerts cannot be proven end to end. Test mode
   records the attempt instead of sending.
4. **Static export for offline packaging (not done).** The app builds an SSR
   bundle; the documented Android path loads the deployed https app. A separate
   static SPA export is not configured.
5. **Push / PR (not done).** The branch is local only. Do not rewrite published
   history (Lovable warning in `AGENTS.md`).

## Bugs found and fixed in this branch

| Bug | Fix |
| --- | --- |
| `/schedule` rendered the emergency chrome although it is reached from `/account` and the field guide | Removed it from the emergency prefixes; moved `modeForPath()` to `src/lib/mode.ts` and pinned it with `mode.test.ts` |
| Cancelling an SOS during the countdown left server-side alert escalation running | `AlertRecorder` now pairs the SOS session with the incident it created and calls `cancelDispatch` on an "I'm safe" cancel; the screen states that an already-sent message cannot be recalled |
| Settings "Manage" link wrapped as "Mana/ge" at 390 px | `.ll-set-row .ll-em-btn { flex: none; white-space: nowrap; padding-inline: 14px; min-height: 44px; }` |
| SOS screen opened scrolled away from the cancel button | `focus({ preventScroll: true })` plus an explicit `scrollTo(0)` |
| A quick tap on the SOS control did nothing but gave no feedback | Hold progress copy ("Keep holding…") before the threshold |

## Verification

| Command | Result |
| --- | --- |
| `npx tsc --noEmit` | pass (no output) |
| `npx vitest run` | **21 files / 185 tests pass** |
| `npm run build` | pass, Nitro Cloudflare output in `.output/` |
| `npx vite dev` + Playwright (installed Edge) | routes and SOS flow driven at 390 × 844 and 1265 × 900 |

Browser-verified: `/`, `/learn`, `/guide`, `/assistant`, `/emergency`,
`/settings`, `/contacts`, `/monitor`, `/schedule`; correct `data-mode`, no
document overflow, no console errors. SOS: quick tap does nothing; 1.9 s pointer
hold and 1.9 s Space hold open the session; countdown ticks; silence does not
cancel; cancel says "SOS cancelled. No call was placed."; the generic alarm
overlay stays suppressed; test mode shows `TEST SOS` and never dials.

Not verified: any Android build or device, real calls, ringing/connected
detection, escalation timing, background/locked-screen behaviour, audio output,
a live alert provider, and the SOS → `cancelDispatch` call against a real stored
incident (it needs a signed-in account with automatic alerts saved).

## Honest limitations

- A web page cannot dial silently or observe call state. The UI says so and
  never reports a call as connected.
- Public emergency numbers are never dialled automatically; they are shown for
  a manual `tel:` tap.
- Background monitoring is not guaranteed. Without the Android service, closing
  the tab ends the session; the UI states this.
- No code can survive force-stop, reboot, Doze or no signal; `docs/android-native.md`
  lists these.
- The app is not clinically reviewed, and the Hindi pack is machine-drafted.
- No new smartwatch, HealthKit or Health Connect claims were added.

## Exact next task

**Build and run the Android app on a real device.** On a machine with JDK 17,
Android SDK 35 and Gradle 8.11.1:

1. Install the Capacitor packages (`@capacitor/core`, `@capacitor/cli`,
   `@capacitor/android`) so `android/settings.gradle` can resolve
   `:capacitor-android`.
2. Point `capacitor.config.json` at the deployed https app (or add a static
   export) and run `npx cap sync android`.
3. `cd android && gradle wrapper --gradle-version 8.11.1 && ./gradlew assembleDebug`.
4. Install the APK on a phone and verify, in this order: runtime permissions,
   test-mode SOS (must not dial), real SOS to a test number, ringing/answered
   callbacks, escalation, then screen-lock and Doze behaviour.

Until that is done, treat every Android row above as **source only**.
