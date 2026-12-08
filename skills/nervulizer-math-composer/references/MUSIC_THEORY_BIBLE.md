# MUSIC THEORY & MATHEMATICAL COMPOSITION BIBLE
*Permanent engineering handbook for hybrid Rock / EDM / pure-math composition & General MIDI / SoundFont production.*

---

## 1. Golden Ratio ($\phi \approx 1.618$) & Macro-Architecture
- **Core Proportions**: Primary Climax / Main Drop = `round(TotalBars * 0.618)`; Sub-Peak / Breakdown / Structural Pivot = `round(TotalBars * 0.382)`.
  - **128-Bar Track**: Sub-peak/Breakdown @ **Bar 49** (`48.8`); Main Drop/Climax @ **Bar 80** (`79.1`).
  - **96-Bar Track**: Sub-peak @ **Bar 37** (`36.7`); Main Drop @ **Bar 60** (`59.3`).
  - **64-Bar Track**: Sub-peak @ **Bar 25** (`24.4`); Main Drop @ **Bar 40** (`39.6`).
- **Fibonacci Structural & Rhythmic Scaling** (`1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89`): Use Fibonacci proportions for movement lengths, thematic entries, dynamic peaks (Bartók, Debussy), or additive time-signature cycles (e.g., Tool *Lateralus*: `9/8 + 8/8 + 7/8 = 24`, referencing $F_{16}=987$).
- **128-Bar Golden Section Hybrid Rock-EDM Blueprint**:
  - `Bars 1–16` **Intro** (groove setup, motif tease, low density) → `Bars 17–48` **Verse / Drive** (core riff + pocket) → `Bars 49–64` **Breakdown [38.2%]** (strip sub/kick, lush harmony/theme) → `Bars 65–79` **Main Build-Up** (rising density/pitch/snare roll, **Bar 79 Beat 4 = Pre-Drop Silence**) → `Bar 80` **Golden Climax / Main Drop [61.8%]** (full-spectrum release) → `Bars 81–112` **Drop Evolution / Guitar-Synth Solo** → `Bars 113–128` **Outro**.
- **Hypermeter & Energy Curve**: Treat 4-bar / 8-bar blocks as macro beats (**Bar 1 Strong – Bar 2 Weak – Bar 3 Med – Bar 4 Weak/Cadential**). Align phrase peaks and chord roots with strong hyperbeats; use **elision** (cutting Bar 8 straight into next Bar 1) for relentless forward drive. **Rule**: *Make valleys deep so peaks hit harder.*

---

## 2. EDM Arrangement, Tension/Release & Drop Engineering
- **The 5-Step Drop Sequence**:
  1. **The Dip**: Starve low-end (kill kick + sub) and thin arrangement in the breakdown.
  2. **The Climb (8–16 bars)**: Escalate snare rolls (`1/4 → 1/8 → 1/16 → triplets`), climb motif pitch each bar, sweep high-pass filter (thinning lows), open reverb/width, sustain a dominant pedal (`V`) or pitched riser.
  3. **Peak Tension**: Land on unresolved harmony (`V`, `sus4`, `dim7`, chromatic climb) at maximum rhythmic density.
  4. **The Breath (Pre-Drop Silence)**: Mute *everything* for 1 beat or 1/2 bar (e.g., Beat 4 of final build bar), or leave only a dry vocal/snare transient. Clears ear masking and spikes startle anticipation.
  5. **The Release**: Slam full-spectrum kick + sub-bass + lead hook together on **Beat 1** of the drop.
- **Core EDM Progressions**: Anthem `vi–IV–I–V` (Am–F–C–G); Euphoric Trance `i–VI–III–VII`; Soulful House `ii7–V7–I` or `iv–I`.
- **Voicing & Supersaw Rules**: Use **open/spread triads** (sub owns root; mid owns 3rd/5th; high owns 7th/9th/octave) and smooth common-tone inversions; use slash chords (`F/G`) for progressive lift. Stack 5–7 detuned saws, **HPF 200–300 Hz**, dip harsh `2–4 kHz`, pre-delay reverb `20–40 ms`.
- **Sidechain-Feel Phrasing & Call-and-Response Bass**:
  - Lock bass/pad volume ducking (or CC11 pumping envelope) to the kick grid (1/4 or 1/8 note bounce) so low-end never collides (`40–120 Hz`).
  - **Call & Response**: Bars 1–2 high melodic stab/lead asks a rhythmic question → Bars 3–4 bassline answers in the open pocket with a growl, pitch slide, or syncopated roll while upper layers back off.

