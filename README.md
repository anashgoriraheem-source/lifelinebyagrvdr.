> **RC1 review build (2026-11-02): not approved for public/commercial release.** Read [RELEASE_CANDIDATE.md](./RELEASE_CANDIDATE.md) for implementation, evidence and go-live gates. Use the npm lockfile for this candidate; older setup/roadmap statements below are historical. No app was deployed during this review.

# Lifeline

Emergency-support and medical-literacy web app: SOS actions, consent-based
emergency contact workflows, phone motion monitoring while the page is open,
location sharing when chosen, and offline first-aid guidance. Lifeline does not
measure physiological readings or connect to smartwatches. Calls and messages
are subject to the user's settings and platform/provider availability; delivery
is never guaranteed. Sensor capabilities and limits are documented in
[docs/device-support.md](./docs/device-support.md).

This project was built with [Lovable](https://lovable.dev).

**Live app**: https://lifelinebyagrvdr.lovable.app

## Two modes

Lifeline now opens on a mode chooser:

- **Learning mode** (`/learn`) — a black-and-gold study space: the assistant,
  the first-aid field guide and the practice curriculum.
- **Emergency mode** (`/emergency`) — a high-contrast red SOS screen with a
  press-and-hold alarm, your trusted contacts, location status and settings.

The SOS countdown is 15 seconds by default and can be silenced without
cancelling. In a browser the countdown ends on a large dial button; in the
Android app (source in `android/`) a foreground service can place the call with
`ACTION_CALL` after explicit consent. A call is only reported as connected when
Android says so. Public emergency numbers are never dialled automatically.

Read [docs/dual-mode.md](./docs/dual-mode.md) and
[docs/android-native.md](./docs/android-native.md) first; the latter explains
why no APK is built in this workspace and what Android can still stop.

## Build with Lovable

Continue developing this project in the [Lovable editor](https://lovable.dev/projects/2183ada4-af48-4ee5-b473-dfcfb53c612f).

- **Ship faster**: describe what you want to build and Lovable handles the code.
- **Stay in sync**: every change made in Lovable is committed straight to this repository.
- **Full ownership**: this code is yours. Push to `main` on GitHub and your changes sync back into Lovable, ready for your next prompt.

## Development

Prefer working locally? You need Node.js and npm — [install with nvm](https://github.com/nvm-sh/nvm#installing-and-updating).

```sh
git clone <this-repository-url>
cd <repository-name>
npm i
npm run dev
```

## Environment and build

1. Copy `.env.example` to `.env` (or set the same variables in your hosting
   dashboard) and replace the placeholders. `VITE_*` values are public and end up
   in the browser bundle; the service-role key and every provider key stay
   server-side.
2. Install and run:

   ```sh
   npm ci          # or npm i
   npm run dev     # Vite dev server
   npm run build   # production build
   npm test        # vitest
   npm run typecheck
   ```

3. Google sign-in, email confirmation and password recovery need dashboard
   configuration (OAuth client, SMTP). See
   [docs/authentication.md](./docs/authentication.md). Without it the app still
   runs, and the Google button is disabled with a stated reason.
4. The AI assistant is off by default and answers from the curated library. To
   enable a model, set the server-only `LIFELINE_AI_*` variables described in
   [docs/ai-assistant.md](./docs/ai-assistant.md).
5. The Android project in `android/` is source-only in this workspace; see
   [docs/android-native.md](./docs/android-native.md) before attempting a build.
6. Release status, verified checks and remaining configuration are recorded in
   [LIFELINE_FINAL_RELEASE_STATUS.md](./LIFELINE_FINAL_RELEASE_STATUS.md).
