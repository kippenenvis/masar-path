# Attribution for Masar Path News audio

All clips in this folder are **AI-generated** Modern Standard Arabic speech, not recordings of a person. They should be shown under the app's **"Show AI voice"** toggle and credited in the site credits.

249 News-category clips are in `mp3/` (words, phrases, extra forms, and headline sentences). 29 additional single-word clips for breakdown chips are in `words/`. Web-ready MP3s are mono 24 kHz 64 kbps, loudness-normalized to about −16 LUFS, with about 80 ms of padding at each end.

Every clip is listed in `manifest.json` / `manifest.csv` (News items) or `words/manifest.json` (breakdown-word clips). The per-chip lookup is `words/news-breakdown-audio.json` (a copy also sits at `news-breakdown-audio.json`).

## Voice and model

- **Engine:** SILMA TTS v1 (SILMA AI; 150M-parameter F5-TTS architecture).
- **Model weights:** Apache-2.0 — https://huggingface.co/silma-ai/silma-tts
- **Code:** MIT — https://github.com/SILMA-AI/silma-tts
- **Voice:** cloned from SILMA's **`silma-ref-voice-commercial.wav`**, the reference voice the project designates for commercial use. The default demo voice `ar.ref.24k.wav` is non-commercial and was **not** used.
- **Input:** hand-vocalized (tashkeel) MSA text, stored per clip as `tts_input`. Generated locally, then trimmed, loudness-normalized, and converted to MP3.

These clips are synthetic speech. Do not imply they are recordings of a human speaker, and do not imply endorsement by SILMA AI.

## How to reuse

Reuse is governed by the Apache-2.0 (weights) and MIT (code) licenses of SILMA TTS v1, together with the commercial-use reference voice. Disclose that the audio is AI-generated. Converting or further processing the MP3s should be mentioned if you redistribute them.

## Related files

- `/workspace/msa-audio/ATTRIBUTION.md` — credits for the earlier Masar Duo / main clip collection (human recordings and TTS).
- 30 News items overlap existing app vocabulary; `existing_clip` on those manifest entries points at the earlier clip, but the News file in `mp3/` is still the SILMA voice generated for this category.
