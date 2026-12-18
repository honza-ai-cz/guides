# Sources for the Opensky setup guide

Pages: `opensky/index.html` (Czech, primary) and `en/opensky/index.html` (English copy, paused). The claims below
are the same on both unless the section "Czech page only" says otherwise. All sources were checked on **2026-12-17** (UTC), against Opensky v0.9.0
(released 2026-12-17T10:25:58Z). Opensky's own files are quoted from the `v0.9.0` tag unless a line says `main`.
Nothing was downloaded, installed or run. Every step comes from the documentation, not from our own test.

Short names for the sources used below:

| Name | URL |
|---|---|
| README | https://github.com/saadkamal/opensky/blob/v0.9.0/README.md |
| REL-0.9 | https://github.com/saadkamal/opensky/releases/tag/v0.9.0 (release notes and file list, read through the GitHub releases API) |
| REL-0.8 | https://github.com/saadkamal/opensky/releases/tag/v0.8.0 |
| README-0.7 | https://github.com/saadkamal/opensky/blob/v0.7.0/README.md |
| FLOWS | https://github.com/saadkamal/opensky/blob/v0.9.0/design/FLOWS.md |
| SCREENS | https://github.com/saadkamal/opensky/blob/v0.9.0/design/SCREENS.md (plus the screen images `design/screens/win-ai.jpg` and `key-google.jpg` on `main`) |
| SETUP-JS | https://github.com/saadkamal/opensky/blob/v0.9.0/app/setup.js (button labels in the shipped setup) |
| PKG | https://github.com/saadkamal/opensky/blob/v0.9.0/package.json |
| LINUX | https://github.com/saadkamal/opensky/blob/v0.9.0/docs/linux.md |
| FASTVOICE | https://github.com/saadkamal/opensky/blob/v0.9.0/docs/fast-voice.md |
| SECURITY | https://github.com/saadkamal/opensky/blob/v0.9.0/SECURITY.md |
| API | https://api.github.com/repos/saadkamal/opensky (stars, licence) |
| G-PRICE | https://aistudio.google.com/docs/pricing (Gemini 4 Live section) |
| G-KEY | https://aistudio.google.com/docs/api-key (redirected from ai.google.dev/gemini-api/docs/api-key) |
| G-TERMS | https://ai.google.dev/gemini-api/terms (redirects to aistudio.google.com/docs/terms) |
| G-TROUBLE | https://aistudio.google.com/docs/troubleshoot-ai-studio |
| G-REGIONS | https://aistudio.google.com/docs/available-regions (redirected from ai.google.dev/gemini-api/docs/available-regions) |
| G-LANG | https://aistudio.google.com/docs/live-api/capabilities#supported-languages |
| PHRASES | https://github.com/saadkamal/opensky/blob/v0.9.0/app/phrases.json |
| MS | https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/get-filehash |

## Claims on the page

