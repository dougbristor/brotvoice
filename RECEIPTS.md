# Brotvoice receipts

Till receipts: newest first, one per change a reader can see and one per correction. Each is short, and enough to
trace the change back to its commit.

- **change**: what changed, who asked for it, the check that proves it (and the planted fault that check catches), and
  the commit.
- **correction**: what was claimed before, what was wrong with it, and what made someone look.

## 2026-12-19 · correction · the licence note that stopped GitHub recognising GPL-3.0

- **Claimed:** `LICENSE` could carry a note about other parts under the copyright line.
- **Wrong:** with the note, GitHub no longer read the file as GPL-3.0. The note is removed; `LICENSES.md` already says it.
- **Tell:** reading the repository's licence field back after the push.

## 2026-12-19 · change · attribution: name and address restored

- **What:** `LICENSE` carries Doug Bristor's name and public address; added `CITATION.cff` and `.mailmap`.
- **Asked:** Doug Bristor, 2026-12-19. Minded by the git seat.

## 2026-11-27 · change · both voices removed; the engine ships no voice

- **What:** the two voices the engine named are gone: `northern_english_male` medium and an older Piper `alba` medium.
  Both were fine-tuned from Piper's en_US `lessac` voice, whose training data (Blizzard 2013) is licensed for
  non-commercial research only. For `alba` that comes from the model card kept with the build this repository was cut
  from. Three files are removed (model card, voice config, compact-model manifest), and four lines leave
  `MANIFEST.sha256` (those three and a model file that was never in git): 17 lines remain. The worker names no voice and
  refuses with "No voice ships with Brotvoice." README, `LICENSES.md`, `voice/ATTRIBUTION.md` and `SOURCE.md` follow.
  `voice/safe_chain.js` is re-synced; one code comment changed. `SOURCE.md` no longer calls the host's copy of the
  source complete on its own.
- **Asked:** Doug Bristor, 2026-11-27.
- **Checked by:** the worker's own settings check, run in Node, refuses both old voice names; the previous worker
  accepts them. The in-repository files listed in `MANIFEST.sha256` verify against it. No sound was played.
- **Not changed:** earlier commits, and the `source-20261101` tag, still hold the three removed files. No voice model
  weights were committed to this repository. The web host was not touched or checked. No new voice is added.

## 2026-11-01 · change · source offer inside ESPEAK-LICENSE (held until the host has the source folder)

- **What:** `voice/vendor/phonemizer/ESPEAK-LICENSE` now starts with a short notice (what the served files are, that the
  project adds nothing new to them, where the source is: the host folder `lib/voice/source/` and the GitHub release, and the
  served hashes), then the GPLv3 text. `MANIFEST.sha256` and `SOURCE.md` carry the new hash.
- **Asked:** Doug Bristor, 2026-11-01: the licence file travels with the files on the host, so it carries the information
  in the file itself; a separate notice could be lost from the pair. Agreed with caro.
- **Checked by:** the GPLv3 text after the notice is byte-identical to the previous file (sha256 `3972dc97…`, 35149 bytes,
  re-hashed on the cut). Not yet true on the host: the source folder must be uploaded in the same step as this file, because
  the notice names it.

## 2026-11-01 · correction · `voice/speech.js` played around the safety gate

- **Claimed before:** `voice/safe_chain.js` is the one chain every sound passes through (README and its header).
- **Wrong:** the published `voice/speech.js` (`0c909e04…`) played its buffer through a gain node straight to
  `ctx.destination` in `play()`. The processed buffer had been through the offline chain, but the live path did not use
  `SonicSafe.dest(ctx)`, which the rule requires.
- **Tell:** sonic ruled on it on 2026-11-01 while checking the graph. The same file is on the host, but no site page
  imports `lib/voice/speech.js` (the pages play through `browser-client.js` and `SonicSafe` themselves), so the live voice
  was not affected (caro, 2026-11-01); this repository's copy was the only public instance of the fault.
- **Fixed:** `voice/speech.js` replaced whole by the fixed file (`6241a7c4…`): live playback goes through
  `SonicSafe.dest(ctx, .3)` once; the processed buffer is kept for WAV export and hashes, so exports are unchanged. The
  page must load `safe_chain.js` before `speech.js`. `MANIFEST.sha256` updated.
- **Checked by:** caro, muted in headless Chromium with sonic's graph check: one edge into the live output, from the
  chain's master; peak through the chain 0.15, under the 0.3 cap; the old file fails sonic's verdict as the plant.
  The host copy was updated to the same bytes on 2026-11-01.

