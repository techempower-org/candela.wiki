# Voices

storyvox uses [VoxSherpa-TTS](https://github.com/jphein/VoxSherpa-TTS) — an in-process neural-TTS engine that re-projects [k2-fsa/sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) plus the Piper and Kokoro wrappers into a single Android AAR. No second APK, no `TextToSpeech` framework, no engine-binding handshake. Synthesis runs in storyvox's own process.

## Voice families

### Piper

- **Size:** ~14–30 MB per voice
- **Speakers:** one per model
- **Strength:** fast, low memory, good on slow devices (Tab A7 Lite class)
- **Best:** all the en_US Piper voices for English serial fiction

### Kokoro

- **Size:** ~330 MB total (multi-speaker model)
- **Speakers:** dozens of speakers in a single model
- **Strength:** more expressive intonation, better long-form pacing
- **Best:** when you have a tablet or modern phone and want premium quality

## Voice catalog

The full catalog lives in [docs/VOICES.md](https://github.com/jphein/storyvox/blob/main/docs/VOICES.md). Voices download on demand from the [voices-v2 release](https://github.com/jphein/voices-v2/releases) — no bundled weights in the APK.

## Voice library UI

Settings → Voice & Playback → "Voice library." Engine-grouped picker:

- Piper section — alphabetical by voice name
- Kokoro section — by speaker
- ★ Starred — your favorites at the top

Tap a voice to install (download + extract). Star toggle to favorite. Tap to preview before committing.

## Per-voice tuning

Speed: 0.5×–4× (#194 widened from 2× cap). Pitch: ±20%. Both apply globally today; per-voice defaults are tracked at [#195](https://github.com/jphein/storyvox/issues/195).

Punctuation cadence: a slider in Settings → Performance & Buffering controls how much extra silence to insert at sentence-terminal punctuation (`. , ? ! ; :`). Neural TTS engines rarely breathe at sentence boundaries; this slider compensates (#90 / #109).

Buffer slider: how many sentences of PCM to render-ahead. Default 64; experimental zone unlocks up to 3000 chunks (#138). Higher = smoother on slow voices but eats RAM.

## Adding a voice

The voice catalog is published as a GitHub release on [voices-v2](https://github.com/jphein/voices-v2). Adding a voice means dropping new model files in that repo, tagging a release, and bumping the catalog cursor in storyvox. See [docs/VOICES.md](https://github.com/jphein/storyvox/blob/main/docs/VOICES.md) for the refresh workflow.

## Cloud voices (planned)

Azure HD voices ([#182–#186](https://github.com/jphein/storyvox/issues/182)) are a v0.5 candidate — bring-your-own Azure Speech key, sentence-keyed SSML synthesis, drops into the existing PCM cache like a local voice.
