---
name: nervulizer-math-composer
description: >-
  Hand-code mathematically coupled, ear-verified MIDI compositions designed for
  the NERVulizer real-time mathematical visualiser. Use when asked to compose a
  mathematical song, embed MATH_VIS metadata for NERVulizer, pair a MIDI with
  exact visualiser geometry (Phyllotaxis, Kepler Lissajous, Euler Tonnetz,
  Hofstadter Butterfly, EVA MAGI), or audition MIDI renders by ear.
---

# NERVulizer Mathematical Music Composer

Compose hand-coded MIDI pieces where the mathematical structure IS the score and drives NERVulizer's live visualisers with 1:1 fidelity.

## Core Principles

1. **Hand-Coded Musicality First**
   - Write every generator by hand in Python (`mido` + `math_engine`). Never dump raw chaotic coordinates directly into chromatic pitches.
   - Lock mathematical events onto a musical tonal anchor, recurring 2–4 bar motif, and tight rhythmic grid (or intentional breath-driven *ma* phrasing when writing non-metric styles).
   - Land primary structural pivots at the Golden Section (`38.2%` pivot, `61.8%` climax) with a genuine tessitura/register rise toward the climax and calm resolution in the coda.

2. **Strict Visualiser Truth (Zero Fake Animation)**
   - Every visual motion must correspond directly to real sounding notes:
     - **Radius / height = pitch / frequency**, never elapsed progress time.
     - **Lissajous lobes = exact Hz ratio** $f_y / f_x = 2^{(p_y - p_x)/12}$.
     - **Tonnetz triangles = live sounding triads** on the 1739 Euler lattice `pc = (c * 7 + (r // 2) * 1 + (r % 2) * 4) % 12`.
     - **Drum rings = live channel 9 hits only** (zero ghost dots on silent bars).
   - Embed exact `MATH_VIS:{...}` JSON in Track 0 (`MetaMessage("text", text="MATH_VIS:...")`). See `references/VISUALISER_PROTOCOL.md` for schemas.

3. **GeneralUser-GS SoundFont Craft**
   - Read `references/COMPOSITION_NOTES.md` and `references/MUSIC_THEORY_BIBLE.md` before picking instruments.
   - Prefer clean timbres (`0` Piano, `4` Rhodes, `11` Vibes, `33` Finger Bass, `38` Filtered Sub Bass `NRPN FC -2000`, `46` Harp, `48`/`49` Strings with `CC 11` swells, `62` Filtered Synth Brass, `77` Shakuhachi with pitch-bend *meri/kari*, `90` Polysynth, `25` TR-909 Drums).
   - Avoid harsh exposed `30` Distortion Guitar, `28` Muted Guitar, unfiltered `81` Sawtooth, and high `9` Glockenspiel spam.
   - Keep arrangements lean (5–8 voices), peak amplitude `~0.60–0.85`, with real silence/breathing room before drops.

4. **Mandatory Ear & Visual Audit Workflow**
   Never judge a song by numerical metrics alone. Before finishing any composition:
   1. Generate the `.mid` file cleanly (deduplicated overlapping notes, sorted `(tick, priority)` with `note_off < cc < note_on`).
   2. Render intro, drive/middle, breakdown/build, climax, and coda clips through FluidSynth (`GeneralUser-GS.sf2`) -> `ffmpeg` MP3.
   3. **Listen to every clip directly by ear** (via `read_file` on the MP3) and fix any harsh timbre, rhythmic stiffness, harmonic clash, or flat dynamics.
   4. Render headless visualiser frames at low-pitch, climax, and coda timestamps via `SDL_VIDEODRIVER=dummy` and inspect the PNGs to verify visual accuracy and legibility.

## Step-by-Step Composition Procedure

1. **Choose the Mathematical Coupling**
   - Pick a mathematical object whose geometry naturally maps to pitch, harmony, or rhythm:
     - *Pitch Phyllotaxis* (`golden_phi_attractor`): Fibonacci Sturmian harmony + Bartók intervals (`2, 3, 5, 8` st) + true rising/contracting pitch arc.
     - *Keplerian Resonance & Lissajous* (`kepler_lissajous`): Integer orbital periods (`16, 8, 4, 2, 1, 0.5, 0.25` beats) + consonant frequency ratios (`2:1`, `3:2`, `4:3`, `5:4`).
     - *Quantum Tonnetz Butterfly* (`quantum_tonnetz`): Harper eigenvalues $H(\alpha=p/q)$ + Neo-Riemannian `P/L/R` Tonnetz walk + Bjorklund Euclidean rhythms `E(k, 16)`.
     - *Universal Tactical* (`eva_magi`): Works on any MIDI, including microtonal pitch-bend / breath-driven works.
2. **Design Macro Form & Harmonic Anchor**
   - Define 4–5 distinct acts (Intro -> Act I -> Pivot/Breakdown -> Climax -> Coda) with Tymoczko minimal-$L_2$ voice leading (`math_engine.minimal_voice_leading`).
3. **Write the Generator Script**
   - Emit Track 0 metadata (`track_name`, `text="MATH_VIS:..."`, `time_signature`, `set_tempo`).
   - Apply expressive MIDI sculpting: `CC 11` swells, `CC 64` bar-reset sustain, `NRPN` filter cutoff shaping, `pitchwheel` microtonal inflections where idiomatic, and subtle velocity/timing humanization.
4. **Verify By Ear & Headless Visuals**
   - Render MP3 slices + PNG snapshots, inspect both, iterate until both sound musical and look mathematically faithful.

## References

- `references/VISUALISER_PROTOCOL.md` — Exact `MATH_VIS:` JSON keys and visualiser mappings for NERVulizer.
- `references/MUSIC_THEORY_BIBLE.md` — 160-source distilled theory handbook (Golden Ratio form, harmony, rhythm, motif craft).
- `references/COMPOSITION_NOTES.md` — GeneralUser-GS timbre catalog and strict visualiser rules.
