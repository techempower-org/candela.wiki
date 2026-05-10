# Fiction sources

storyvox has three backends. Each can be toggled on/off independently in Settings → Library & Sync (#221). Disabling a backend removes its chip from the Browse picker; if you disable your currently-selected source, Browse auto-snaps to the first remaining one.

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

## Adding a fourth backend

[#233](https://github.com/jphein/storyvox/issues/233) tracks Notion as the v0.5 candidate fourth backend. The plumbing for arbitrary backends (Hilt multibinding, on/off toggle, settings UI) was generalized in #221A — new sources only need a Gradle module, a `FictionSource` impl, and a chip color.
