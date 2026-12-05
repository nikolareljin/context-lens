# Changelog

All notable changes are listed here. Versions follow [SemVer](https://semver.org/); tags carry the bare version (`0.1.0`).

## [Unreleased]

### Fixed

- Android and web, Strict: when the on-device model times out (it can take more than 15 s to load after being idle), the sentence is tried once more with a 45 s limit instead of ending as "gatekeeper: timed out". Nothing leaves the device in Strict, so the second try is safe. Balanced is not retried.
- The demo's personal-data line now carries a checkable fact next to the name and phone number ("Remind Mark at 555-0134 that bus fares here went up to 3 dollars."), so the card shows the clean question without them. Before, the line had no fact, and the model answered "no checkable claim".
- The one-line extension install prefers Google Chrome when it is installed: it opens Chrome's extensions page and prints the four clicks, so ContextLens stays in your usual Chrome, with Gemini Nano. Before, an installed Chromium won, and ContextLens was loaded only in the separate window the command opened, not in Chromium opened from the menu. In the Chromium-only case the command now says so and how to add it to the usual profile.

## [0.5.0] - 2026-11-20

A home page a first-time visitor can follow: run the demo step by step, try it live with an access code, install the extension.

### Changed

- The home page starts with three ways to try it: **Run the demo**, **Try it live** and **Get the extension**. A recorded run appears there once one exists.
- **Run demo** opens a full-page view from the top: each sentence of the demo appears in turn and opens step by step (local rules, the clean question, the personal-data check, the grounded check), with where it ran and where it stopped. Escape or **Close** stops the run and returns to the page.
- Connecting starts with one **Access code** field; your own project's config and the anonymous sign-in are under **Use your own Firebase project**. A web connect code can carry `anon=1`, so the anonymous sign-in needs no setting.

### Added

- A Chrome extension section on the home page: the one-line install for Linux, macOS and Windows with copy buttons, and the ZIP by hand in four steps; the **Add to Chrome** button appears once the Chrome Web Store listing is published.

## [0.4.0] - 2026-11-19

Ready for the Chrome Web Store: the upload package, the install options and the extension's privacy policy; link previews for the site.

### Added

- Link previews: the web companion and every docs page carry Open Graph and Twitter/X tags with a 1280×640 social card (`docs/assets/social-card.png`, source `social-card.svg`), each docs page with its own title and address.
- Chrome Web Store upload: packaging also writes `context-lens-extension-store.zip` (same files, manifest without the `key` that fixes the unpacked extension id; the store assigns its own), attached to every release.
- The extension guide lists the three ways to install (Chrome Web Store once published, one command, the ZIP by hand), and the privacy page has a section for the web companion and the extension, for the store listing to link to.

### Changed

- The extension's description fits the Chrome Web Store's 132 characters, enforced by a test.
- The extension package carries no address of a remote script: the build empties the Firebase SDK's list of Google scripts it may load (gtag, gapi, reCAPTCHA), none of which the extension uses, and packaging fails if one is found.
- The web companion's Balanced mode says what it sends: the sentence with its context (the sentences before it, date, area, topic) while Gemini Nano isn't ready in the browser.

## [0.3.0] - 2026-11-19

The Chrome extension: the web companion's demo in Chrome's side panel, installed with one command.

### Added

- Chrome extension: the web companion's live demo in Chrome's side panel (Manifest V3, the side panel permission only, no access to the pages you visit). Built from the same code (`./dev web extension`), with a fixed extension id, so its address and remembered project stay the same across installs. Extension pages send no referrer, so the extension needs an API key restricted by API rather than by website ([details](https://nikolareljin.github.io/context-lens/docs/web-setup/#restrict-the-api-key)). App Check's reCAPTCHA can't run in an extension, so a site key is refused there, and the package carries no App Check or Auth popup code. Every release attaches `context-lens-extension.zip` and its `.sha256`; packaging fails on a manifest that differs from `VERSION`, asks for more permissions, or on any Firebase key or remote script.
- One-command install: `scripts/extension-install.sh` (Linux, macOS) and `scripts/extension-install.ps1` (Windows) download the newest extension, check its SHA-256 and unpack it; with Chromium or Chrome for Testing they start it with the extension loaded in its own profile, otherwise they copy the folder path, open `chrome://extensions` and print the four clicks. [Install guide](https://nikolareljin.github.io/context-lens/docs/extension/).

## [0.2.0] - 2026-11-19

The web companion runs the same pipeline in Chrome, on a Firebase project the visitor connects. The APK carries the Android fixes below.

### Added

- Web companion live demo: type a sentence or run the Springfield demo, and the page runs the Android pipeline in Chrome (local rules, the gatekeeper on Gemini Nano through Firebase AI Logic, the personal-data check, the grounded check with Google Search), with the same cards, source pills, Search Suggestions and an egress ledger listing every request that left the browser, word for word. Strict mode by default; Balanced only with a project connected. The microphone stays off.
- Connect your own Firebase project on the page: paste the web config or a web connect code, confirm the named project, and disconnect at any time. The values are kept in the tab's memory only, or in that browser's storage when you tick **Remember on this device**. Without a project nothing leaves the browser and the cloud step offers a search instead. App Check (reCAPTCHA Enterprise, only for a remembered project, since its SDK stores a token) and anonymous sign-in (in memory only) only when the connected config asks for them. Disconnect and Clear stop queued and running sentences.
- Web companion groundwork: the local rules, the personal-data check, the gatekeeper and grounding parsers, the verdict rule and the date hints in TypeScript (`apps/web/src/domain/`), reading the same prompt files as the app and tested against the same evaluation set; CI runs the web tests when the evaluation set, the prompts or the Kotlin rules change.

### Fixed

- The date hints no longer crash on, misread or miss spellings such as "ſunday", "laﬆ week" or a no-break space inside "this week": the sentence is normalized (NFKC, plain spaces) before dates are looked for, in the app and in the web companion.
- Diagnostics → Test in cloud tries gemini-3.1-flash-lite first, like the fact check, instead of waiting up to 20 s for gemini-3.8-flash.

### Security

- The site has no build-time Firebase configuration any more (`VITE_FIREBASE_*` removed); CI fails the web build and the Pages deploy if the built output contains a Firebase API key, app id, project or storage host, or a reCAPTCHA site key, following symbolic links (`scripts/site-leak-check.sh`).
- The project id is kept as a masked repository secret, never a plain variable, so it cannot appear in Actions logs; the leak check, the deploy and distribution workflows and `./dev cloud github` use the secret.

## [0.1.1] - 2026-11-18

The app has no shared backend: out of the box it works on the phone alone, and the grounded cloud check runs in a Firebase project you connect in Settings. Replaces the withdrawn 0.1.0 APK.

### Added

- Settings → **Cloud check: your Firebase project**: import a `google-services.json` or type its project ID, app ID and API key, and the grounded check runs in that project, on its owner's quota and bill. The values stay in the app's private storage. [Setup guide](https://nikolareljin.github.io/context-lens/docs/own-project/).
- Connect with a code: `scripts/connect-qr.sh` makes a QR image and a text code outside any git checkout; in Settings, **Scan connect code** (Google's code scanner, no camera permission) or **Paste connect code** asks before connecting to the named project. The API key field is masked.
- Without a connected project the app is phone-only: the gatekeeper runs on the device even in Balanced mode, the cloud step is skipped with a card that says so and offers a search, the Diagnostics cloud test is off, and no anonymous sign-in is attempted. Crash reports are sent only from builds with a built-in project, never to a user's project.

### Security

- Public builds carry no Firebase project: CI debug APKs, release APKs and the published site use the placeholder configuration, and `./dev cloud github` no longer copies the Firebase configuration to the repository. The 0.1.0 APK was withdrawn because it carried the project configuration, and the project's API keys were replaced.

## [0.1.0] - 2026-11-17

The first release: the complete loop on Android, from speech on the phone to a grounded fact card, with the privacy firewall, diagnostics and the evaluation.

### Changed

- Gatekeeper prompt v2: the on-device model names the kind of sentence (`world`, small talk, request, opinion, personal) and the app treats a `world` sentence as a claim; myths, false statements and general knowledge count as claims, and the question restates the claim as a yes/no question. On the S26, claim recall went from 75% to 94% (precision 96% to 94%), with no personal data left in any question and a median of about 1.35 s instead of 1.8 s.

### Fixed

- With no network (airplane mode), the cloud step is skipped: the card says the phone is offline and offers a search of the clean question, and nothing is tried or recorded as sent. A call that loses the network stops before trying the next model, and its card says a request may have left, as the ledger shows. A Wi-Fi network without internet access is still tried and counted as sent. Before, both cloud models were tried and failed with "Something unexpected happened", and the ledger counted the question as sent.
- Cards and the Diagnostics call log name the on-device model for answers computed on the phone, instead of the cloud fallback model.
- Listening in Strict mode asks the phone's model again when Android refuses a sentence for its usage quota (after 5 s, then 15 s), with the wait shown on the card; Balanced mode is not retried, since that call may already have gone to the cloud.
- The on-device evaluation retries a call Android refused for its usage quota (after 5 s, then 15 s) instead of scoring it as a miss, and its summary lists failure reasons and the ids of claims answered "no claim".
- The personal-data check now recognizes a name after a family title with a possessive ("Aunt Rosa's house") and the name in an email address ("sam.rivera@…").
- The ledger counted refused cloud requests as not sent; it now reads "Clean questions answered" with the bytes that were sent.
- Docs pages lead back to the web app: the header logo and a first "App" entry in the navigation; the app header links Setup as well as Docs and Privacy.

### Added

- Leak checks before anything is published: `./dev scan` and CI run gitleaks (tree and history), foxguard (reviewed false positives ignored inline with the reason), and a personal-data check over the tree and every commit and file version in a pull request (email addresses, phone numbers, Firebase identifiers, coordinates and image metadata).
- Gatekeeper evaluation: 77 made-up sentences in `eval/utterances.yaml`; `./dev eval` checks the local rules, date hints and personal-data check against every one; Diagnostics → Run evaluation scores Gemini Nano on the device (claim precision and recall, references, personal data left and sent, latency) with nothing sent.
- Listening screen layout: a context bar with the Strict/Balanced chip, the date, area and topic; three counters for the session (sentences read only on the phone, raw text sent, claims checked in the cloud) kept by the pipeline for the session; each card in three stages (heard, clean question, grounded check), whose labels say when the cloud read the sentence in Balanced mode, with the reported inference source as a colored pill, resolved references as tags and a colored verdict badge; "Run demo" plays a scripted conversation set in a fictional Springfield through the real pipeline, each card marked "Demo input".
- Hybrid pipeline: Tier 0 rules drop obvious small talk; Gemini Nano on the phone writes one self-contained question with the place, date and topic resolved (Strict: on device only; Balanced: may fall back to cloud Gemini, recorded as raw text sent); a personal-data check withholds any question that still carries a name, phone, email, card, IBAN, SSN or street address from the sentence or the ones before it; switching to Strict also covers sentences already waiting; cloud Gemini with Google Search grounding returns the verdict with Google's Search Suggestions chip, and no web source means "not enough evidence"; when the cloud refuses for quota or billing, the card offers a search of the clean question in the browser instead. Versioned prompts; every request that leaves the phone is in the egress ledger with its exact text, including one stopped midway by Clear, and the counters come from it.
- Listening session: on-device speech recognition with a restart loop (the microphone stays off where on-device recognition is missing), typed sentences, a pinned topic, the last three sentences in memory, relative dates resolved to ranges, and "Set my area" with a bundled GeoNames city table (no geocoder).
- Diagnostics: on-device model status, download with progress and warm-up; test calls on the device and in the cloud that show where the answer was computed and find the working cloud model; a call log and a copyable report without account IDs or speech.
- Scripted setup: `./dev cloud` signs in once and sets up the Firebase project, apps, APIs, Firestore, authentication, reCAPTCHA Enterprise, App Check and the repository variables; `./dev phone` pairs a phone by QR code over Wi-Fi, checks it and registers its App Check debug token.
- Web companion scaffold (React, TypeScript, Vite, Tailwind) at the site root with the Android download and QR code; the docs move to `/docs/`; `./dev web`; Search Console ownership file.
- Install from a QR code: a fixed `context-lens.apk` on every release, the code on the site and README, and `scripts/phone-install.sh` for USB installs.
- Logo, adaptive launcher icon with a themed variant, hero image and social card; app and site palette from the logo.
- Android app foundation: Compose Material 3, Firebase AI Logic with the on-device artifact, App Check per build type, anonymous sign-in, Listen, Ledger and Diagnostics destinations.
- Repository tooling: `./dev` command, build/test/docs/release/deploy scripts, CI, documentation site on GitHub Pages, release pull requests with automatic tags, signed release workflow.
