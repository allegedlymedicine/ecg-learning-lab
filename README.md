# ECG Learning Lab

An interactive, browser-based learning tool for understanding the electrical and mechanical events behind common cardiac rhythms. Each rhythm is rendered simultaneously as a live 12-lead ECG, a beating four-chamber heart, and a CARTO-style electroanatomic activation map, so you can see exactly how the electrical wavefront moving through the myocardium produces the surface ECG.

Designed as a teaching aid for medical students, residents, and cardiology fellows.

## Rhythms included

| File | Rhythm | Notes |
|---|---|---|
| `ecg-lab-normal-sinus.html` | Normal sinus rhythm | SA node → AV node → His → Purkinje. Adjustable heart rate. |
| `ecg-lab-flutter-typical.html` | Typical (cavotricuspid-isthmus-dependent) atrial flutter | CCW reentry around the tricuspid annulus. Adjustable flutter cycle length and AV conduction ratio. |
| `ecg-lab-flutter-atypical.html` | Atypical atrial flutter | Two variants: perimitral (around the mitral annulus) and roof-dependent (across the LA roof between PVs). |

## What you can see

- **12-lead ECG** — All 12 leads rendered in real time at 25 mm/s paper speed. The limb lead vector derivation (I, II, III, aVR, aVL, aVF) and precordial leads all update from a shared physiological dipole model, so lead relationships (e.g. Einthoven's law, inverted P-waves in aVR during sinus) are internally consistent.
- **Four-chamber anatomy view** — Beating heart with synchronised mechanical contraction, atrial and ventricular depolarisation highlights, and a traveling-spark overlay along the conduction system (SA → internodal → AV → His → LBB/RBB → Purkinje).
- **CARTO electroanatomic map** — Top-down activation map coloured by local activation time (LAT) using the standard red-through-purple rainbow. A bright leading-edge isochrone shows the instantaneous wavefront position. Includes anatomic landmarks (crista terminalis, fossa ovalis, SVC/IVC openings, coronary sinus, pulmonary veins, valve annuli).

## How to use

No build step, no dependencies. Just open any of the three HTML files in a modern browser (Chrome, Safari, Firefox, Edge).

```
git clone https://github.com/<your-username>/ecg-learning-lab.git
cd ecg-learning-lab
open ecg-lab-normal-sinus.html
```

Or visit them live if you host the folder via GitHub Pages (Settings → Pages → Deploy from `main` / `/ (root)`).

### Controls

- **Play / pause** — toggle the animation.
- **Speed** — playback speed, from 0.01× (slow-motion for studying the QRS complex) to full real-time.
- **Cycle length / heart rate** — adjust the intrinsic rate or flutter cycle.
- **AV ratio (flutter files)** — change the atrioventricular conduction ratio (2:1, 3:1, 4:1, variable).
- **Variant (atypical file)** — switch between perimitral and roof-dependent circuits.

## Technical notes

- Pure HTML + vanilla JavaScript. No build system, no dependencies, no tracking.
- Single-file architecture: each HTML file is fully self-contained (inline CSS + JS + SVG).
- Rendering uses a mix of SVG (stroke-only silhouettes, conduction-system overlays) and canvas (pixel-level activation maps). The CARTO map uses a supersampled offscreen buffer with pre-baked colour tables for smooth animation.
- Ventricular depolarisation follows Durrer's classic endocardial breakthrough timing (min-of-seeds at ~1.2 m/s myocardial conduction velocity). Atrial reentry is modelled as an angular phase around the reentrant circuit with radial spread at a fixed conduction speed.

## Educational caveats

This is a teaching simulation, not a clinical tool. Waveforms are physiologically plausible approximations — they're not patient data and not intended for clinical interpretation. In particular:

- F-wave morphology and vector in atypical flutter depend strongly on the specific circuit anatomy in a given patient; the polarities shown here represent classic textbook cases, not every real-world presentation.
- The CARTO view is stylised for clarity and does not replicate the exact geometry or colour conventions of any particular commercial mapping system.
- No arrhythmia termination, AV block physiology, or drug effects are modelled.

## License

MIT — see [LICENSE](LICENSE).

## Contributing

Issues and pull requests welcome. Particularly interested in:

- Additional rhythms (AVNRT, WPW, VT, AF, bundle branch blocks)
- Anatomic refinements to the chamber view
- Accuracy corrections from cardiology / EP fellows

Please open an issue before starting a large PR so we can discuss the approach.