## 2026-11-01 · change · speaker-safety gate header recut

- **What:** `voice/safe_chain.js` replaced whole by sonic's copy (sha256 `e32f53a1…`, was `15ab680f…`). Only the five
  header comment lines changed: the internal names are gone and the header says what the file is, that all Brot sound
  goes through `SonicSafe.dest(ctx)` and never `ctx.destination`, and the rules. `MANIFEST.sha256` line updated.
- **Asked:** Doug Bristor; wording from git, edited and applied by sonic, who owns the file.
- **Checked by:** sonic ran `safe_probe_run` and `safe_graph_check` on the result, both ALL PASS, with their planted
  faults failing as they should; lines 6 onward are byte-identical to the previous file (re-diffed here). Nothing was played.
- **Not changed:** a code comment further down still says "SAFE-A found", an internal label; it is sonic's line.

## 2026-11-01 · change · eSpeak data files verified by a native build

- **What:** `SOURCE.md`: the eSpeak NG data row goes from inferred / six files unverified to verified. A native build of
  espeak-ng at `8593723f` was run by Doug's go (he ran it himself after the permission guard stopped the agent); its six
  compiled files equal, byte for byte, the corresponding slices of the served `piper_phonemize.data` (`8b009e05…`).
- **Checked by:** a script compared each of the six files, size and sha256, against the offsets in the trim manifest;
  all six match (en_dict 71bd330b…, intonations 3f8af65f…, phondata 4e028895…, phondata-manifest 7b387af0…,
  phonindex 3ca7b8fa…, phontab 886f3fa4…). A planted difference was not tried; the sizes and offsets also agree.
- **Still not checked:** the piper-phonemize pin (inferred), emsdk 3.1.47 (stated), and whether the WASM rebuilds to the
  same bytes (untested).

## 2026-11-01 · change · source offer for the phonemizer, worker brought up to date

- **What:** `SOURCE.md` (each served phonemizer file with its hash, the pinned upstream source, and what is verified,
  inferred or unchecked); `source/trim_phonemizer.py` (verbatim); `voice/browser-worker.js` replaced whole by the
  fixed worker (sha256 `225bf065…`, caro's byte-final stamp; the repository's copy was older than the 2026-10-19 fix);
  `MANIFEST.sha256` line for the worker updated; `LICENSES.md` and `README.md` point at the source offer.
  `voice/ATTRIBUTION.md` is left as the build's copy and still matches the manifest.
- **Asked:** Doug Bristor, 2026-11-01: publish the source for the GPL parts, keep copies of the upstream source on GitHub under their licences so the offer holds if upstream goes, and say plainly that this project adds nothing new to the phonemizer. Source packet and checks by caro. The six upstream archives (hashes in `SOURCE.md`, re-checked against caro's `SHA256SUMS` on push) are assets of the release `source-20261101`.
- **Checked by:** the 12 text files verify against the manifest; the five phonemizer hashes in the manifest equal the
  served hashes in `SOURCE.md`; the trim reproduction (caro, 2026-11-01) matches the served files byte for byte; caro's
  browser parity run passed on the worker (274/274 plans, 4/4 lowercase-break changes, Firefox and Chromium).
- **Not checked:** the six compiled eSpeak data files (native build planned), the pins marked inferred, and whether the
  published WASM rebuilds to the same bytes. `SOURCE.md` says so. The host copy of the worker still needs the same bytes
  uploaded.

## 2026-10-17 · change · repository created

- **What:** the engine code, the licence layout and the hash manifest of the 21-file voice as built; no binaries.
- **Asked:** Doug Bristor: put the voice on git, with its timestamp, before it appears on the web host. Licence GPLv3
  and name `brotvoice` chosen by Doug Bristor.
- **Checked by:** the 12 text files here all verify against the manifest, and the five engine and attribution files
  are byte-identical to their working copies. All 21 hashes in the manifest equal both the voice list from the page
  builder and the list of the files staged for the host. The manifest check fails when one byte of a file is
  changed (tried on a copy: `voice/speech.js` reported FAILED). Fable read the whole repository before it was published and checked the model's
  base-voice licence at source (non-commercial research data), which I re-read at the Edinburgh page; the README and
  LICENSES.md now say to treat the model as non-commercial. Fable also found that `voice/ATTRIBUTION.md` names parts
  that are not in this build, which LICENSES.md now says. The README's paragraph on the Bristorian orbit and the voice
  is Doug's wording, relayed by caro. Not yet read by anyone else.
