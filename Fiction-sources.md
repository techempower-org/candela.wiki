# Fiction sources

storyvox has **six fiction backends** as of v0.4.83. Each can be toggled on/off independently in Settings → Library & Sync (#221). Disabling a backend removes its chip from the Browse picker; if you disable your currently-selected source, Browse auto-snaps to the first remaining one.

| Source | Module | Status | Hosted by |
|--------|--------|--------|-----------|
| Royal Road | `:source-royalroad` | Shipped (v0.1.x) | royalroad.com |
| GitHub | `:source-github` | Shipped (v0.4.x) | github.com |
| Memory Palace | `:source-mempalace` | Shipped (v0.4.x) | you (LAN-only) |
| RSS / Atom feeds | `:source-rss` | Shipped (v0.4.71+, [#236](https://github.com/jphein/storyvox/issues/236)) | any feed publisher |
| Local EPUB folder | `:source-epub` | Shipped (v0.4.71+, [#235](https://github.com/jphein/storyvox/issues/235)) | your device |
| Outline (self-hosted wiki) | `:source-outline` | Shipped (v0.4.78+, [#245](https://github.com/jphein/storyvox/issues/245)) | you (your Outline server) |

## Royal Road

The flagship source — full-fidelity browsing with the same filter set as the website.

**Filter knobs:** tags include / tags exclude, status (ongoing / hiatus / completed / dropped / stub), type (original / fanfiction), length (≥ 50k / 200k / 500k / 1M / 1.5M / 2M / 5M words), rating (any / only NSFW / only SFW), content warnings, sort.

**Tabs:** Popular, Best Rated, New, Search.

**Sign-in:** WebView captures `cookies` after the user logs in. Premium chapters and the user's Follows list become accessible. Sign-out flushes locally; remote revoke is in your RR account settings.

## GitHub

Browse fiction repos hosted on GitHub. Each repo with a `book.toml` (mdbook layout) becomes a fiction; chapters resolve from `SUMMARY.md` and the linked markdown files.

**Backends within the source:**
- **Registry** — curated list at [storyvox-registry](https://github.com/jphein/storyvox-registry).
- **Search** — live `/search/repositories` calls.
- **Topic-tag multi-select + archived qualifier** for refining search.
- **My Repos / Starred / Gists** — visible only when signed in (#200, #201, #202).
- **Public/Private/Both filter** on the My Repos tab when private-repo scope is enabled (#204).

**Sign-in (OAuth Device Flow):**
- Default scopes: `read:user public_repo gist`.
- "Enable private repos" toggle in Settings upgrades to `read:user repo gist` on next sign-in.
- Lifts anon 60 req/hr → 5,000 req/hr.

**Manifest formats supported:** mdbook (`book.toml`), bare README + chapter files, `storyvox.json` (custom). HonKit (`book.json`) is tracked at [#123](https://github.com/jphein/storyvox/issues/123).

## Memory Palace

Mount your own [Memory Palace](https://github.com/jphein/mempalace) as a Browse backend. Diary entries and KG-timeline chapters render as fictions.

**Setup:** Settings → Memory Palace → host (e.g. `http://palace.local:9080`) + API key. Hit "Test connection" first.

**Per-wing filter:** dropdown on the Browse tab (#191) to narrow listings to a specific palace wing.

**Caveat:** the palace is your own infra — host it on your home network, expose it on a tunnel, or run it locally. Connection errors surface as "The realm is unreachable" with a Try-again CTA.

## RSS / Atom feeds

Subscribe to any RSS or Atom feed; each item becomes a chapter, the feed itself becomes a fiction. Suggested-feeds list is curated in the separate [storyvox-feeds](https://github.com/jphein/storyvox-feeds) repo and fetched at runtime ([#246](https://github.com/jphein/storyvox/issues/246)) — bumping that list is a docs-only change in storyvox-feeds, no app release required.

**Setup:** Browse → RSS tab → either pick a suggested feed or paste a URL.

**Caveats:**
- Some feeds publish full content; some publish summaries with a "read more" link. storyvox plays whatever's in the feed item — partial content stays partial.
- A bug in early v0.4.7x routed every feed item to chapter 0 ("always plays the first one") — fixed in [7904232](https://github.com/jphein/storyvox/commit/7904232). Update if you're seeing this.

## Local EPUB folder

Pull from a folder of `.epub` files on your device — useful for personal libraries (Calibre exports, Project Gutenberg downloads, sideloaded titles).

**Setup:** Settings → Library & Sync → EPUB → **Choose folder**. Storage Access Framework prompts for a folder; storyvox keeps a permission grant for that URI. The folder doesn't have to be in storyvox's private storage — anywhere the SAF can reach (internal storage, SD card, USB-OTG).

**How it works:** for each `.epub` in the folder, storyvox parses the `.opf` manifest (`META-INF/container.xml` → first `rootfile`) and extracts the spine into chapters. No DRM handling — DRM-locked EPUBs won't open.

## Outline (self-hosted wiki)

Treat your [Outline](https://www.getoutline.com) wiki as a fiction source — collections become fictions, articles become chapters. Useful for serial fiction drafts, knowledge bases you want narrated, or just listening to your own writing.

**Setup:** Settings → Library & Sync → Outline:
- **Server URL** — your Outline install's URL with protocol (e.g. `https://outline.example.com`).
- **API token** — generated from your Outline user settings → API tokens.
- **Test connection** before saving.

**Caveats:** storyvox is read-only against Outline. Updates in Outline propagate on next chapter poll.

## Adding a backend

[#233](https://github.com/jphein/storyvox/issues/233) tracks Notion as the next candidate backend. The plumbing for arbitrary backends (Hilt multibinding, on/off toggle, settings UI) was generalized in #221A — new sources only need a Gradle module, a `FictionSource` impl, and a chip color. RSS, EPUB, and Outline all landed against this contract without changes elsewhere.
