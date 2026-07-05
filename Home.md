# Candela wiki

_Current version: v1.12.1_
**Candela is [TechEmpower](https://techempower.org)'s accessible resource app.**
Browse free tech guides, connect with our peer-support Discord, dial 211 for local help — and listen to any of it through a neural-voice audiobook engine that reads everything aloud.

**Under the hood:** thirty-three fiction backends (Royal Road, GitHub, RSS / Atom feeds, local EPUB folders, local PDF files, on-device OCR, self-hosted Outline wikis, Memory Palace, Project Gutenberg, LibriVox, Archive of Our Own, Standard Ebooks, Wikipedia, Wikisource, Radio with 30k+ stations, Notion, Hacker News, arXiv, PLOS, Discord, Telegram, Palace Project, Slack, Matrix, Readability web articles); three in-process voice families (Piper, Kokoro, KittenTTS) with optional Azure HD cloud voices; AI chat per fiction across seven LLM providers with cross-fiction memory, function calling, and multi-modal image input; built for Android phones, tablets, and Wear OS.

📦 **Latest release:** [v1.12.1 — Infernal Quartz](https://github.com/techempower-org/candela/releases/tag/v1.12.1) — A QA-pass follow-up to the benefits wave: the Library Inbox badge sits right, the shake-to-extend toggle obeys you, and the sleep timer is now instrumented to root-cause two on-device reports.

📖 **Source:** [github.com/techempower-org/candela](https://github.com/techempower-org/candela) · **License:** GPL-3.0 · **Site:** [candela.techempower.org](https://candela.techempower.org)

---

## Pages

- **[Getting started](Getting-started)** — Install, sign-in, first listen
- **[Fiction sources](Fiction-sources)** — All thirty-three backends and their setup paths
- **[AI chat](AI-chat)** — Seven providers, grounding, recaps, sessions
- **[Voices](Voices)** — Piper, Kokoro, KittenTTS, Azure HD, voice library
- **[Voice catalog](Voice-catalog)** — Flat reference of all catalog entries
- **[Settings reference](Settings-reference)** — Every knob explained
- **[Architecture](Architecture)** — Forty-eight modules, plugin seam, data flow
- **[Building from source](Building-from-source)** — Toolchain, gradle, signing
- **[Troubleshooting](Troubleshooting)** — Sideload, voice download, BYOK setup, OAuth flow

<!-- AUTO-GENERATED: release-whats-new BEGIN (release-docs-sync.yml) -->
## What's new in v1.12.1

**Infernal Quartz.** A QA-pass follow-up to the benefits wave: the Library Inbox badge sits right, the shake-to-extend toggle obeys you, and the sleep timer is now instrumented to root-cause two on-device reports.

- **Library Inbox tab badge overlap** — the unread count no longer paints over the tab label (`Inbo②` → `Inbox ②`). It now lays out inline using the same `Badge` convention Follows already uses, and folds the count into a curated `contentDescription` so TalkBack speaks "Inbox, N unread". (#1600)
- **"Shake to extend" toggle was stuck on** — a per-poll engine-state merge (`update.copy(...)`) reset the preference back to ON every ~50 ms, because `EnginePlayer` never writes that controller-owned field, so turning it off never stuck. The controller now preserves its own fields across engine updates via `PlaybackState.withEngineUpdate`, with a regression test. (#1595)
- **Sleep-timer diagnostics** — bedtime auto-arm and shake-to-extend now emit precise, content-free breadcrumbs (fade-tail enter/exit, accelerometer registration success/failure, and the raw gate inputs) so the two open on-device reports (#1574 auto-sleep didn't arm, #1595 doesn't extend) can be root-caused decisively on a real device. The gate logic is extracted to pure, unit-tested functions (`shouldArmBedtimeSleep`, `shouldListenForShake`, `shouldExtendOnShake`).
- Library filter-chip spacing and a leading glyph on the TechEmpower "Browse resources" card. (#1600)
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
