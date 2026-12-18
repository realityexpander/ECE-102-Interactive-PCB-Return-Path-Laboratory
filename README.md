# ECE-102 Interactive PCB Return Path Laboratory

**Follow the invisible half of the circuit.**

An interactive, browser-based educational laboratory for exploring PCB signal return paths, distributed capacitance, reference-plane continuity, signal integrity, and electromagnetic interference. Built as a standalone single-page HTML app for ECE-102.

<img width="857" alt="image" src="https://github.com/user-attachments/assets/ff40dc85-f252-45e5-b965-e021a6c3b48f" />

Link to live app: https://realityexpander.github.io/ECE-102-Interactive-PCB-Return-Path-Laboratory/

## Run the laboratory

- Proposed GitHub Pages URL: <https://realityexpander.github.io/ECE-102-Interactive-PCB-Return-Path-Laboratory/>
- Proposed repository: <https://github.com/realityexpander/ECE-102-Interactive-PCB-Return-Path-Laboratory>

These URLs assume the repository is created with the proposed name and GitHub Pages is enabled. The app is not deployed by this package.

Open `index.html` directly in a modern browser, or use a local static server. No external packages, network connection, build process, or backend are required for the simulation.

![Laboratory screenshot](pcb_return_path_preview_v2.png)

## Learning objectives

- Recognize that both outgoing and return currents are required for a complete circuit.
- Understand why high-frequency return current concentrates near its associated trace.
- Distinguish conduction current in copper from displacement current in the dielectric and from electromagnetic signal propagation.
- Explore the effects of trace-to-plane spacing, a plane slot, and an alternate return conductor.
- Understand the influence of digital edge speed, impedance mismatch, and propagation delay.
- Interpret relative EMI and coupling trends without confusing a teaching model with a full-wave field solver.
- Link to conversation: https://chatgpt.com/share/6b24acfa-3068-83e8-add2-60b5c918a6ac

## Three levels of exploration

| Level | Content |
| --- | --- |
| 1 — Core return path laboratory | Animated top and side views, live current-density graph, oscilloscope, propagation graph, presets, and live indicators. |
| 2 — Physical PCB laboratory | Geometry, dielectric, copper thickness, slot geometry, return-via offset, rotatable schematic 3D projection, and transverse E/H fields. |
| 3 — Advanced signal integrity laboratory | Load and source resistance, reflection comparison, neighbor gap, oscilloscope time scale, illustrative crosstalk. |

Equations and guided experiments are accessible in separate expandable panels.

## Animation modes (v2)

**Original flowing arrows (default)** reproduces the first interactive simulation's PCB geometry, six frequency positions, return-path interpolation and five-band current spread, layer-spacing geometry, capacitor symbols, arrow counts and continuous opposite-direction motion. The original teaching arrows move at 0.16 path cycles per second at 1× speed, independent of electrical frequency. The four original presets correspond to DC current, High-speed PCB, Distant ground, and Split plane. They retain the original reference geometry (with optional advanced geometry extensions). These arrows are schematic reference directions, not instantaneous AC current or electron motion. The original diagram uses clock frequency, rather than digital edge bandwidth, for its illustrative current distribution.

**Waveform current (signed)** preserves the v1 visualization: local current direction and arrow brightness respond to the calculated waveform, including AC reversal and digital zero-current intervals. This mode restores the extended frequency and speed ranges and propagation marker. Switching back to the original mode selects the nearest of its six frequency settings and clamps animation speed to the original range. Advanced parameters and calculated plots remain available in both modes. They use the independent waveform / edge-bandwidth model and may therefore indicate a different degree of confinement than the original qualitative animation. Use Waveform current for consistency with those engineering plots.

## Controls

| Control | Range / options |
| --- | --- |
| Frequency | Original: DC, 1 kHz, 10 kHz, 100 kHz, 316 kHz, 1 MHz, 3.16 MHz, 10 MHz, 31.6 MHz, 100 MHz, 316 MHz, 1 GHz; waveform: DC and fine logarithmic adjustment up to 1 GHz |
| Waveform | Square/digital, sine, triangle, repeating pseudo-random digital, DC |
| Source amplitude | 0.1–12 V (open-circuit source voltage; sine/triangle are bipolar) |
| Rise/fall time | 0.1–100 ns (digital; limited to 49% of the period to prevent overlapping edges) |
| Reference-plane distance | 0.10–2.00 mm |
| Trace width / length | 0.10–2.00 mm / 10–300 mm |
| Relative dielectric permittivity | 1–12 |
| Copper thickness | 17–70 µm (DC trace resistance only) |
| Slot | Toggle, 0.2–10 mm width, 30–70% position, 35–85% depth; drag in top view |
| Return via offset | 0–15 mm |
| Source / load resistance | 0–150 Ω / 10–1000 Ω |
| Neighbor gap | 0.1–10 mm |
| Scope scale | Auto, 0.5, 2, 10, 100 ns/div |
| Animation speed | Original: 0.2–3×; waveform: 0.1–5×, independent of physical signal frequency |
| Overlays | Conduction current, electric field/displacement, magnetic field, propagation marker |


**Run / Pause / Step / Reset:** all parameter controls update while paused; stepping advances the visualization. Original mode uses continuously moving reference arrows for all frequencies; waveform mode uses moving DC arrows and local signed current for AC/digital signals. The propagation marker is a repeating time-of-flight indicator, not an electron or an isolated waveform edge. The scope displays a moving time window. Use Enlarge for individual views. Light/dark mode and fullscreen are supported (fullscreen depends on the browser). The default palette uses blue and yellow with text labels, rather than red/green distinctions.

## Guided experiments