| # | Claim on the page | Source | Checked |
|---|---|---|---|
| 1 | Opensky is free and open source, for Windows, Mac and Linux; it works by voice or text and can open apps, point to buttons, click, scroll and type | README, line 7 ("a free AI desktop agent for macOS, Windows and Linux…") | 2026-12-17 |
| 2 | Hero picture: the maker's demo, where Opensky was asked to find a pink instant camera and add it to the cart; recorded on Linux with ChatGPT. "Image: Opensky" | README "Shopping by voice"; still taken from the maker's demo film (https://saadkamal.github.io/opensky/demo/shopping.mp4), cropped | 2026-12-17 (frame from 2026-12-16) |
| 3 | GitHub stars: 4,100+ (Dec 17, 2026). Exact value 4,108 at 2026-12-17T12:06Z (4,088 at 11:51Z), rounded down | API | 2026-12-17 |
| 4 | MIT licence | API (`license.spdx_id = MIT`); README "License" | 2026-12-17 |
| 5 | Platforms: Windows x64, Mac with Apple silicon, Linux x64 | REL-0.9 download table and assets; README "Download" | 2026-12-17 |
| 6 | Latest version 0.9.0, released Dec 17, 2026 | REL-0.9 (`published_at` 2026-12-17T10:25:58Z); `/releases/latest` = v0.9.0 | 2026-12-17 |
| 7 | Made by Saad Kamal and contributors | README ("Copyright 2026 Saad Kamal and Opensky contributors") | 2026-12-17 |
| 8 | On Mac and Windows, speech recognition comes with the app and runs on your computer; on Linux, Gemini Live hears your voice directly | REL-0.9 "Speak right away"; README "Voice is included on Mac and Windows" and "On Linux, add Whisper yourself or let an AI that understands speech hear you" | 2026-12-17 |
| 9 | The Google key connects Gemini Live, which listens and sees your screen while you talk | README "Choose a connection" (API key · Google: "Starts with Gemini 4 Live, which streams your voice and screen while you talk"); FASTVOICE | 2026-12-17 |
| 10 | Gemini 4 Live input and output are "free of charge" on the Gemini API free tier ($0) | G-PRICE (Free Tier column) | 2026-12-17 |
| 11 | You need a Google account; Google requires you to be 18 or older | G-TERMS "Age Requirements"; G-TROUBLE (age check is on the Google Account) | 2026-12-17 |
| 12 | Download only from the official release page; file names and sizes 187 MB / 192 MB / 131 MB; portable ZIP, Mac ZIP, tar.gz alternatives | REL-0.9 assets (sizes 187,201,912 / 192,217,465 / 131,102,493 bytes, rounded) | 2026-12-17 |
| 13 | The Mac and Windows downloads are signed; Apple notarized the Mac app | REL-0.9 ("The Mac and Windows downloads are signed, and Apple notarized the Mac app and disk image") | 2026-12-17 |
| 14 | Optional check: compare SHA-256 with SHA256SUMS; Linux command `sha256sum --check --ignore-missing SHA256SUMS` | REL-0.9 (SHA256SUMS link); LINUX section 2 | 2026-12-17 |
| 15 | Optional check: Windows PowerShell `Get-FileHash … -Algorithm SHA256` | MS | 2026-12-17 |
| 16 | Optional check: Windows signer "Monstar Lab Pte Ltd", the publisher name in Opensky's build settings | PKG `build.publish.publisherName`. The *Properties → Digital Signatures* path is standard Windows, not from the repo | 2026-12-17 |
| 17 | Windows: run Setup; it installs for your Windows user. Portable ZIP: extract the whole folder and open `Opensky.exe` | README "First launch" column; PKG `nsis.perMachine: false`, `oneClick: true` | 2026-12-17 |
| 18 | If Smart App Control is on, leave it on | README ("Leave Smart App Control enabled on Windows"); REL-0.8 | 2026-12-17 |
| 19 | Mac: open the DMG and drag Opensky to Applications | README "First launch" column | 2026-12-17 |
| 20 | Linux: install the desktop tools first (`xdotool` on X11), then `chmod +x` and run the AppImage | README; LINUX sections 1 and 2 | 2026-12-17 |
| 21 | First launch: press "Set up Opensky"; setup turns on the microphone and asks you to say "Scroll down" | SETUP-JS ("Set up Opensky"; scroll phrase "Scroll down"); FLOWS sections 1–2 | 2026-12-17 |
| 22 | Windows shows no microphone prompt, so listening starts right away; no extra permission step | FLOWS ("Windows doesn't, so listening starts at once"; "Windows has no `access` step") | 2026-12-17 |
| 23 | macOS asks once for the microphone (Allow); then asks you to allow "Click and type" and "See your screen"; "Open System Settings", drag Opensky into each list; Opensky may restart itself once | FLOWS sections 2 and 4; SETUP-JS (row labels, "macOS asks you to allow two things. Drag Opensky into each list") | 2026-12-17 |
| 24 | Linux may show one "Share your screen" dialog: pick a screen, turn on remote interaction, press Share | SETUP-JS (non-Mac access text); SCREENS `linux-share` | 2026-12-17 |
| 25 | "Decide later" skips choosing an AI; older versions called it "Skip for now" | README ("press **Decide later** and finish"); SETUP-JS; README-0.7 ("choose **Skip for now**") | 2026-12-17 |
| 26 | Open the bar with Ctrl + Space (⌃ Space on a Mac); `label Hello` shows a label; `open downloads` opens Downloads; both run on your computer, no account or key; also `scroll down`, `zoom in`, `next tab` | README "Try it without an account or API key", "Quick start", "Local commands" | 2026-12-17 |
| 27 | Get the key at aistudio.google.com/apikey; new users get a project and a key after accepting the terms; otherwise create one on the API Keys page | README (links aistudio.google.com/apikey); G-KEY "Default project", "Importing projects" | 2026-12-17 |
| 28 | Treat the key like a password | G-KEY "Security and secret management" | 2026-12-17 |
| 29 | Creating a key means accepting Google's Gemini API terms | G-KEY ("after you accept the Terms of Service"); G-TERMS | 2026-12-17 |
| 30 | In setup: Choose your AI → Use an API key → paste; Opensky recognizes Google and suggests Gemini 4 Live; Continue saves the key encrypted and makes one small test request | README "Quick start" table; FLOWS section 3 "API key"; SCREENS `key-google`; SETUP-JS ("Use an API key", "Paste your API key") | 2026-12-17 |
| 31 | After setup: Settings → Your AI; the Live conversation switch is there | README "Choose a connection" and "Signing in, changing models…" | 2026-12-17 |
| 32 | Ctrl + Space or "Ask Opensky" from the tray or menu bar; press the microphone and talk | README "Quick start" | 2026-12-17 |
| 33 | Say "Point to the Search button."; Opensky marks the button and can press it for you | README ("Try 'point to the Search button.'"; FAQ "Can I ask Opensky to show me where to click?") | 2026-12-17 |
| 34 | Example request "Turn on dark mode." | FLOWS section 6 (first practice task) | 2026-12-17 |
| 35 | Before it sends, buys, deletes, moves or records something, Opensky shows what it's about to do; say or press Allow; Stop or Esc ends it; Settings → Ask before → Every click and keystroke | README "When does it ask first?", IMPORTANT box, Esc paragraph; REL-0.9 "Fewer questions" | 2026-12-17 |
| 36 | A live conversation shares your microphone and main screen with Google until you press Stop, even while quiet; close private windows first | README IMPORTANT box; FASTVOICE | 2026-12-17 |
| 37 | On the free tier, Google may use what you send to improve its products; in the EEA, Switzerland and the UK, the paid-tier data terms apply to free use too | G-PRICE ("Used to improve our products: Yes" on the Free Tier); G-TERMS ("If you're in the European Economic Area, Switzerland, or the United Kingdom…"); SECURITY | 2026-12-17 |
| 38 | "Keep it on this PC/Mac": free and private after one 1.9 GB download | README "Quick start" table and FAQ "Can voice control work offline?" | 2026-12-17 |
| 39 | Check for updates from the tray or menu bar; Opensky asks before it downloads and before it restarts | README "Updates" | 2026-12-17 |
| 40 | Windows blocked at startup: 0.8.0 started signing the extra files it loads; run the latest installer or extract the entire ZIP into a fresh folder; leave Smart App Control enabled; issue #110 | REL-0.8 "If Windows blocked Opensky at startup"; issue https://github.com/saadkamal/opensky/issues/110 (still open on 2026-12-17) | 2026-12-17 |
| 41 | Microphone refused → Settings → Access → Microphone; nothing heard → check the selected microphone; you can type instead | README; FLOWS section 2 ("Nothing is heard for 8 seconds", "Type instead") | 2026-12-17 |
| 42 | Key not accepted → Opensky names the service; a new Google key can take about a minute to work | FLOWS "Key not accepted"; G-KEY ("Newly created authorization keys can take up to one minute to activate") | 2026-12-17 |
| 43 | Shortcut taken → Settings → Shortcut, or Ask Opensky | README "Quick start" | 2026-12-17 |
| 44 | macOS shows it as allowed but it doesn't work (often after an earlier copy) → 0.9.0 notices and helps fix it | REL-0.9 "Permissions that stick on a Mac" | 2026-12-17 |
| 45 | "Invalid capture constraints" on Windows is fixed in 0.9.0 | REL-0.9 "Screen sharing on Windows" | 2026-12-17 |
| 46 | From 0.8.0 or earlier: keys and settings stay; Settings → More → Set up again | README "Updating from 0.8.0 or earlier?" | 2026-12-17 |
| 47 | FAQ and bug report links | README | 2026-12-17 |
| 48 | Independence line, "Last updated" date, Honza is a drawn avatar of the author | our own statements | 2026-12-17 |

## Not claimed (unknown or not checked)

- What Windows SmartScreen or macOS Gatekeeper shows on first launch of 0.9.0. The repo doesn't say, so the page doesn't either.
- Rate limits of the Gemini 4 Live free tier.
- Minimum Windows, macOS or Linux versions.
- Whether the release binaries match the source code (no build provenance; see the maker's release process).
- Our own test of Opensky: none. The page describes the maker's documented setup, not our result.
- The licence of the maker's demo film behind the hero still (the repo's MIT licence covers the code).

## Czech page only

| # | Claim on the Czech page | Source | Checked |
|---|---|---|---|
| C1 | Czechia is on the list of countries where the Gemini API and Google AI Studio are available | G-REGIONS: the list under "The Gemini API and Google AI Studio are available in the following countries and territories" includes "Czech Republic" | 2026-12-17 |
| C2 | Gemini 4 Live is "Free of charge" on the free tier (input and output) | G-PRICE. The page shows no regional exception for the Free Tier | 2026-12-17 |
| C3 | For users in the EEA (Czechia included), Switzerland and the UK, the paid-service data terms apply to free use too | G-TERMS: "If you're in the European Economic Area, Switzerland, or the United Kingdom, the terms under 'How Google uses Your Data' in 'Paid Services' apply to all Services, including Google AI Studio and unpaid quota in the Gemini API, even though they are offered free of charge." This replaces claim 37's "may use what you send to improve its products", which applies outside those regions | 2026-12-17 |
| C4 | Google lists Czech among the languages Gemini 4 Live supports | G-LANG: "`gemini-live-1`, `gemini-4-live`, and previous turn-based Live API models support 70+ languages", table row "Czech \| `cs`" | 2026-12-17 |
| C5 | The example commands are in English, as the Opensky author gives them | README; FLOWS | 2026-12-17 |
| C6 | The app is in English (button names kept in English with a Czech gloss) | README "Use your language": the app includes English, Korean, Simplified and Traditional Chinese | 2026-12-17 |

Czech speech, not claimed on the page:
- How well Opensky handles Czech speech end to end is UNKNOWN. It isn't documented, and we haven't tested it.
- Opensky's own Whisper language test (docs/benchmarks/whisper.md) covers 12 languages and doesn't name Czech.
- PHRASES does contain Czech built-in phrases (for example "Přejdi dolů" for scroll down), and the repo has a Czech
  README translation (docs/languages/cs.md, AI-assisted, "Native speakers haven't checked the new sentences yet",
  REL-0.9). The page doesn't rely on either.
- G-TERMS also says the Gemini API is "for developers building with Google AI models for professional or business
  purposes, not for consumer use". The page links the terms but doesn't restate this. The owner decides.