---

## 3. Rock & Roll, Hard Rock & Progressive Riff Craft
- **Power Chords (`1–5–8`)**: Omit the 3rd → harmonically neutral canvas that slides freely across parallel modes without clashing with distortion overtones.
- **Modal Interchange & Rock Modes** (borrowing from parallel modes over a shared root):
  - **Arena / Hard Rock Cadence**: `I – bVII – bVI (– V – I)` (e.g., `A5–G5–F5–E5–A5`).
  - **Mixolydian** (`1 2 3 4 5 6 b7`): `I – bVII – IV` — blues-rock/grunge swagger (`bVII` substitutes for `V`).
  - **Dorian** (`1 2 b3 4 5 6 b7`): `i – IV` — bright, heroic, driving minor jam groove.
  - **Phrygian** (`1 b2 b3 4 5 b6 b7`): `i – bII` (`E5–F5`) — menacing, heavy metal / industrial bite.
- **Riff Syncopation & Prog Time**:
  - Displace accents onto `&` beats and 16th upbeats; tie power chords over bar lines; lock guitar + bass + kick in tight **unison riffs**.
  - Use **additive odd meters** (`7/8 = 3+3+1` or `2+2+3`) or shift a 4/4 riff forward by dropping one 16th per bar.
- **Solo Escalation Blueprint**: Start grounded in **Minor Pentatonic + 9th** (`1 2 b3 4 5 b7`, plus `b5` blues passing tone & wide string-skipping leaps) → escalate into **Harmonic Minor** (`1 2 b3 4 5 b6 7`) exploiting the dramatic `b6–7` augmented 2nd and magnetic `7→1` leading tone, paired with triplet/quintuplet rhythmic modulation.
- **Rock Drum Pocket & Fills**: Anchor backbeat snare strictly on **Beats 2 & 4**; create tension with syncopated kicks (`&` of 2, 16th before 3); start transition fills on the **`&` of 4** dumping onto Beat 1 of the new section. Contrast tight palm-muted/closed-hat verses against wide, open-crash choruses.

---

## 4. Melody, Motif & Counterpoint Craft
- **Antecedent–Consequent Period (8 Bars)**:
  - *Bars 1–4 (Antecedent / Question)*: Introduce 1–2 bar motif, arch contour, end unresolved on Half Cadence (`V`, scale degree $\hat{2}$ or $\hat{5}$).
  - *Bars 5–8 (Consequent / Answer)*: Mirror opening rhythm/shape, hit equal or higher peak, resolve cleanly to Tonic Authentic Cadence (`I`, $\hat{1}$).
- **Contour & Leap Recovery Rule**: Favor **~65–75% stepwise (conjunct) motion** for singability + strategic leaps for drama. **Mandatory Recovery**: Any melodic leap larger than a 4th (>5 semitones) MUST reverse direction and recover stepwise. Aim for clear **arch contours** with one unique apex per phrase.
- **Tension & Resolution Mechanics**:
  - Land strong beats on **Chord Tones** or **Guide Tones (3rds & 7ths)** that voice-lead smoothly across chord changes (`7th of ii → 3rd of V`).
  - Weave **Non-Chord Tones** on weak beats: *Passing Tone* (step→step same dir), *Neighbor Tone* (step→step back), and *Suspension* (prepared chord tone held across chord change, resolving **step down** e.g. `4→3`).
- **Hook Memorability Formula**: Craft a punchy 1–2 bar **rhythmic motif** → repeat strictly/sequentially 2–3× to stamp memory → apply **micro-variation** on iteration 4 (truncation, extension, off-beat displacement, or pitch inversion). Tie hook accents directly to kick/snare hits.
- **Counter-Melody Independence**: Default to **contrary motion** (lead rises → counter falls) and **oblique motion** (one holds while other moves). Avoid parallel 5ths/8ves. Invert rhythmic density (active counter during sustained lead notes; hold during busy lead phrases) and occupy a separate octave/timbre.

