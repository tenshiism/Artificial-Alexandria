# NERVulizer `MATH_VIS:` Metadata Protocol

Embed a single MIDI text meta-event on Track 0 at tick `0`:

```python
MetaMessage("text", text="MATH_VIS:" + json.dumps(meta, separators=(",", ":")), time=0)
```

When a `.mid` file is opened or dropped into **NERVulizer**, it parses `MATH_VIS:` automatically and launches the matching visualiser.

## Common Fields (All Visualisers)

| Field | Type | Description |
| :--- | :--- | :--- |
| `type` | `string` | Visualiser registry key (required). |
| `title` | `string` | Song title shown in HUD. |
| `subtitle` | `string` | Short technical subtitle (BPM, key, structure). |
| `bpm` | `float` | Base tempo in BPM. |
| `beats_per_bar` | `int` | Beats per bar (default `4`). |
| `total_bars` | `int` | Total bar count of the piece. |

## Recommended Visualiser Keys

### 1. `kepler_lissajous` — Kepler Lissajous Harmonic Oscilloscope (Universal)
- **Left:** Exact XY Lissajous oscilloscope driven by lowest (`X`) and highest (`Y`) live sounding frequencies $f = 440 \cdot 2^{(p-69)/12}$.
- **Top-Right:** 7-orbit Keplerian transit sequencer (planets illuminate and fire meridian lasers only when active).
- **Bottom-Right:** Live 6-second MIDI pitch-height ribbon (`MIDI 24..96`).
- **Extra keys:** `root_pc` (`0..11`), `orbit_periods` (list of 7 floats in beats, outer -> inner), `orbit_labels` (list of 7 short tags).

### 2. `golden_phi_attractor` (alias `golden_phyllotaxis`) — Pitch-Mapped Golden Phyllotaxis (EVA MAGI Edition, Universal)
- **Left:** Vogel golden-angle ($137.508^\circ$) phyllotaxis where radius maps strictly to live MIDI pitch $r \propto ((p - 31)/64)^{0.78}$ and Fibonacci parastichies (`+5` P4, `+8` m6, `+13` m9) light up on live sounding intervals.
- **Top-Right:** Live 1739 Euler Tonnetz (`pc = (c * 7 + (r // 2) * 1 + (r % 2) * 4) % 12`).
- **Bottom-Right:** Live 16-step drum ring (channel 9).
- **Extra keys:** `root_pc` (`0..11`).

### 3. `eva_magi` — EVA MAGI-01 Tactical Interface (100% Universal)
- Works on any MIDI with zero extra keys: 14-band pitch defense gauges, 16-channel phosphor telemetry, 3-core `BALTHASAR-2` / `CASPER-3` / `MELCHIOR-1` register consensus nodes, 3D AT-field gyroscope, live synthesized harmonic waveform, and 6 neural penetration bars.

### 4. `quantum_tonnetz` — Hofstadter Butterfly + Euler Tonnetz + Euclidean Ring
- **Extra keys:** `q_max` (Farey denominator cap, e.g. `12`), `start_pc` (`0..11`), `start_maj` (`bool`), `ops` (string of per-bar Neo-Riemannian `"P"`, `"L"`, `"R"`, `"I"` operations). Falls back cleanly to live sounding notes when `ops` is omitted.

### 5. `harmonic_duffing` — Driven Nonlinear Duffing Phase Space (Universal)
- **Extra keys:** `root_pc` (`0..11`).

### 6. Classic & Dynamical Visualisers
- `e8_sphere`, `hofstadter_butterfly`, `lorenz_attractor`, `orbifold_torus`, `einstein_monotile`, `riemann_zeta`
- `game_of_life`, `mandelbrot_orbit`, `collatz_hailstone`, `penrose_quasicrystal`, `boids_flock`, `turing_patterns`, `vortex_fluid`, `double_pendulum`, `markov_graph`, `chladni_modes`
