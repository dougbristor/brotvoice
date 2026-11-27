# Speaking Brot browser components

No voice model is part of this build. Components are served from this folder. No third-party CDN or speech service is required.

* **ONNX Runtime Web 1.22.0**: [Microsoft source and licence](https://github.com/microsoft/onnxruntime/tree/v1.22.0). MIT; `vendor/ort/LICENSE`. Only the WASM inference loader and its matching single binary are included. Uses one thread, without SharedArrayBuffer or special isolation headers.
* **Piper phonemizer WASM 1.0.0**: [diffusion-studio/piper-wasm](https://github.com/diffusion-studio/piper-wasm), built from [wide-video/piper-wasm instructions](https://github.com/wide-video/piper-wasm) and [wide-video/piper-phonemize](https://github.com/wide-video/piper-phonemize). The npm wrapper declares MIT. Its compiled **eSpeak NG** component is GPLv3; see `vendor/phonemizer/ESPEAK-LICENSE` and [eSpeak source](https://github.com/rhasspy/espeak-ng). `trim_phonemizer.py` in the experiment records the English-only data selection, rebuilt offsets and ESM export; the WASM engine bytecode is unchanged. Other languages and their dictionaries have been removed.
* **WORLD**: [Masanori Morise and contributors](https://github.com/mmorise/World), modified BSD licence in `vendor/world/LICENSE`. Source snapshot and the small ABI wrapper/build recipe are preserved in `investigation/speaking_brot_browser_20261016/`. Only DIO, StoneMask, CheapTrick, D4C, synthesis and supporting FFT/common functions are compiled; no command-line or audio I/O tools are included.
* **SonicSafe**: pinned project output processing, copied without changes from Sonic's original. The main pipeline fills buffers before assignment for Firefox. Playback goes through this chain live; WAV export is processed through it offline.

The manifest records SHA-256 hashes for the shipped assets. The English-only data pack and original upstream source links must accompany redistributed builds.
