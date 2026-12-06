# Themed-vocabulary audio (Masar Path)

138 clips in `mp3/` are **AI-generated speech, not recordings of a person**. They voice words and airport-announcement phrases that were added for the Themes path (and six Core Course words whose existing clip no longer matched the corrected spelling) and had no suitable recording.

- **SILMA TTS v1** — 129 clips (kept where it scored more clearly on the letter/CTC check). SILMA AI, 150M-parameter F5-TTS model. Model weights: Apache-2.0 (https://huggingface.co/silma-ai/silma-tts). Code: MIT (https://github.com/SILMA-AI/silma-tts). Voice: `silma-ref-voice-commercial.wav`, the reference voice designated for commercial use (the demo reference voice was not used).
- **Nabra-7M-Distill** — 9 clips (kept where SILMA did not score better). Oddadmix, ONNX build, voice pack `af_msa`, Apache-2.0: https://huggingface.co/oddadmix/Nabra-7M-Distill-ONNX
- Input text: fully vowelized forms taken from Wiktionary (CC BY-SA text, used only as TTS input) or the cited phrase page (`tts_input` in `manifest.json`).
- Converted to MP3 (24 kHz mono, 64 kbps), silence trimmed, loudness normalized to about -16 LUFS.

Per-clip details are in `manifest.json` (`type: "tts"`, `tts_engine`, `tts_input`).
