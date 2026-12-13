# Raptor 3 — Interactive 3D Engine & Live CFD

An interactive, browser-based educational visualization of **SpaceX's Raptor 3** — a full-flow staged-combustion methane/oxygen engine associated with Starship. Rotate the engine, inspect a cutaway, step through a simulated start sequence, trace conceptual propellant flow, and explore a simplified compressible-flow simulation.

**▶ Live demo:** https://ai-mercenary.github.io/Raptor-3_SpaceX/

---

## What it is

This project is an educational visualiser that explains *how* a modern rocket engine works, not just what it looks like. It combines:

- a detailed 3D model of Raptor 3,
- original physically-based materials and a cinematic test-stand scene,
- a simplified computational-fluid-dynamics (CFD) solver for the chamber, nozzle and plume,
- a narrated guided tour that walks through every major system.

Everything runs client-side — no server, no build step, no install.

## Features

### 🎬 Guided tour
14 narrated chapters that move the camera, highlight parts and switch views automatically:
why methane · the full-flow staged combustion cycle · preburners · turbopumps · regenerative cooling · powerhead & main injector · combustion chamber & throat · nozzle · reading the CFD · shock diamonds · altitude effects · start-up sequence · gimbal & thrust-vector control.

### 🌊 Live CFD (chamber → nozzle → plume)
- 2-D axisymmetric **compressible Euler equations**, finite-volume
- **MUSCL** (minmod) reconstruction + **HLL** Riemann fluxes + **RK2** time stepping
- Runs in a Web Worker on ~26,000 cells along the engine's real inner contour
- Fields: temperature, Mach number, velocity, pressure, **Schlieren** (density gradient)
- Responds live to throttle and altitude
- The solver reports flow-field values in the UI. These are outputs of the simplified model, not measured engine data.

### 🔥 Exhaust plume
Ray-marched volumetric methalox flame: violet near-exit sheath, Mach-disk "diamonds", turbulent downstream mixing and an orange afterburning layer at sea level. The plume widens and fades with altitude.

### 🛠 Engine controls & views
- Start/shutdown sequence (purge → lead flow → spark-torch ignition → preburners → mainstage)
- Throttle (40–100 %), gimbal pitch/yaw, altitude 0–80 km
- Cutaway, exploded view, part labels, auto-rotate
- **X-ray propellant flow** — animated LOX, methane and hot-gas flow inside the actual ducts, manifolds and cooling jacket
- **Cycle diagram** — animated schematic of full-flow staged combustion
- Click any component for a description and key figures
- **FFSC architecture panel** — animated LOX/CH₄ flow diagram, subsystem explanations, and a generic open/staged-cycle comparison
- **Engineering calculators** — propellant-flow estimate, ideal isentropic exhaust velocity, and gimbal moment
- **Thrust/Isp relation check** — converts between effective Isp, thrust, and propellant mass flow with explicit units

### FFSC learning guide: 13 sections

Open **Architecture** in the top navigation. Its 13 scrollable sections provide the cycle diagram, FFSC overview, preburner branches, turbopumps, injector/chamber, regenerative cooling, nozzle/exhaust, CFD lab, performance tools, engineering trade-offs, existing model controls/tour, method/limits, and references/credits.

The signature diagram has clickable/keyboard-selectable components, stream filters for oxidizer, fuel, or full cycle, plus pause and restart. It is an explanatory flow map; geometry, routing details, line width, and quantities are not to scale and it is not an engine piping schematic.

The performance tools accept live inputs for:

- thrust and effective Isp to estimate total propellant mass flow,
- a constant-condition burn duration to estimate total propellant mass (without splitting fuel and oxidizer),
- chamber temperature and Pc/Pe ratio for ideal isentropic exhaust velocity,
- thrust, lever arm, and gimbal angle for a simple transverse moment,
- thrust and mass flow for an Isp check, or Isp and mass flow for a thrust check.

### Calculator equations and units

- Propellant flow: `m_dot = F × 1000 / (Isp × g0)`, with `F` in kN, `m_dot` in kg/s, `Isp` in s, and `g0 = 9.80665 m/s²`.
- Total propellant mass for constant flow: `m = m_dot × Δt`, with burn duration `Δt` in seconds and total mass `m` in kg.
- Thrust/Isp relation: `Isp = F × 1000 / (m_dot × g0)` and `F = m_dot × g0 × Isp / 1000`.
- Ideal exhaust velocity: `Ve = sqrt(2γRT/(γ-1) × (1 - (Pe/Pc)^((γ-1)/γ)))`, with `T` in K, `R = 390 J/(kg-K)`, `γ = 1.2`, `Pe/Pc` dimensionless, and `Ve` in m/s.
- Gimbal moment: `M = F × r × sin(theta)`, with `F` in kN, `r` in m, `theta` in degrees, and `M` in kN-m.