1. **DC current:** Observe the broad return distribution and zero steady displacement current.
2. **High-speed PCB:** Compare return-current concentration beneath the trace.
3. **Distant ground:** Increase plane spacing and inspect the 80% current width and inductance.
4. **Split plane:** Drag the slot; observe the detour and geometry proxy. The density graph still represents an intact section.
5. **Fast digital edge:** A 1 MHz clock with fast transitions has much higher spectral content.
6. **Slow digital edge:** Compare the same clock with a slower edge.
7. **Alternate return:** Remove the nearby reference in the sketch but retain a distant conductor to complete the circuit.
8. **Poor return via:** Observe the local detour caused by an offset return connection.
9. **Optimized PCB:** Use nearby reference copper and approximately matched terminations.
10. **Crosstalk:** Vary neighbor gap and plane spacing in Level 3; inspect the qualitative victim waveform.

## Electrical model and equations

The intact reference-plane model uses a quasi-static, zero-thickness microstrip approximation. For width-to-height ratio `u = w/h`,

- `εeff ≈ (εr+1)/2 + (εr−1)/2 × [1/√(1+12/u) + correction]`, with correction `0.04(1−u)²` when `u < 1`.
- `Z₀ ≈ 60/√εeff × ln(8/u + u/4)` for `u ≤ 1`; otherwise `120π/[√εeff × (u + 1.393 + 0.667 ln(u+1.444))]`.
- `v = c/√εeff`, `td = length/v`, `L′ = Z₀/v`, and `C′ = 1/(Z₀v)`.
- `XL = 2πfL`, `XC = 1/(2πfC)` (lumped estimates), `ID ≈ C dV/dt` (lumped midpoint illustration).
- `C ≈ ε₀εrA/h` is shown separately as a parallel-plate estimate, not the same as the microstrip capacitance.
- `BW ≈ 0.35/tr` is a conventional edge-bandwidth estimate, not a spectral cutoff. It is approximate for the simulated linear ramps.
- `ΓL = (RL−Z₀)/(RL+Z₀)`, `ΓS = (RS−Z₀)/(RS+Z₀)`. The nominal AC transmission-line model sums delayed forward and reflected waves, truncated to 14 round trips or a small-amplitude threshold.
- `Rdc = ρ length/(w t)` for copper near 20 °C.

### Return-current density

For a narrow conductor above an ideal infinite reference plane, the normalized magnitude of surface return-current density is `h/[π(x²+h²)]`. The app averages this kernel across a trace of finite width `w` under a uniform-current approximation:

```text
|Js(x)| / |I| = [atan((x + w/2)/h) − atan((x − w/2)/h)] / (πw)
```

With dimensions in millimeters, this is in inverse millimeters. The integral over the entire plane equals one. The displayed 80% width encloses 80% of the modeled return current. The low-frequency distribution uses a deliberately broadened kernel, and the transition uses an illustrative frequency blend `fe/(fe + 1 MHz)` where `fe = max(f, edge bandwidth)` for digital signals. This is not a measured crossover frequency.

### Important limitations

- This is an educational model, **not** a full-wave electromagnetic solver or PCB design sign-off tool.
- Nominal impedance, capacitance, inductance, and delay apply to an intact ideal microstrip, not a slotted or absent plane. Copper thickness affects the DC resistance estimate only. Conductor/dielectric losses, dispersion, skin effect, finite plane boundaries, and actual via parasitics are not solved.
- Current detours, field-line sketches, the alternate return, the loop-area/EMI indices, and frequency crossover are illustrative. The EMI indicator is not a prediction of radiation, compliance, or dB.
- The slot/offset waveform effect uses a weighted delayed-sample smoothing heuristic, not computed impedance discontinuities or a measured slot transfer function.
- Crosstalk is a derivative-based illustration with geometry-dependent scaling, not a coupled transmission-line solution.
- The displayed E/H field patterns are schematic and not quantitative field maps. Spatial geometry and time are exaggerated for visibility. The top view intentionally offsets some return arrows for legibility; physically the HF return concentrates beneath the trace.
- Periodic sources are assumed already running; the oscilloscope is not a startup transient simulator. The random digital waveform is a repeating 16-bit sequence. Extreme time scales may visually undersample waveforms.

### Reference

- Michael Steer, [Microstrip Transmission Lines](https://eng.libretexts.org/Bookshelves/Electrical_Engineering/Electronics/Fundamentals_of_Microwave_and_RF_Design_(Steer)/04%3A_Planar_Transmission_Lines/4.04%3A_Microstrip_Transmission_Lines), Engineering LibreTexts — background for quasi-static microstrip models.

## GitHub Pages deployment

1. Create a repository named `ECE-102-Interactive-PCB-Return-Path-Laboratory` (or update the Source and README URLs to the chosen name).
2. Extract the GitHub-ready ZIP and commit the following files to the repository root:

```text
index.html
README.md
pcb_return_path_preview_v2.png
```

3. Open **Settings → Pages**; select **Deploy from a branch**, branch `main`, folder `/ (root)`.
4. Open the published URL after GitHub Pages reports the deployment is complete.

The separate versioned downloads are `index_v2.html` and `README_v2.md`. Increment `_vX` for each revision; use the unversioned production names in the repository.

## Version history

| Version | Date | Changes |
| --- | --- | --- |
| v2 | 2026-12-17 | Restored the original flowing-arrow PCB animation as default; retained v1 signed waveform visualization as an optional mode. Matched frequency stops, speed range, geometry and current-band spread. |
| v1 | 2026-12-17 | Initial single-page laboratory, all three levels, ten presets, live plots and educational model notes. |

## Copyright

©2026 Chris Athanas. No open-source license has been selected; add a license only if desired.

[Link to Source](https://github.com/realityexpander/ECE-102-Interactive-PCB-Return-Path-Laboratory)
