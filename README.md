# KJCS Academy

A responsive React + Vite mobile learning prototype for Kiffayat Jaffri Construction Services. Every fresh page load starts with onboarding, including previously visited browsers. Registration, sign-in and an OTP simulator lead into the academy. Learning progress remains saved locally; the signed-in session is not persisted across reloads. Certificate verification links remain directly accessible.

## Demo access

- Email: `learner@kjcs.demo`
- Password: `Learn@123`
- Sample mobile: `9876543210`
- OTP: `123456`

Choose **Use demo details** to fill a form. Registration uses a sample name/email and the displayed demo password, then verifies an OTP before returning to sign-in. The OTP inbox supports autofill, copying, six individual digits, paste, a resend countdown and expiry. No real messages are sent or real passwords saved. A registered sample email can also sign in with the displayed demo password.

## Run

```sh
npm install
npm run dev
```

Open the local URL printed by Vite. On Windows PowerShell, use `npm.cmd` if script execution policy blocks `npm.ps1`.

```sh
npm run build
npm run preview
```

Deploy the contents of `dist/` to any static host. Hash routing supports direct links without a server rewrite. The app has no backend and needs no secrets.

## Included

- Five-tab morphing navigation; four dashboard offers with automatic rotation, swipe, previous/next and pause.
- Original instructor reference used to generate the primary featured-course artwork, stored locally.
- Onboarding, simulated login/registration, OTP (`123456`), password reset and personalisation.
- Searchable 12-course catalogue, filters, free lesson previews, demo enrollment and checkout success/failure/retry.
- Local videos with native player controls and saved playback position; persistent lesson completion.
- PDF.js notes, SVG diagrams and drawings with zoom, pan, bookmarks and downloads.
- Timed sample MCQ assessment, actual score calculation, answer review, retakes and history.
- Certificates gated on all three lessons and a passing score of at least 36%, printable certificate and local QR verification.
- Course-aware simulated Claude tutor, structured answers and tables, attached study resources, source links, supplied diagrams, practice questions, saved conversations, streaming/stop, copy, regeneration and usage limits.
- Profile editing, preferences, subscription cancellation, purchase history, support request simulation, logout, account deletion and demo reset.

## Demonstration boundaries

Branding and all course records, prices, instructional media and certificates are provisional. The supplied videos are silent sample animations. The supplied three-question plumbing assessment is shared by demo courses. Other category-specific curricula need trainer approval. No real payments, authentication, notifications, support messages or AI calls occur. Language preference is stored; translation is not implemented. QR verification only resolves records in the issuing browser. Changing subscriptions does not simulate prorated billing. Session and account state are browser-local.

The primary promotional banner is generated artwork guided by the provided identity reference. Other course cards now use the four user-selected Pexels photos and the supplied site-plan PNG. Engineering and architecture carousel offers use these supplied photos. New onboarding illustrations and technical diagrams are integrated alongside the original SVG and PDF library. See `public/assets/SOURCE_CREDITS.md` for source mappings.

## Verification status

The latest asset, onboarding, tutor and profile revision was implemented without running tests or capturing screenshots, as requested. Earlier browser reports and screenshots in `docs/` describe the previous revision, not this one. The test harness still reflects that earlier entry flow and needs updating before a future authorised test run.

The browser harness is `tests/browser-check.mjs`. Start Vite, set `TEST_URL` if using a non-default port, then run `npm run test:browser`. For a preinstalled Chromium executable, set `PLAYWRIGHT_EXECUTABLE_PATH`; otherwise install the matching browser with `npx playwright install chromium`.

See `docs/TESTING_CHECKLIST.md`, `docs/browser-results.json`, `docs/SCREEN_MAP.md`, `docs/USER_FLOW.md`, `docs/ASSET_REGISTRY.md`, and the saved viewport screenshots.