---

## 5. Advanced Harmony, Voice Leading & Pedal Tension
- **Functional Engine**: `Tonic (I, vi) → Predominant (IV, ii) → Dominant (V, vii°) → Tonic`.
  - Cadences: **PAC** (`V→I` root pos, $\hat{1}$ top = full stop), **IAC** (inverted/non-$\hat{1}$), **Plagal** (`IV→I` reflective), **Deceptive** (`V→vi` extends phrase), **Half** (`→V` comma).
- **Chromatic Push**:
  - **Secondary Dominants (`V7/x`)**: Precede any diatonic target (`ii, IV, V, vi`) with its own dominant 7th (e.g., `A7→Dm` in C).
  - **Tritone Substitution (`SubV7`)**: Replace `V7` with the `Dom7` a tritone away (same 3rd/7th tritone inverted) → smooth chromatic bass `ii7 → bII7 → I` (e.g., `Dm7 → Db7 → C`).
- **Neo-Riemannian Tonnetz & PLR Operations** (parsimonious 1-voice shifts):
  - `P` (Parallel: `C↔Cm`, ±1 semitone), `R` (Relative: `C↔Am`, ±2 semitones), `L` (Leading-Tone Exchange: `C↔Em`, ±1 semitone).
  - **Chromatic Mediants**: `PL` (`C→Ab`), `LP` (`C→E`) for epic, non-functional lift. Chain alternating `L–P` for **Hexatonic 6-chord cycles** or `P–R` for **Octatonic cycles**.
- **Tymoczko Voice-Leading Geometry**: Treat $n$-note chords as points in orbifold $\mathbb{T}^n/\mathcal{S}_n$; optimal voice leading = shortest non-crossing path (hold common tones, move remaining voices by 1–2 semitones).
- **Pedal Points & Ostinatos**: Hold a constant bass root/dominant pedal (palm-muted open string or sub drone) while upper chords shift consonant→dissonant→consonant; or lock a fixed 16th-note synth arpeggio ostinato while changing the bass/harmony beneath it.

---

## 6. Mathematical Music, Euclidean Rhythms & Psychoacoustics
- **Bjorklund / Euclidean Rhythms $E(k, n)$** (distribute $k$ hits as evenly as possible across $n$ steps):
  - $E(3,8) = \text{[X . . X . . X .]}$ (Tresillo — instant syncopated rock/EDM kick or riff skeleton).
  - $E(5,8) = \text{[X . X X . X X .]}$ (Cinquillo) | $E(5,12) = \text{[X . . X . X . . X . X .]}$ (Bossa).
  - $E(5,16)$, $E(7,16)$, $E(9,16)$: Use for hi-hat accents, ghost snares, or synth-bass syncopation; rotate phase for fresh grooves.
- **Polymeter & Human Micro-Timing**:
  - Layer a **5-beat or 7-step synth ostinato** over a steady **4/4 rock drum groove** so phase realigns every `LCM` beats.
  - Break robotic quantization: subtle swing on 16th off-beats; **pull snare back (+5–15 ms)** for fat rock weight; **push hi-hats/arps forward (-3–8 ms)** for nervous urgency.
- **Harmonic Series & Plomp–Levelt Consonance**:
  - Pure ratios (`2:1` 8ve, `3:2` P5, `4:3` P4, `5:4` M3, `6:5` m3) minimize partial beating. Roughness peaks at **~25% of cochlear critical bandwidth** (Helmholtz/Plomp–Levelt).
  - **Acoustic Register Law**: Critical bandwidth widens in the bass → **NEVER voice closed 2nds/3rds below C3 (~130 Hz)**. Space bass by octaves/5ths; place tight triads/7ths in mid-high registers.
