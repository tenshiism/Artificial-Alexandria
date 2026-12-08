# Artificial Alexandria

A curated library of reusable AI agent skills for mathematical music composition and real-time audio-visual synthesis.

## Included Skills

### `nervulizer-math-composer`
Guides an AI agent to hand-code mathematically rigorous, ear-verified MIDI compositions paired 1:1 with the [NERVulizer](https://github.com/tenshiism/NERVulizer) real-time mathematical visualiser.

- **Strict visualiser truth:** Every visual dimension (pitch-to-radius phyllotaxis, exact-Hz XY Lissajous curves, 1739 Euler Tonnetz triads, 16-step drum rings, Keplerian orbital transits) is computed strictly from live sounding MIDI notes.
- **Ear-first verification:** Mandates FluidSynth (`GeneralUser-GS.sf2`) -> MP3 auditioning before delivery instead of relying on numerical scores.
- **References included:** `MUSIC_THEORY_BIBLE.md`, `COMPOSITION_NOTES.md`, and `VISUALISER_PROTOCOL.md`.

## Installation (Antigravity / Compatible Agents)

Copy `skills/nervulizer-math-composer/` into your workspace `.agents/skills/` directory:

```bash
cp -r skills/nervulizer-math-composer <workspace>/.agents/skills/
```
