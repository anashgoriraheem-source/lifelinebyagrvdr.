# Lifeline — final release status

Last updated: 2026-11-29
Branch: `feature/dual-mode-android-sos`
Baseline commit: `808f922` ("chore: baseline import before dual-mode work")
Release commit: `e6e1d00` ("feat: dual-mode Lifeline with real SOS workflow and Android source")
plus the uncommitted auth/AI/documentation pass described below.
Nothing has been pushed. Published history has not been rewritten.

This file is the single record of what is finished, what is implemented but
waiting for credentials, and what could not be done in this environment. Every
"done" row below has a command or a browser check behind it; rows without one
are marked as unverified.

---

## 1. What this release contains

Lifeline is one repository with **two separate experiences** that share the
backend, the Supabase project and the deployment config:

| Experience | Routes | Look | Chrome |
| --- | --- | --- | --- |
| Learning | `/learn`, `/guide`, `/assistant`, `/practice`, `/account`, `/schedule`, `/terms`, `/preparedness`, `/translate` | Premium black/gold, following `draft UI lifeline.pdf` pages 2–4 | `LearnChrome` |
| Emergency | `/emergency`, `/monitor`, `/contacts`, `/alerts`, `/settings` | Plain high-contrast black/red, large targets, no decoration | `EmergencyChrome` |
| Chooser | `/` | Two doors, no navigation | none |

`src/lib/mode.ts` decides the mode from the path (`modeForPath()`), `Nav.tsx`
sets `data-mode` on `<html>`, and `mode.test.ts` pins the routing. The original
open-book + graduation-cap logo at `public/brand/lifeline-mark.png` is used
unmodified — it is the PDF crop, not a redrawn or generated asset.

---

## 2. The thirteen requested points

| # | Requirement | Status | Evidence / limit |
| --- | --- | --- | --- |
| 1 | Preserve the existing project and working features | **Done** | No migration, API route, table or deploy config was deleted. `npm run build` passes; the existing vitals, contacts, alerts, map, calendar, practice and field-guide surfaces still build and render. |
| 2 | Two independent experiences with their own dashboards and navigation | **Done (web)** | `LearnChrome` / `EmergencyChrome`, `modeForPath()`, `mode.test.ts`; both modes rendered at 390 px and 1265 px in Edge. |
| 3 | Premium black/gold learning UI per `draft UI lifeline.pdf` | **Done** | `/learn`, `/guide`, `/assistant` rebuilt on the reference layout; design tokens in `src/styles/lifeline.css` (`.ll-learn`). |
| 4 | High-contrast black/red emergency UI, large controls, no decoration | **Done** | `/emergency`, `/settings`, `EmergencyChrome`; `.ll-em` tokens; no motion or illustration in emergency mode. |
| 5 | Keep the original logo exactly | **Done** | `public/brand/lifeline-mark.png` untouched; `BrandMark` does not recolour or replace it. Illustrations are PDF crops, no generated art. |
| 6 | Press-and-hold SOS; a tap does nothing | **Done** | `PressHoldSos.tsx`, 1.6 s hold for pointer and keyboard; both paths driven in the browser. A quick tap only shows "Keep holding…". |
| 7 | Configurable countdown, 15 s default, alarm and vibration, mute without cancelling | **Done (code)** | `emergencySession.ts` uses an absolute deadline (never a tick count), clamped 5–60 s. `siren.ts` has independent sound and vibration switches. "Silence alarm" observed without ending the session. Headless browser has no audible output, so the sound itself was not heard. |
| 8 | Cancel an SOS safely | **Done** | Cancel shows "SOS cancelled. No call was placed." and now also stops server-side escalation through `AlertRecorder`'s `cancelDispatch`. Copy states that an already-sent message cannot be recalled. |
| 9 | Real contact-calling workflow with honest results | **Partial — hardware-bound** | Web opens the dialler and records `manual`; it never reports a call as connected. The native `ACTION_CALL` path and `PHONE_STATE` acknowledgement exist in `android/` but are unbuilt and untested on a device. |
| 10 | Real Google sign-in, no fake Google login | **Implemented, awaiting credentials** | Real Supabase OAuth (`signInWithOAuth`) + PKCE callback at `/auth/callback`. `GET /api/auth/config` probes the provider; with no credentials it returns `google: false` and the button is **disabled with a stated reason**. No fake flow exists anywhere. Setup: `docs/authentication.md`. |
| 11 | Email verification for password accounts | **Implemented, awaiting SMTP** | `emailRedirectTo` → `/auth/callback`, resend on the verify screen, and an "Email not verified" banner on `/account` with a working resend (`AccountSync` sets `userEmailVerified` from `email_confirmed_at`). The local GoTrue sandbox auto-confirms and has no SMTP, so the mail round-trip is unverified. |
| 12 | Real AI assistant through a secure backend, no key in the frontend | **Implemented and gated, unverified live** | `src/lib/aiProvider.server.ts` makes an OpenAI-compatible HTTPS call with a 25 s timeout; the key is read only server-side and never logged or returned. Off unless `LIFELINE_AI_ENABLED=1` plus URL/key/model. Personal context and images each need their own opt-in flag. Failures and filtered output fall back to the curated library answer. No provider is configured here, so no live model call has happened. |
| 13 | Every control works; no placeholders | **Done where reachable** | Buttons either perform their action or state why they cannot (provider missing, permission denied, no device). No toast-only stubs: CSV export writes a real file, the calendar writes rows, alerts create incidents, the map uses real tiles. |

