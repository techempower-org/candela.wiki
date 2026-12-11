# Candela wiki

_Current version: v1.17.3_
**Candela is [TechEmpower](https://techempower.org)'s accessible resource app.**
Browse free tech guides, connect with our peer-support Discord, dial 211 for local help — and listen to any of it through a neural-voice audiobook engine that reads everything aloud.

**Under the hood:** forty-seven fiction backends (Royal Road, GitHub, RSS / Atom feeds, local EPUB folders, local PDF files, on-device OCR, self-hosted Outline wikis, Memory Palace, Project Gutenberg, LibriVox, Archive of Our Own, Standard Ebooks, Wikipedia, Wikisource, Radio with 30k+ stations, Notion, Hacker News, arXiv, PLOS, Discord, Telegram, Palace Project, Slack, Matrix, reddit, Google News, Google Drive, your device calendar, Bookshare, the Epic & Prime Gaming free-game rotations, the in-app Candela Handbook, and Readability web articles); four in-process voice families (Piper, Kokoro, KittenTTS, Supertonic 3) with optional Azure HD cloud voices; AI chat per fiction across seven LLM providers with cross-fiction memory, function calling, and multi-modal image input; on-device Voice Notes (record → transcribe on-device → optional consent-gated AI summary); built for Android phones, tablets, and Wear OS.

📦 **Latest release:** [v1.17.3 — Talk to Candela, hands free](https://github.com/techempower-org/candela/releases/tag/v1.17.3) — A voice loop you start from a Quick Settings tile or a headset double press.

📖 **Source:** [github.com/techempower-org/candela](https://github.com/techempower-org/candela) · **License:** GPL-3.0 · **Site:** [candela.techempower.org](https://candela.techempower.org)

---

## Pages

- **[Getting started](Getting-started)** — Install, sign-in, first listen
- **[Fiction sources](Fiction-sources)** — All forty-seven backends and their setup paths
- **[AI chat](AI-chat)** — Seven providers, grounding, recaps, sessions
- **[Voices](Voices)** — Piper, Kokoro, KittenTTS, Supertonic 3, Azure HD, voice library
- **[Voice catalog](Voice-catalog)** — Flat reference of all catalog entries
- **[Settings reference](Settings-reference)** — Every knob explained
- **[Architecture](Architecture)** — Sixty-five modules, plugin seam, data flow
- **[Building from source](Building-from-source)** — Toolchain, gradle, signing
- **[Troubleshooting](Troubleshooting)** — Sideload, voice download, BYOK setup, OAuth flow

<!-- AUTO-GENERATED: release-whats-new BEGIN (release-docs-sync.yml) -->
## What's new in v1.17.3

**Talk to Candela, hands free.** A voice loop you start from a Quick Settings tile or a headset double press.

- **Talk to Candela from a Quick Settings tile or a headset double press**: a voice loop, the double press when audio is not playing. Add the tile from the Quick Settings edit screen and tap it, or double press a headset or earbud media button, then say a command from a fixed list (playback and briefing commands); Candela repeats it back, you confirm, and it acts and speaks the result. There is no launcher icon or shortcut for it yet, and the microphone is not always on. Narration pauses around the exchange. (voice-first slice 1, #1919, Flow 5949d2d0)
- A double press of a headset or earbud media button starts "Talk to Candela" (the voice loop) when audio is not playing, so the loop starts with no tap on the phone. While audio plays, a double press stays skip forward 30 seconds; every other button action is unchanged. Not yet tested on a device with real earbuds. (voice-first slice 2, Flow 5949d2d0)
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
