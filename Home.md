# storyvox wiki

_Current version: v0.5.52_

_Current version: v0.5.51 — Luminous Quartz_

**storyvox is [TechEmpower](https://techempower.org)'s accessible resource app.**
Browse free tech guides, connect with our peer-support Discord, dial 211 for local help — and listen to any of it through a neural-voice audiobook engine that reads everything aloud.

**Under the hood:** twenty-one fiction backends (Royal Road, GitHub, RSS / Atom feeds, local EPUB folders, self-hosted Outline wikis, Memory Palace, Project Gutenberg, Archive of Our Own, Standard Ebooks, Wikipedia, Wikisource, Radio with 30k+ stations, Notion, Hacker News, arXiv, PLOS, Discord, Telegram, Palace Project, Slack, Matrix); three in-process voice families (Piper, Kokoro, KittenTTS) with optional Azure HD cloud voices; AI chat per fiction across seven LLM providers with cross-fiction memory, function calling, and multi-modal image input; built for Android phones, tablets, and Wear OS.

📦 **Latest release:** [v0.5.51 — Luminous Quartz](https://github.com/techempower-org/storyvox/releases/tag/v0.5.51) — six-parallel-agent bundle: TechEmpower-as-default (Library brass hero + dedicated TechEmpower Home + Discord peer support + dial 211), four new fiction backends (Telegram #462, Palace Project #502, Slack #454, Matrix #457), home-screen widget with Continue Listening + Play/Pause, beautiful Notion covers with body-image fallback and brass-edged synthetic tiles, AO3 auth PR1.

📖 **Source:** [github.com/techempower-org/storyvox](https://github.com/techempower-org/storyvox) · **License:** GPL-3.0 · **Site:** [storyvox.techempower.org](https://storyvox.techempower.org)

---

## Pages

- **[Getting started](Getting-started)** — Install, sign-in, first listen
- **[Fiction sources](Fiction-sources)** — All twenty-one backends and their setup paths
- **[AI chat](AI-chat)** — Seven providers, grounding, recaps, sessions
- **[Voices](Voices)** — Piper, Kokoro, KittenTTS, Azure HD, voice library
- **[Voice catalog](Voice-catalog)** — Flat reference of all catalog entries
- **[Settings reference](Settings-reference)** — Every knob explained
- **[Architecture](Architecture)** — Thirty-four modules, plugin seam, data flow
- **[Building from source](Building-from-source)** — Toolchain, gradle, signing
- **[Troubleshooting](Troubleshooting)** — Sideload, voice download, BYOK setup, OAuth flow

## What's new in v0.5.51

- **TechEmpower-as-default** — Library leads with a brass TechEmpower hero card; tap to reach the dedicated TechEmpower Home with Discord peer support, dial-211 shortcut, library browse, and About.
- **Four new fiction backends** — Telegram channels, Palace Project free-library titles (OPDS, non-DRM only this PR), Slack channels, federated Matrix rooms. All bind via the `@SourcePlugin` + KSP seam.
- **Home-screen widget** — `NowPlayingWidgetProvider` with Continue Listening + Play/Pause on Android home/lock surfaces.
- **Beautiful Notion covers** ([#514](https://github.com/techempower-org/storyvox/pull/514)) — body-image fallback + brass-edged synthetic `BrandedCoverTile` for Notion pages without explicit covers. TechEmpower's resource library renders cleanly now.
- **AO3 auth PR1** ([#426](https://github.com/techempower-org/storyvox/issues/426)) — auth surface scaffolding; PR2 wires the WebView login.

## Recent v0.5 highlights

- **Cold launch 6.7 s → 0.8 s** on Galaxy Tab A7 Lite (v0.5.46 — R8 + Baseline Profile + `isDebuggable=false`).
- **Full PCM cache series** — streaming-tee, cache-hit playback, background pre-render, Settings UI, status icons (v0.5.47–v0.5.49).
- **Twelve a11y findings closed** (v0.5.43) — high-contrast brass-on-near-black theme, reduced-motion fold-in, TalkBack pacing.
- **Nav settled** — four-tab dock `{Playing · Library · Voices · Settings}` (v0.5.50 final, after v0.5.40 restructure).
- **Cross-device InstantDB sync** (v0.5.39+) — library, follows, positions, bookmarks, pronunciation, encrypted secrets.
- **KittenTTS lightest-tier voice family** (v0.5.36 — [#119](https://github.com/techempower-org/storyvox/issues/119)).

## Quick links

- [README](https://github.com/techempower-org/storyvox/blob/main/README.md)
- [Roadmap](https://github.com/techempower-org/storyvox/blob/main/docs/ROADMAP.md)
- [Open issues](https://github.com/techempower-org/storyvox/issues)
- [Releases](https://github.com/techempower-org/storyvox/releases)
- [GitHub Pages site](https://storyvox.techempower.org/)
