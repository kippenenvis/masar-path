# Themed-vocabulary audio (Masar Path)

132 clips in `mp3/` are **AI-generated speech, not recordings of a person**. They voice words and airport-announcement phrases that were added for the Themes path and had no existing recording.

- Model: **Nabra-7M-Distill** (oddadmix), ONNX build, voice pack `af_msa`, Apache-2.0: https://huggingface.co/oddadmix/Nabra-7M-Distill-ONNX
- Input text: fully vowelized forms taken from Wiktionary (CC BY-SA text, used only as TTS input) or the cited phrase page.
- Text to phoneme: espeak-ng via misaki (GPL-3.0, used as a tool only, not distributed). Converted to MP3 (24 kHz mono, 64 kbps), silence trimmed.
- Same pipeline and settings as the 623 TTS clips in the main `listen/` library.

Per-clip details are in `manifest.json` (`type: "tts"`, `tts_input`).