---

## 3. Classification of every feature

### 3.1 Verified in this environment

| Area | What was actually run |
| --- | --- |
| Type check | `npx tsc --noEmit` — clean |
| Unit/integration tests | `npx vitest run` — **23 files / 201 tests pass** |
| Production build | `npm run build` — succeeds, Nitro Cloudflare output |
| Lint (changed files) | `npx eslint` on every file touched in this pass — clean (the repo has older unformatted files; only new/changed files were formatted) |
| Mode routing | `/`, `/learn`, `/guide`, `/assistant`, `/account`, `/emergency`, `/settings`, `/contacts`, `/monitor`, `/schedule` — correct `data-mode`, no document overflow, no console errors at 390 px and 1265 px |
| SOS web flow | quick tap does nothing; 1.9 s pointer hold and 1.9 s Space hold open the session; countdown ticks; silence does not cancel; cancel reports no call; generic alarm overlay stays suppressed; test mode shows `TEST SOS` and never dials |
| Alert incident path (earlier pass, throwaway account, deleted afterwards) | consent recorded, settings saved, test alert produced one incident + one SMS and one call attempt stored as `Test only — not sent`, blocked reason shown, timeline present; a real SOS press created one non-demo incident with both channels `simulated`; anonymous reads of `alert_events` denied; `/api/alerts/tick` and the Twilio callbacks return 503 without credentials |
| Assistant without a provider | answers come from the curated library; the UI says no language model is configured; disclaimer present |
| Auth error handling | provider errors mapped to actionable copy; raw provider message behind a disclosure, never shown as success |

### 3.2 Implemented, awaiting external configuration

| Item | What is missing | Where the exact steps are |
| --- | --- | --- |
| Google sign-in | Google Cloud OAuth client + Supabase provider enablement. Without them the button is disabled. | `docs/authentication.md` §Google sign-in |
| Email verification / recovery | Custom SMTP and "Confirm email" in Supabase. The sandbox has `mailer_autoconfirm` and no SMTP. | `docs/authentication.md` §Production email configuration |
| Generative assistant | `LIFELINE_AI_ENABLED=1`, `LIFELINE_AI_API_URL`, `LIFELINE_AI_API_KEY`, `LIFELINE_AI_MODEL` on the server | `docs/ai-assistant.md` |
| Automatic SMS / automated calls | Twilio SID, auth token, sender, public base URL, tick secret, test phone | `AGENTS.md` §Automatic emergency alerts |
| Background escalation with no page open | A scheduled job calling `POST /api/alerts/tick` with `x-alert-tick-secret` | same |

### 3.3 Blocked in this environment

| Item | Why |
| --- | --- |
| Android APK/AAB | No JDK, no Gradle distribution or wrapper jar, no Android SDK, no `adb`, no Docker on this machine. `android/` is source-complete but never compiled. |
| Any physical-device behaviour | No phone. Real `ACTION_CALL`, ringing/answered callbacks, keypad acknowledgement, foreground service under screen lock, Doze, reboot, force-stop, vibration and audio are all unverified. |
| A live signed-in SOS → `cancelDispatch` run | No local Supabase/Docker stack and no hosted credentials here, so the cancel-escalation path was typechecked and unit-tested but not driven against a stored incident in this pass. |
| Live model answers | No provider credentials; all provider tests mock `fetch`. |
| Push / PR | Deliberately not done; the branch is local. `AGENTS.md` warns against rewriting published history. |

---

## 4. What changed in this pass (auth + assistant)

### Authentication

- `src/components/SignInPanel.tsx` — Google button only when the probe reports
  the provider; disabled state explains why; email sign-in, registration,
  verification, resend and recovery all wired to the real client.
- `src/routes/auth.callback.tsx` — exchanges the PKCE code, follows a validated
  internal `next`, classifies expired links.
- `src/routes/api/auth/config.ts` — server-side capability probe; returns
  booleans only, never a key.
- `src/components/AccountSync.tsx` — sets `userEmailVerified` from
  `email_confirmed_at`; resets account state on sign-out.
- `src/lib/store.ts` — new `userEmailVerified` field.
- `src/routes/account.tsx` — verified / unverified banner with a working resend.
- `src/i18n/messages/account.ts`, `en.ts`, `packs.ts` — `account.verifiedEmail`,
  `account.unverifiedEmail`, `account.verifyBannerBody` in English and Hindi;
  the overclaiming `chat.unavailable` copy corrected.

### Assistant

- `src/lib/aiProvider.server.ts` — real OpenAI-compatible provider: config
  gate, endpoint normalisation, HTTPS enforcement (localhost exception), bearer
  auth, 25 s timeout, mapping of 401/403/429/5xx/empty/network failures, response
  length cap, key never logged or returned.
