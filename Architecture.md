# Architecture

storyvox is a multi-module Gradle project. Modules in dependency order:

## Module graph

```
:app                ← single AndroidApp module; Hilt entry point, navigation, MainActivity
:feature            ← screens (Compose UI, ViewModels)
:core-data          ← Room DB, repositories
:core-llm           ← LLM router (provider-agnostic chat + sessions)
:core-playback      ← TTS engine wrapper, PlaybackController, MediaSession service
:core-ui            ← Library Nocturne theme, brass tokens, shared composables
:source-royalroad   ← FictionSource for royalroad.com (HTML scraping)
:source-github      ← FictionSource for GitHub (book.toml + bare-repo)
:source-mempalace   ← FictionSource for self-hosted Memory Palace
:source-azure       ← stubs for Azure HD voices (in flight)
:wear               ← Wear OS companion
```

## Key abstractions

### `FictionSource` (multi-source backbone)

Every fiction backend implements `FictionSource`:

```kotlin
interface FictionSource {
    val key: BrowseSourceKey
    suspend fun list(query, filter): List<Fiction>
    suspend fun get(fictionId): Fiction
    suspend fun chapter(fictionId, chapterId): ChapterContent
    // ...
}
```

Hilt multibinds them as a `Set<FictionSource>`; `FictionRepository` resolves the right one by `key`. Adding a backend (e.g. Notion #233) is a new module + a new entry in the multibinding set.

### `PlaybackController`

Single source of truth for playback. Lives in `core-playback`. The `EnginePlayer` actually speaks; the controller orchestrates chapter fetch, position persistence, sleep timer, MediaSession callbacks.

`StoryvoxPlaybackService : MediaSessionService` hosts the EnginePlayer. Foreground via Media3 once a controller binds. Notification rendering fully delegated to `DefaultMediaNotificationProvider`.

### `SettingsRepositoryUi`

Feature-API-facing wrapper around DataStore. The implementation in `app/SettingsRepositoryUiImpl.kt` is the only place that touches DataStore directly. Test fakes implement the interface for ViewModel unit tests.

### `LlmRepository` + `LlmSessionRepository`

LLM router — `LlmRepository.chat(provider, model, messages)` returns a Flow of tokens. Provider implementations: `ClaudeApiProvider`, `OpenAiApiProvider`, `OllamaProvider`, `VertexApiProvider`, `BedrockApiProvider`, `FoundryApiProvider`, `AnthropicTeamsProvider`. Session storage lives in `LlmMessageDao` / `LlmSessionDao` (Room).

## Data flow (chapter playback)

1. User taps "Listen" → `FictionDetailScreen` calls `playbackUi.play(fictionId, chapterId)`.
2. `RealPlaybackControllerUi` translates → `controller.play(...)` in core-playback.
3. Controller fetches chapter via `ChapterRepository`.
4. `EnginePlayer.speak(text)` chunks into sentences (via `SentenceChunker`), feeds VoxSherpa, writes PCM to `AudioTrack`.
5. `SentenceTracker` emits sentence-range updates that the reader subscribes to for highlighting.
6. `BrowseUiState` and `PlaybackState` flow upward to the UI via StateFlow.

## State persistence

- **DataStore** — settings (preferences_pb).
- **Room** — fictions, chapters, follows, downloads, LLM sessions/messages.
- **Filesystem** — voice models (`/files/voices/`), PCM cache (`/files/pcm-cache/`), chapter cache.
- **No SharedPreferences** — DataStore only.

## Realm sigil

Every project under `~/Projects/` uses [realm-sigil](https://github.com/jphein/realm-sigil) for unified versioning. storyvox carries the `fantasy` realm. The version string + git hash + dirty flag + build timestamp are baked at configure-time via `BuildConfig`. Settings → About surfaces them.

## Testing

- **JVM unit tests** — feature ViewModels, source parsers, repository logic. Robolectric for `android.net.Uri` calls.
- **Instrumented tests** — minimal surface; smoke tests for navigation.
- **Real-tablet QA** — every release installed on a Tab A7 Lite (R83W80CAFZB) and a Z Flip3 (R5CRB0W66MK) before tagging.

## Build + signing

The signing keystore is checked into the repo (`app/storyvox-debug.keystore`) so every contributor / CI runner signs with the same cert. This matters for sideload upgrades — without it, fresh keystore on each environment would produce "package conflicts" errors when one APK lands over another. Pre-Play-Store, this is fine; the security trade-off is acknowledged in `app/build.gradle.kts`.

CI (`android.yml`) runs on every push + tag. Tagged releases attach the debug-signed APK to the GitHub release.
