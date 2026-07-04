# Candela wiki

_Current version: v1.10.0_
**Candela is [TechEmpower](https://techempower.org)'s accessible resource app.**
Browse free tech guides, connect with our peer-support Discord, dial 211 for local help — and listen to any of it through a neural-voice audiobook engine that reads everything aloud.

**Under the hood:** thirty-two fiction backends (Royal Road, GitHub, RSS / Atom feeds, local EPUB folders, local PDF files, on-device OCR, self-hosted Outline wikis, Memory Palace, Project Gutenberg, LibriVox, Archive of Our Own, Standard Ebooks, Wikipedia, Wikisource, Radio with 30k+ stations, Notion, Hacker News, arXiv, PLOS, Discord, Telegram, Palace Project, Slack, Matrix, Readability web articles); three in-process voice families (Piper, Kokoro, KittenTTS) with optional Azure HD cloud voices; AI chat per fiction across seven LLM providers with cross-fiction memory, function calling, and multi-modal image input; built for Android phones, tablets, and Wear OS.

📦 **Latest release:** [v1.10.0 — Draconic Beacon](https://github.com/techempower-org/candela/releases/tag/v1.10.0) — Five new sources in one wave — the plugin scaffold's first real exercise — plus anonymous impact sharing and first-class Google Photos.

📖 **Source:** [github.com/techempower-org/candela](https://github.com/techempower-org/candela) · **License:** GPL-3.0 · **Site:** [candela.techempower.org](https://candela.techempower.org)

---

## Pages

- **[Getting started](Getting-started)** — Install, sign-in, first listen
- **[Fiction sources](Fiction-sources)** — All thirty-two backends and their setup paths
- **[AI chat](AI-chat)** — Seven providers, grounding, recaps, sessions
- **[Voices](Voices)** — Piper, Kokoro, KittenTTS, Azure HD, voice library
- **[Voice catalog](Voice-catalog)** — Flat reference of all catalog entries
- **[Settings reference](Settings-reference)** — Every knob explained
- **[Architecture](Architecture)** — Forty-six modules, plugin seam, data flow
- **[Building from source](Building-from-source)** — Toolchain, gradle, signing
- **[Troubleshooting](Troubleshooting)** — Sideload, voice download, BYOK setup, OAuth flow

<!-- AUTO-GENERATED: release-whats-new BEGIN (release-docs-sync.yml) -->
## What's new in v1.10.0

**Draconic Beacon.** Five new sources in one wave — the plugin scaffold's first real exercise — plus anonymous impact sharing and first-class Google Photos.

- **reddit source** — subreddits as fictions, full post bodies as chapters (not RSS stubs), via reddit's sanctioned OAuth API. Bring your own free installed-app client id (`docs/reddit-setup.md` walks it) — Candela ships no secret, mints a read-only token, and always sends its honest User-Agent. (#1492)
- **Google Drive source** — authorize folders as a library via the narrow `drive.file` scope (Candela only ever sees what you pick, never your whole Drive); Google Docs are read natively via export. Connect button appears once OAuth credentials are configured. (#1496)
- **Device calendar source** — Today / Tomorrow / This Week narrated from the phone's own calendar (`CalendarContract`): every synced provider works, nothing leaves the device, and the optional `READ_CALENDAR` permission is requested only on tap. Overnight events count toward every day they touch. (#1495)
- **Epic Games Store free games** — the weekly giveaway rotation as narrated chapters, current and upcoming. (#1493)
- **Prime Gaming free games** — claimable titles via the community LootScraper feed (configurable URL), honestly labeled: claiming requires a Prime subscription. Built only after a five-path research probe validated the data source. (#1494)
- **Anonymous impact sharing** — a "share your impact" card on the stats screen: preview the exact coarse, rounded monthly summary (no identifiers, no titles, no timestamps finer than a month) and send it yourself through the Android share sheet. Nothing is ever sent automatically — there is no toggle, no background reporting, no server; the act of sharing is the consent. Helps TechEmpower's grant reporting keep the app free. (#1463)
- **Photo Picker for OCR** — the gallery import now uses the system Photo Picker: still permissionless, and Google Photos (including cloud-only items) appears first-class. (#1537)
- Prime Gaming feed parsing no longer fails on emoji in game descriptions (supplementary-plane numeric entities). (#1539)
- This wave was built by parallel agents on the v1.9.0 contributor scaffold (`scripts/new-source.sh` + contract kits) — friction found along the way is filed as `dx:` issues and feeds the next scaffold iteration. Privacy policy, Data-Safety checklist, and the walkthrough §IV table updated in lock-step with every permission- or OAuth-bearing source in this release.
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
