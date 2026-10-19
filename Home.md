# Candela wiki

_Current version: v1.17.0_
**Candela is [TechEmpower](https://techempower.org)'s accessible resource app.**
Browse free tech guides, connect with our peer-support Discord, dial 211 for local help — and listen to any of it through a neural-voice audiobook engine that reads everything aloud.

**Under the hood:** forty-seven fiction backends (Royal Road, GitHub, RSS / Atom feeds, local EPUB folders, local PDF files, on-device OCR, self-hosted Outline wikis, Memory Palace, Project Gutenberg, LibriVox, Archive of Our Own, Standard Ebooks, Wikipedia, Wikisource, Radio with 30k+ stations, Notion, Hacker News, arXiv, PLOS, Discord, Telegram, Palace Project, Slack, Matrix, reddit, Google News, Google Drive, your device calendar, Bookshare, the Epic & Prime Gaming free-game rotations, the in-app Candela Handbook, and Readability web articles); four in-process voice families (Piper, Kokoro, KittenTTS, Supertonic 3) with optional Azure HD cloud voices; AI chat per fiction across seven LLM providers with cross-fiction memory, function calling, and multi-modal image input; on-device Voice Notes (record → transcribe on-device → optional consent-gated AI summary); built for Android phones, tablets, and Wear OS.

📦 **Latest release:** [v1.17.0 — Infernal Beacon](https://github.com/techempower-org/candela/releases/tag/v1.17.0) — Fifteen new places to read from, sync is back on TechEMPOWER's own server, and a quicker way into the For you feed.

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
## What's new in v1.17.0

**Infernal Beacon.** Fifteen new places to read from, sync is back on TechEMPOWER's own server, and a quicker way into the For you feed.

- **Fifteen new sources**, all off by default (turn them on in Settings → Plugins): FanFiction.net, FictionPress, Wattpad, Scribble Hub, Foxaholic, LiveJournal, SpaceBattles, Sufficient Velocity, FimFiction, Tapas, Inkitt and Quotev. Some start from search or a pasted story link rather than a browse list (LiveJournal, the XenForo forums, Tapas, Inkitt). Quotev sits behind a site-wide browser check and may not load yet. Three adult archives (AFF, Questionable Questing, Literotica) are built and tested but are NOT in this APK or the Play build; they ship only in an opt-in build (#1856).
- **For you is one tap from the Library.** A "For you" card at the top of the Library tab opens the listening feed, which used to be only in Settings → Tools (#1852). Feed cards now show a short text preview (#1846).
- **GitHub inbox reads Release notifications aloud** (#1843).
- **Cloud sync is back, on TechEMPOWER's own server.** v1.16.0 removed InstantDB sync because Instant Cloud shuts down on 2027-08-31. Instant is open source (Apache-2.0), so TechEMPOWER will self-host it instead. Sync is restored as it was before #1822. The Instant server is now build configuration (`INSTANTDB_API_URI`, https only; unset means Instant Cloud), so moving to the self-hosted server needs no code change. Builds without an app id stay local-only, exactly as before.
- **Sync data is owner-only.** Every synced row now carries its owner, and `core-sync/instant.perms.json` restricts each user to their own rows. Before this, a modified client could read or overwrite other users' rows (the gap documented in docs/sync.md).
- If you used sync before v1.16.0: updating to v1.16.0 deleted the stored sign-in on your device, so sign in again to resume syncing. Your library stayed on the device throughout.
- Sign-in codes are rate-limited on the server (a few per address every 15 minutes), so a burst of "send me a code" taps gets a "try again later".
- **The side navigation rail fits on short landscape screens**: labels no longer wrap mid-word beside a camera cutout, and the rail scrolls when it's taller than the screen (#1839, #1840).
- The teleprompter Scripts screens are translated (#1824), and Handbook chapter 4 is titled "Privacy" (#1827).
- Push to Candela from a desktop works with the owner-only server rules, and only over https (#1835, #1837).
- CI builds a test APK on demand (#1851) and fails early when the Handbook assets are stale (#1832); sync entity coverage is tested across attrs, perms and syncers (#1837); the Morning Briefing spoken-intro builder lands ahead of its wiring (#1853).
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
