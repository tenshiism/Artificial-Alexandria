# Ear-Verified Composition & Visualiser Notes (For Next Session)

## 1. Golden Rule: Listen By Ear Every Iteration
- NEVER judge a `.mid` by numerical FFT/RMS metrics alone (`mix_critic.py` scored harsh, buzzy tracks 100/100).
- Render start, middle, breakdown, climax, and outro clips via FluidSynth (`GeneralUser-GS.sf2`) -> MP3 and listen directly with `read_file`.

## 2. Genre Focus & GeneralUser-GS.sf2 Ear-Verified Timbres
- **User's favorite genres:** Rock n Roll and EDM (by a mile) — prioritize punchy, high-energy EDM & Rock sound design over mellow ballads.
- **Avoid as exposed leads:** High-octave Distortion Guitar (`30`), Muted Guitar (`28`), unfiltered Sawtooth (`81`), heavy pitch-bend scoops on Sax (`66`) / Muted Trumpet (`59`), high Glockenspiel (`9`) spam.
- Keep arrangements lean (`5–7` instruments) with breathing space and no clipping (`peak ~ 0.65–0.88`).

## 3. Pure Mathematics -> Music & Real Visualisers
- **Strict Visualiser Truth:** NEVER draw a polygon, dot, or visual trigger on screen unless an actual note/drum is playing on that exact beat/step.
- **Golden Ratio ($\phi \approx 1.618$) Form:** Land the main EDM drop or Rock climax/solo at the **61.8% Phi Point** (secondary pivot at 38.2%) using Fibonacci phrase proportions (don't use raw $\phi$ frequency ratios as pitches, which sound out-of-tune).
- **What worked (`Quantum_Tonnetz_Butterfly.mid`, listened to 3x, "almost good"):**
  - Real coupled math: 1976 Hofstadter Butterfly (`H(alpha=p/q)` eigenvalues + eigenvector IPR localization) + 1739 Euler Tonnetz (`P/L/R` equilateral-triangle reflections + Tymoczko minimal $L_2$ voice leading) + Bjorklund Euclidean rhythm polygons `E(k, 16)`.
  - Quantize mathematical events cleanly to a musical 16th-note groove so it actually grooves instead of sounding like scattered unrhythmic pings.
  - Visualisers must render real mathematical graphs whose exact intersections/triangles/polygons ARE the score (never slap a piano on a fake sine graph or draw stock-market line charts).

## 4. Pushing From "Almost Good" -> Great Next Time
- **Thematic Return & Tonal Anchor:** Constrain the Euler Tonnetz PLR walk to return to a home region/cadence every 8–16 bars so the ear feels real tension, departure, and home resolution instead of drifting indefinitely.
- **Memorable Recurring Motif:** Derive a short, recognizable 2–4 bar rhythmic/melodic motif from the dominant Harper IPR eigenstate and develop/restate it across acts (variation, inversion, climax lift) rather than generating unrelated notes each bar.
- **Stronger Section Contrast:** More deliberate silence/space before drops, cleaner dynamic phrasing on drums, and crisp upper-mid air without harsh synths.

## 5. Workspace Boundaries
- Never kill or close the user's open `midi_visualizer.py` window.
- Never delete `songs\math\1\` (especially `math_02_Hofstadter_Butterfly.mid`) or older folders unless explicitly requested.