- **Fractals, Chaos & Spectral Mapping Without Losing Musicality**:
  - Map **Lorenz attractor** $(X,Y,Z)$ or **L-systems** (`A→AB, B→A`) or **$1/f$ pink noise** to pitch, duration, and velocity/timbre—**ALWAYS pass through a quantization/harmony gate** (snap to active scale/mode, weight chord tones on strong beats). Stay on the **edge of chaos** (bounded variation around attractor lobes = organic non-repeating theme).
  - Derive additive/spectral chord voicings from Fourier overtone series (`1f, 2f, 3f...`) and Chladni nodal symmetries.

---

## 7. Orchestration, Frequency Separation & GM / SoundFont Craft
- **Vertical Frequency Real Estate (Fix in Arrangement First!)**:
  - **Kick**: Thump `50–90 Hz` | Cut box `300–500 Hz` | Click `2–5 kHz`.
  - **Bass**: Sub `60–100 Hz` (pick opposite pocket from kick!) | Cut mud `200–500 Hz` | Rock growl `700 Hz–1.5 kHz`.
  - **Guitars / Mid Synths**: **HPF `80–120 Hz`** | Carve `300–500 Hz` | Bite `1.5–3.5 kHz` | Tame fizz `4–6 kHz`. Pan rhythm guitars hard L/R to leave dead-center open for kick, snare, bass, and lead.
  - **Low-Mid Mud Zone (`200–500 Hz`)**: Stagger instruments by octave or alternate rhythmically instead of stacking identical middle-register chords.
- **Hybrid Rock + Electronic Timbre Pairing in General MIDI (GM)**:
  - *Bass*: Layer **Prog 39/40 (Synth Bass 1/2)** for sub weight + **Prog 34/36 (Electric Finger/Slap Bass)** for mid-range grit & pluck.
  - *Guitars + Synths*: Double buzzy **Prog 30/31 (Overdriven/Distortion Guitar)** in unison or octaves with **Prog 81/82 (Lead Square/Sawtooth)** for Pendulum/Muse/NIN hybrid wall-of-sound.
  - *Glue*: Keep **Prog 90/95 (Warm/Halo Pad)** wide and tucked low; double heavy palm-muted riffs with a tight sub-octave synth.
- **GM Velocity & MIDI CC Programming**:
  - **Velocity**: Consistent `90–110` for pulsing synth arps; dynamic `30–50` ghost notes vs `115–127` backbeat snares on Channel 10; apply **±5–10 randomization** to prevent machine-gun artifacts.
  - **CC7 vs CC11**: Set static track mix on **CC7 (Volume)**; automate swells, phrasing, and sidechain-feel ducking on **CC11 (Expression)**.
  - **CC1 (Mod Wheel)**: Add vibrato/filter sweeps on sustained guitar/synth lead peaks. **CC91 (Reverb)**: Keep sub-bass dry (`0`); push reverb on pads, risers, and chorus snares.

---

## 8. Anti-Slop Generative & Composition Checklist (CSP + Markov Rules)
Never let raw stochastic walks dictate structure. Enforce a **Macro-CSP blueprint** (Golden Ratio bar map, chord progression, energy curve) above micro-level generators, and verify all 8 gates before export:
- [ ] **Golden Ratio Form**: Main drop/climax lands at ~61.8% (`±2` bars) and breakdown/pivot at ~38.2%?
- [ ] **Pre-Drop Breath**: Explicit 1-beat or 1/2-bar silence/pullback immediately before the main drop?
- [ ] **Energy Contrast**: Verses/breakdowns stripped in low-end & density so choruses/drops visibly surge?
- [ ] **Motif Identity & Recall**: Distinct 1–2 bar rhythmic hook established early and recalled/varied across sections?
- [ ] **Melodic Grammar**: ~65–75% stepwise motion, every leap > 4th followed by opposite stepwise recovery, chord/guide tones on strong beats?
- [ ] **Anti-Monotony Entropy**: Immediate consecutive-repeat cap, pitch-variety floor, and rhythmic density variation enforced?
- [ ] **Zero Low-Mid Mud**: No closed triads/2nds below C3; instruments separated by register, timbre, and pan?
- [ ] **GM Expressiveness**: Velocity humanization (`±5–10`), ghost notes (`30–50`), backbeats (`115–127`), and CC11/CC1 curves programmed?