Example: 1,000 kN at 300 s effective Isp estimates about 340 kg/s; holding those values for 10 s gives about 3.40 t. This is a fixed-condition estimate, not a propellant budget for an actual engine or vehicle.

The calculator assumptions are visible in the UI. The isentropic model uses `γ = 1.2`, `R = 390 J/(kg-K)`, and user-selected chamber temperature. These are illustrative constants already used by the page's simple gas model. The calculators omit chemistry, losses, nozzle pressure thrust in the simple Isp-derived flow estimate, pump efficiencies, structural flexure, actuator loads, and qualification margins. They are not Raptor certification or design data.

### Cycle comparison scope

The cycle comparison is qualitative and describes generic cycle classes. It does not publish proprietary operating points or calibrated Raptor mixture ratios, temperatures, pressures, piping, or hardware limits.

## Run locally

Serve the repository root over HTTP; this avoids browser restrictions on ES modules and workers when opening a local `file://` page:

```bash
python -m http.server 8000
```

Then visit http://localhost:8000 in a modern browser (Chrome, Edge, Firefox, Safari).

No build step or package installation is required. The app also works as a static deployment because it loads the 3D model and duct data from local files and Three.js modules from the configured CDN import map.

## Static deployment

Publish the repository contents with `index.html` and `model/` in the deployed root. Use any static host that preserves paths and serves JavaScript modules and ES imports with HTTPS. GitHub Pages, Netlify, or an equivalent static server are suitable:

```text
/
  index.html
  model/
    raptor-model.js
    ducts.js
```

Three.js and its addons are currently loaded from `cdn.jsdelivr.net`; deployment therefore requires CDN access and an HTTPS-capable host for the browser module imports.

## Presentation and responsive behavior

The 14-chapter guided tour changes camera view, highlighted systems, exploded/cutaway state, gimbal direction, and altitude while presenting concise engineering explanations. The header navigation exposes the 3D Engine view, FFSC Architecture view, and CFD panel. Below 720 px, controls and information panels collapse or shift to screen-safe overlays; the architecture and calculator panels become single-column layouts where needed.

This repository includes no mobile-device emulation or screenshot automation in the codebase. Responsive CSS is present, but a visual pass on physical phones/tablets has not been completed in this environment.

## Project structure

```
index.html             app: scene, materials, CFD solver, plume, tour, UI
model/raptor-model.js  compressed engine geometry (decoded at load)
model/ducts.js         duct centre-lines used for the propellant-flow animation
```

## References and credits

- **3D model:** ["SpaceX Starship Raptor 3 engine"](https://sketchfab.com/3d-models/none-2d3918a9edcb4eedbf2d180391113e3a) by **VoitAa**, published on [Sketchfab](https://sketchfab.com) (an Epic Games company), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The geometry was converted to a compressed format; materials were replaced.
- **Rendering library:** [three.js](https://threejs.org), with modules loaded from [jsDelivr](https://www.jsdelivr.com/package/npm/three).
- **Rocket thrust / specific impulse equations:** [NASA Glenn, Rocket Thrust Equation](https://www1.grc.nasa.gov/beginners-guide-to-aeronautics/rocket-thrust-equation/) and [NASA Glenn, Specific Impulse](https://www1.grc.nasa.gov/beginners-guide-to-aeronautics/specific-impulse/). These support generic relations, not Raptor-specific performance values.
- Materials, test-stand scene, CFD solver, flame, propellant-flow visualisation, tour and all explanations are original to this project.

The engine performance figures displayed in this educational interface are approximate values already present in the project; they are not independently validated by this website. The generic cycle-comparison text is qualitative rather than a source of engine operating data.

## License

Source code is released under the [MIT License](LICENSE).
The 3D model remains under its original **CC BY 4.0** license (see Credits) and is not covered by the MIT License.

## Disclaimer

Educational project. Not affiliated with, endorsed by or connected to SpaceX. Engine figures and simulation constants are approximate and the CFD/calculator results are simplified educational models, not engineering or flight data.
