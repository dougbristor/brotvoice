# Brotvoice

**Status: engine code only. No voice ships with it, and it does not speak as it stands.** Brotvoice is a prototype of a
speech engine that runs in the browser, with no server and no speech service: a page asks for speech, and a worker runs
the phoneme front end, a text-to-speech model and a voice font. The two voices it was built around were removed on
2026-11-27 ([RECEIPTS.md](RECEIPTS.md)). Asked to speak now, the worker refuses and says that no voice ships with it.

The Brot's tiny voice is a separate project with its own engine: [brv](https://github.com/dougbristor/brv).

**Website: [bristorbrot.org](https://bristorbrot.org)** · Licence: **GPLv3** (see [LICENSES.md](LICENSES.md) for what is
under what)

## What is here

- `voice/browser-client.js`, `voice/browser-worker.js`, `voice/speech.js`: the engine. A page asks for speech, a
  worker does all the work (phonemes, the model, the voice font). Playback sends the raw speech through the safety
  chain live, and WAV export uses a copy processed through the chain. Nothing leaves the page, and cancelling stops synthesis at once. `speech.js` also has an optional
  development path to a local Python voice service (`?engine=python`); that server is not in this repository, and the
  default is the browser engine.
- `voice/safe_chain.js`: the output chain every sound passes through (high-pass and low-pass cuts, a limiter, a hard
  clip and a volume cap), kept after laptop speakers were damaged by an earlier sound engine.
- `voice/ATTRIBUTION.md`, the licence texts and the manifests: where each part comes from.
- [`SOURCE.md`](SOURCE.md) and `source/`: the source offer for the GPL phonemizer, with the script that trims its data. The phonemizer is upstream's, re-mediated for this site; this project adds nothing new to it.
- [`MANIFEST.sha256`](MANIFEST.sha256): the SHA-256 of the 17 files of the engine as built, without a voice, including
  the ones that are not in this repository (the WebAssembly engines and the phoneme data). It records exactly which
  bytes were meant, so a copy of the engine anywhere can be checked against it:
  `sha256sum -c MANIFEST.sha256` run in a folder that has all 17 files.

## What is not here yet

- The binaries: the speech runtime, the phonemizer and the WORLD vocoder. They are
  named and hashed in the manifest, and the source for each is linked from `voice/ATTRIBUTION.md`. They will be
  added when the licence layout for redistributing them is settled.
- A voice. Speech to text on the device (not started), voice cloning and coordinate-addressed voices (not done).
- A test suite in this repository. The prototype was checked in its home workspace; those checks move here with the
  code.

## Licence

Code is [GPLv3](LICENSE), because the phonemizer WebAssembly contains eSpeak NG (GPLv3) and the engine calls
straight into it. Other included parts keep their own terms. Copyright
(c) 2026 Doug Bristor. [LICENSES.md](LICENSES.md) lists every file's terms.

Brotvoice is a leaf: other projects use it, and nothing from it flows back into the MIT projects
([bristorbrot](https://github.com/dougbristor/bristorbrot) and the others).
