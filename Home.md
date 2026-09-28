# Candela wiki

_Current version: v1.15.0_
**Candela is [TechEmpower](https://techempower.org)'s accessible resource app.**
Browse free tech guides, connect with our peer-support Discord, dial 211 for local help — and listen to any of it through a neural-voice audiobook engine that reads everything aloud.

**Under the hood:** thirty-five fiction backends (Royal Road, GitHub, RSS / Atom feeds, local EPUB folders, local PDF files, on-device OCR, self-hosted Outline wikis, Memory Palace, Project Gutenberg, LibriVox, Archive of Our Own, Standard Ebooks, Wikipedia, Wikisource, Radio with 30k+ stations, Notion, Hacker News, arXiv, PLOS, Discord, Telegram, Palace Project, Slack, Matrix, reddit, Google News, Google Drive, your device calendar, Bookshare, the Epic & Prime Gaming free-game rotations, the in-app Candela Handbook, and Readability web articles); four in-process voice families (Piper, Kokoro, KittenTTS, Supertonic 3) with optional Azure HD cloud voices; AI chat per fiction across seven LLM providers with cross-fiction memory, function calling, and multi-modal image input; on-device Voice Notes (record → transcribe on-device → optional consent-gated AI summary); built for Android phones, tablets, and Wear OS.

📦 **Latest release:** [v1.15.0 — Infernal Nexus](https://github.com/techempower-org/candela/releases/tag/v1.15.0) — Candela in Spanish, a For you feed, Google Drive, and four playback fixes caught on the tablet.

📖 **Source:** [github.com/techempower-org/candela](https://github.com/techempower-org/candela) · **License:** GPL-3.0 · **Site:** [candela.techempower.org](https://candela.techempower.org)

---

## Pages

- **[Getting started](Getting-started)** — Install, sign-in, first listen
- **[Fiction sources](Fiction-sources)** — All thirty-five backends and their setup paths
- **[AI chat](AI-chat)** — Seven providers, grounding, recaps, sessions
- **[Voices](Voices)** — Piper, Kokoro, KittenTTS, Supertonic 3, Azure HD, voice library
- **[Voice catalog](Voice-catalog)** — Flat reference of all catalog entries
- **[Settings reference](Settings-reference)** — Every knob explained
- **[Architecture](Architecture)** — Fifty modules, plugin seam, data flow
- **[Building from source](Building-from-source)** — Toolchain, gradle, signing
- **[Troubleshooting](Troubleshooting)** — Sideload, voice download, BYOK setup, OAuth flow

<!-- AUTO-GENERATED: release-whats-new BEGIN (release-docs-sync.yml) -->
## What's new in v1.15.0

**Infernal Nexus.** Candela in Spanish, a For you feed, Google Drive, and four playback fixes caught on the tablet.

- **Candela speaks Spanish.** The first screen now asks "Choose your language · Elige tu idioma" and sets the matching content defaults (#1466). Settings, the reader, playback, the widget, Browse, the Library and chat are all translated into plain-language Latin-American Spanish: about 980 strings (#1763, #1767, #1772). **Settings → Appearance → Language** lets you choose System default, English or Español, whatever the device is set to (#1585). The benefits content's Spanish terminology is aligned to official CA and federal sources and is marked provisional until a native speaker reviews it (#1771).
- **For you feed.** Every unread item from what you follow, newest first, with no algorithm. Tap a card to hear it, and Candela carries on down the feed (#1675).
- **Google Drive, finished.** Sign in, choose files with the Google Picker, and listen to Docs, PDFs, EPUBs and text files with real chapters. Tokens refresh on their own, and you can disconnect (#1677). It degrades cleanly until the project's Google credentials are configured (#1792).
- **Your own Google News.** Build a feed from topics, places and searches, including Spanish editions (#1678).
- **Local Help (211).** A narrated directory of local services, such as food, housing, rent help and health care, from the 211 National Data Platform (#1465).
- **Learning paths.** Step-by-step courses built from TechEMPOWER Guides that remember what you've finished (#1464).
- **Read aloud on every benefits screen.** One big Read aloud / Stop reading control on the deadline keeper, fillable PDF, document wallet, household profile, screener, letter decoder and call cards (#1580).
- **Morning briefing, your way.** Pick the sources and how many items each gives. It builds itself every morning (#1467).
- **GitHub inbox narrator.** Your notifications and pull requests, read aloud. It's off by default; turn it on in Settings → Plugins (#1470).
- **Push to Candela** from a desktop or homelab. A URL or text you send shows up in your Library (#1469).
- **Highlights → Memory Palace.** Opt-in write-back of reader highlights (#1468).
- **Read aloud works on a fresh launch.** Before, it did nothing until a chapter had played once (#1776).
- **Playback keeps going to the next chapter.** A teardown after the last sentence was mistaken for a natural chapter end, so NEXT and chapter ends paused on the new chapter (#1786).
- **No false "Paused for a call."** The call banner no longer appears before Candela has even asked for audio focus (#1769).
- **Nav-rail taps from the reader work again.** The hidden audiobook pane was swallowing taps on Voices and the rest of the rail (#1787).
- **Kitten voices download again.** The v0.8 voice files were never uploaded; they are now, and a weekly check watches every voice URL (#1784).
- Voice notes transcribe multi-hour recordings without holding the whole file in memory, and ask before downloading the transcription model (#1669, #1657).
- Bookshare is ready for a partner key: prefixed ids, cursor paging and title metadata (#1462).
- **New sideload signing key.** Sideload APKs move from the public debug key to a private `candela-sideload` key using APK Signature Scheme v3 rotation, so existing installs upgrade in place (Android 9+) (#1756).
- Voice engines are plugins end to end. A scaffolded `@VoicePlugin` reaches the Voice Library, download, pooled playback, recap, export and prerender with no central edits (#1500, #1501).
- VoxSherpa-TTS v2.11.1 fixes a native use-after-free (#1762).
- A Translation parity CI gate fails on any English string without a Spanish counterpart (#1582). The Play AAB now carries native debug symbols (#1691). Ten library bumps land in one batch (#1758).
<!-- AUTO-GENERATED: release-whats-new END -->

## Recent v0.5 highlights

- **Cold launch 6.7 s → 0.8 s** on Galaxy Tab A7 Lite (v0.5.46 — R8 + Baseline Profile + `isDebuggable=false`).
- **Full PCM cache series** — streaming-tee, cache-hit playback, background pre-render, Settings UI, status icons (v0.5.47–v0.5.49).
- **Twelve a11y findings closed** (v0.5.43) — high-contrast brass-on-near-black theme, reduced-motion fold-in, TalkBack pacing.
- **Nav settled** — four-tab dock `{Playing · Library · Voices · Settings}` (v0.5.50 final, after v0.5.40 restructure).
- **Cross-device InstantDB sync** (v0.5.39+) — library, follows, positions, bookmarks, pronunciation, encrypted secrets.
- **KittenTTS lightest-tier voice family** (v0.5.36 — [#119](https://github.com/techempower-org/candela/issues/119)).

## Quick links

- [README](https://github.com/techempower-org/candela/blob/main/README.md)
- [Roadmap](https://github.com/techempower-org/candela/blob/main/docs/ROADMAP.md)
- [Open issues](https://github.com/techempower-org/candela/issues)
- [Releases](https://github.com/techempower-org/candela/releases)
- [GitHub Pages site](https://candela.techempower.org/)
