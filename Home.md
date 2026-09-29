# Candela wiki

_Current version: v1.16.0_
**Candela is [TechEmpower](https://techempower.org)'s accessible resource app.**
Browse free tech guides, connect with our peer-support Discord, dial 211 for local help — and listen to any of it through a neural-voice audiobook engine that reads everything aloud.

**Under the hood:** thirty-five fiction backends (Royal Road, GitHub, RSS / Atom feeds, local EPUB folders, local PDF files, on-device OCR, self-hosted Outline wikis, Memory Palace, Project Gutenberg, LibriVox, Archive of Our Own, Standard Ebooks, Wikipedia, Wikisource, Radio with 30k+ stations, Notion, Hacker News, arXiv, PLOS, Discord, Telegram, Palace Project, Slack, Matrix, reddit, Google News, Google Drive, your device calendar, Bookshare, the Epic & Prime Gaming free-game rotations, the in-app Candela Handbook, and Readability web articles); four in-process voice families (Piper, Kokoro, KittenTTS, Supertonic 3) with optional Azure HD cloud voices; AI chat per fiction across seven LLM providers with cross-fiction memory, function calling, and multi-modal image input; on-device Voice Notes (record → transcribe on-device → optional consent-gated AI summary); built for Android phones, tablets, and Wear OS.

📦 **Latest release:** [v1.16.0 — Valiant Beacon](https://github.com/techempower-org/candela/releases/tag/v1.16.0) — Candela goes local-only: cloud sync is gone, and nothing is uploaded to Candela.

📖 **Source:** [github.com/techempower-org/candela](https://github.com/techempower-org/candela) · **License:** GPL-3.0 · **Site:** [candela.techempower.org](https://candela.techempower.org)

---

## Pages

- **[Getting started](Getting-started)** — Install, sign-in, first listen
- **[Fiction sources](Fiction-sources)** — All thirty-five backends and their setup paths
- **[AI chat](AI-chat)** — Seven providers, grounding, recaps, sessions
- **[Voices](Voices)** — Piper, Kokoro, KittenTTS, Supertonic 3, Azure HD, voice library
- **[Voice catalog](Voice-catalog)** — Flat reference of all catalog entries
- **[Settings reference](Settings-reference)** — Every knob explained
- **[Architecture](Architecture)** — Forty-nine modules, plugin seam, data flow
- **[Building from source](Building-from-source)** — Toolchain, gradle, signing
- **[Troubleshooting](Troubleshooting)** — Sideload, voice download, BYOK setup, OAuth flow

<!-- AUTO-GENERATED: release-whats-new BEGIN (release-docs-sync.yml) -->
## What's new in v1.16.0

**Valiant Beacon.** Candela goes local-only: cloud sync is gone, and nothing is uploaded to Candela.

- **Cloud sync and sign-in are gone: Candela is local-only.** InstantDB, the service behind the optional cross-device sync, is shutting down its cloud on 2027-08-31 and has closed new signups ([announcement](https://www.instantdb.com/essays/instant_team_joins_openai)), so Candela no longer has an account, a sign-in screen, the Library cloud icon, the first-launch "sign in to sync" card, or the Cloud Sync / secrets passphrase cards in Settings → Account. Your library, reading positions, bookmarks, highlights, notes and settings were always stored on your device, and they stay there. Nothing changes if you never signed in (#1821).
- **Push to Candela (desktop → phone) is removed**, because it rode the cloud-sync channel. Share → Candela on the phone still works (#1469).
- **Nothing is uploaded to Candela.** There is no Candela server. Optional features (Azure cloud voices, AI chat with your own key, sources you connect) still talk directly to the service you choose, as before. The privacy policy, delete-your-data page and Data Safety notes are updated. If you used sync in an older version, email us to delete your old sync record (#1821).
- **Leftover sync data is wiped on upgrade.** If you had signed in to sync, the update deletes its stored sign-in token, passphrase and sync state from your device, so no unused credential lingers (#1821).
- **The Discord link opens #welcome.** The TechEMPOWER screen's peer-support Discord link pointed at a private channel; it now lands in #welcome (#1820).
- **Shared Voice Notes follow the app's language.** "Untitled", "Transcript" and "Summary" in shared note text were always English (#1818).
- The Gradle wrapper pins the distribution's sha256, so a tampered download is refused (#1816).
- Removed the `:core-sync` module (InstantDB client, coordinator, syncers), the `INSTANTDB_APP_ID` CI secret handling, and the sync strings in every locale. A new `NoCloudSyncGuardTest` fails if any of it comes back (#1821).
- The in-app Handbook was regenerated from `docs/` (it had drifted since v1.10.0), including the rewritten "Sync & Privacy" page.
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