- `src/lib/knowledge.ts` — `buildModelContext()` (emergency-first system prompt,
  language, curated guide + sources, unverified records marked) and
  `unacceptableModelAnswer()` (rejects doses, "you have …" diagnosis, clinician
  impersonation, placeholders, very short text).
- `src/lib/assistant.functions.ts` — personal context redacted unless
  `LIFELINE_AI_ALLOW_PERSONAL_CONTEXT=1`; images dropped unless
  `LIFELINE_AI_ALLOW_IMAGES=1`; rejected or failed answers fall back to the
  library answer with the reason stated.

### Documentation

- `docs/authentication.md` — exact Google OAuth and SMTP setup, troubleshooting,
  and an explicit "what is not verified" section.
- `docs/ai-assistant.md` — provider variables, request shape, safety behaviour,
  tests, and the clinical-review requirement.
- `AGENTS.md` — assistant section updated to describe the optional gated model
  instead of "curated only".

### Files touched (this pass)

```
AGENTS.md
src/components/AccountSync.tsx
src/i18n/messages/account.ts
src/i18n/messages/en.ts
src/i18n/messages/packs.ts
src/lib/aiProvider.server.ts
src/lib/assistant.functions.ts
src/lib/knowledge.ts
src/lib/store.ts
src/routes/account.tsx
docs/ai-assistant.md            (new)
docs/authentication.md          (new)
src/lib/aiProvider.test.ts      (new)
src/lib/knowledgeModel.test.ts  (new)
LIFELINE_FINAL_RELEASE_STATUS.md (new, this file)
```

The dual-mode, SOS, settings, native bridge, Android source and earlier docs
landed in `e6e1d00`; see `LIFELINE_DEVELOPMENT_STATUS.md` for that list.

---

## 5. Test coverage added

- `src/lib/aiProvider.test.ts` — disabled unless the flag is exactly `1`;
  endpoint normalisation; HTTPS enforcement with the localhost exception; flags
  default false; bearer header, model and body; 401/403, 429, 5xx, empty,
  timeout and network-error mapping; no key leakage; response cap.
- `src/lib/knowledgeModel.test.ts` — prompt contains the safety rules, language,
  guide and sources; no invented personal data; supplied records marked
  unverified; filter accepts ordinary first-aid text and rejects doses,
  diagnosis, impersonation and placeholders.
- `src/lib/mode.test.ts` — mode routing, including `/schedule` as learning.

Suite total after this pass: **23 files / 201 tests, all passing.**

---

## 6. Honest limitations

- A web page cannot dial silently or observe call state. The UI says so and
  never reports a call as connected; public emergency numbers are never dialled
  automatically and are shown for a manual `tel:` tap.
- Without the Android foreground service, closing the tab ends the session. No
  code can survive force-stop, reboot, Doze or no signal; `docs/android-native.md`
  lists each.
- Automatic SMS/calls are not configured here. Test mode stores the attempt as
  `simulated` / `Test only — not sent` and never contacts a real number.
- The rate limiter is in-process and ignores spoofable forwarded IPs; a
  production deployment needs an edge limiter as well.
- The assistant filter is a conservative backstop, not clinical review. Enabling
  generative answers in a real product needs a named clinical reviewer and a
  data-processing agreement.
- The app is not clinically reviewed. The Hindi pack is machine-drafted and the
  language picker says so. Surfaces outside the catalogue (home copy, readings
  detail, emergency overlay) are still English-only.
- No smartwatch, HealthKit or Health Connect claims were added.

---

## 7. What a release owner must do next

1. **Supabase / Google** — follow `docs/authentication.md`: create the Google
   OAuth client, enable the provider, set Site URL and redirect URLs, then
   confirm `GET /api/auth/config` reports `"google": true` and a real Google
   account signs in.
2. **SMTP** — configure custom SMTP and enable "Confirm email"; sign up with a
   real address and open the confirmation link.
3. **AI (optional)** — set the four `LIFELINE_AI_*` server variables, decide on
   the personal-context and image flags, and have a clinician review the
   generated output before enabling it for the public.
4. **Twilio** — supply the credentials and a test destination, then run a test
   alert and a real SOS to that number.
5. **Scheduler** — add a cron/job that calls `POST /api/alerts/tick` so
   escalation continues with no browser open.
6. **Android** — on a machine with JDK 17, Android SDK 35 and Gradle 8.11.1:
   install the Capacitor packages, point `capacitor.config.json` at the deployed
   https app, `npx cap sync android`, `gradle wrapper --gradle-version 8.11.1`,
   `./gradlew assembleDebug`, then verify on a phone in this order: runtime
   permissions, test-mode SOS (must not dial), real SOS to a test number,
   ringing/answered callbacks, escalation, screen lock and Doze.
7. **Deploy** — the branch is local. Push only after the checks above, and do not
   rewrite history that Lovable has already published.

Until steps 1–6 are completed, treat Google sign-in, email verification, live
model answers, live SMS/calls and every Android row as **awaiting configuration
or unverified**, not as working.
