# Candela wiki

_Current version: v1.14.0_
**Candela is [TechEmpower](https://techempower.org)'s accessible resource app.**
Browse free tech guides, connect with our peer-support Discord, dial 211 for local help — and listen to any of it through a neural-voice audiobook engine that reads everything aloud.

**Under the hood:** thirty-four fiction backends (Royal Road, GitHub, RSS / Atom feeds, local EPUB folders, local PDF files, on-device OCR, self-hosted Outline wikis, Memory Palace, Project Gutenberg, LibriVox, Archive of Our Own, Standard Ebooks, Wikipedia, Wikisource, Radio with 30k+ stations, Notion, Hacker News, arXiv, PLOS, Discord, Telegram, Palace Project, Slack, Matrix, reddit, Google News, Google Drive, your device calendar, Bookshare, the Epic & Prime Gaming free-game rotations, the in-app Candela Handbook, and Readability web articles); four in-process voice families (Piper, Kokoro, KittenTTS, Supertonic 3) with optional Azure HD cloud voices; AI chat per fiction across seven LLM providers with cross-fiction memory, function calling, and multi-modal image input; on-device Voice Notes (record → transcribe on-device → optional consent-gated AI summary); built for Android phones, tablets, and Wear OS.

📦 **Latest release:** [v1.14.0 — Arcane Herald](https://github.com/techempower-org/candela/releases/tag/v1.14.0) — The tester-readiness release: the queue drained, stranded

📖 **Source:** [github.com/techempower-org/candela](https://github.com/techempower-org/candela) · **License:** GPL-3.0 · **Site:** [candela.techempower.org](https://candela.techempower.org)

---

## Pages

- **[Getting started](Getting-started)** — Install, sign-in, first listen
- **[Fiction sources](Fiction-sources)** — All thirty-four backends and their setup paths
- **[AI chat](AI-chat)** — Seven providers, grounding, recaps, sessions
- **[Voices](Voices)** — Piper, Kokoro, KittenTTS, Supertonic 3, Azure HD, voice library
- **[Voice catalog](Voice-catalog)** — Flat reference of all catalog entries
- **[Settings reference](Settings-reference)** — Every knob explained
- **[Architecture](Architecture)** — Forty-nine modules, plugin seam, data flow
- **[Building from source](Building-from-source)** — Toolchain, gradle, signing
- **[Troubleshooting](Troubleshooting)** — Sideload, voice download, BYOK setup, OAuth flow

<!-- AUTO-GENERATED: release-whats-new BEGIN (release-docs-sync.yml) -->
## What's new in v1.14.0

**Arcane Herald.** The tester-readiness release: the queue drained, stranded

- **Shake to revive.** When the sleep timer stops playback, a quick shake within the next 60 seconds brings it back and re-arms the same timer -- no unlocking, no hunting for the app. A manual resume or a new timer closes the window, so a stray shake can't clobber what you just did. (#1618)
- **Live follow in the chapter list.** While narration plays, the chapter list tracks the playing chapter; opening it still lands on your resume point. (#1676)
- **Endless LitRPG source.** Reads the self-hosted endless-serial daemon -- chapter list, per-chapter text, and its MP3 renders re-hosted on the configured authority -- as a first-class source. 37 sources now.
- **Resume goes where you actually were.** The Play/Resume button on a book (and the chapter-list scroll anchor) picked the first *unfinished* chapter -- a progress frontier -- so re-listening to chapter 10 of a finished-through-50 book sent you to chapter 51. It now uses the most recently played position, the same signal the Library tile already had. (#1685)
- The brass FAB rail auto-hides during hands-off narration instead of covering the text. (#1672)
- Play Store full description trimmed back under the 4000-character hard cap (it had drifted to 4007) and source counts synced to 37.
- **One HTML-to-text path.** Every source now converts through the shared jsoup `htmlToPlainText` / `htmlToInlineText`; the last hand-rolled regex strippers (Gutenberg and Palace chapter bodies, eight metadata parsers) are gone, so paragraph navigation and entity decoding -- curly quotes, em-dashes, numeric refs -- behave the same on every source. (#1628)
- Room schema 17.json backfilled from a time-travel build of the v17 commit, with a byte-identical 16.json as the positive control; the migration tests now have a v17 fixture. (#1655)
- Eleven dependency updates landed as two verified batches instead of a serialized Dependabot cascade: AGP 9.3.1, Kotlin 2.4.10 / KSP 2.3.11, Compose BOM 2026.08.00, baselineprofile 1.5.0-rc01, benchmark 1.5.0-beta01, jsoup 1.23.1, commonmark 0.30.0, aboutlibraries 15.0.4, and the Wear tiles/protolayout pair. (#1720 #1722 #1724)
- Gradle 9.7 is held back: it cannot initialize its Configuration Cache keystore on the CI runners (reproduced, tracked in #1725).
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
