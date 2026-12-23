# 🏙️ CITYMIND — Self-Evolving Smart City

**A living, breathing 3D city where AI runs the traffic grid — not you.**

CityMind is a single-file, browser-based smart city simulation. Every traffic signal in the city is an independent **tabular Q-learning agent** that learns to minimize congestion in real time, purely by observing traffic and adjusting its own policy — no pre-scripted timing, no human rules. Around that learning core sits a full city-builder: zone land, watch population and pollution evolve, and trigger real crises (fires, power outages, cyberattacks, storms) to watch autonomous response crews handle them live.

> 🎓 A bridge west of downtown leads to a full **university campus** — academic towers, a library, six hostels, a stadium, a solar research farm, and a monorail — with its own independent crisis system.

---

## ✨ Highlights

- **Reinforcement learning you can watch train** — every intersection has its own Q-table, exploration rate (ε), and reward stream, visualized live in the AI Decision Feed.
- **Fully autonomous emergency response** — fires, accidents, power outages, water main breaks, cyberattacks, and storms are detected and resolved by dedicated AI-dispatched crews, with zero player input required.
- **A real city-builder underneath** — zone roads, residential, commercial, and industrial tiles, drop power/water plants and parks, and watch population, budget, and pollution respond dynamically.
- **Digital Twin "what-if" mode** — simulate a road closure without a real incident and see how the AI reroutes traffic before committing to it.
- **A second, independent campus simulation** — its own building set, crisis types (lab incidents, mess shortages, WiFi outages, fest overcrowding), and camera fly-through.
- **Achievements & save/load** — unlockable milestones (Metropolis, Clean Air Initiative, Crisis Master, etc.) and full state persistence to a downloadable JSON file.
- **Cinematic 3D rendering** — Three.js r128 with bloom post-processing, a day/night cycle, and a live minimap radar highlighting whatever the AI is currently working on.

---

## 🧠 How the AI Works

Each traffic signal is modeled as an independent agent trained with **tabular Q-learning**:

| Parameter | Value | Meaning |
|---|---|---|
| **State** | Queue length (N/S vs E/W) | What the signal currently observes |
| **Action** | Switch phase / hold phase | What it can do about it |
| **Reward** | `-(queueNS + queueEW)` | Penalizes congestion at that intersection |
| **α (learning rate)** | `0.3` | How aggressively Q-values update |
| **γ (discount factor)** | `0.9` | How much future congestion matters now |
| **ε (exploration rate)** | Starts at `0.9`, decays ×0.997/tick to a floor of `0.05` | Balances trying new phases vs. exploiting what's learned |

Watch **ε fall toward zero** for each intersection in the AI Decision Feed as it converges on an optimal signal policy — a visible, live demonstration of reinforcement learning in action, not a canned animation.

---

## 🎮 Using CityMind

### Build Tools
Select a tool from the left sidebar, then click any tile in the 3D view:

| Tool | Effect |
|---|---|
| 🛣️ Road | Lay down road network |
| 🏠 Residential | Grows population over time |
| 🏢 Commercial | Generates city budget |
| 🏭 Industrial | Boosts economy, raises pollution |
| ⚡ Power Plant | Powers the surrounding grid |
| 💧 Water Plant | Supplies the water network |
| 🌳 Park | Reduces pollution, boosts happiness |
| 🗑️ Garbage Bin | Keeps sanitation running |
| 🧨 Bulldoze | Clears any tile |

### Crisis Control
Trigger real incidents and watch the AI respond autonomously — no scripted outcomes:

| Crisis | What Happens |
|---|---|
| 🚧 Block Road | AI reroutes live traffic around the closure |
| 🔥 Start Fire | 3 fire trucks are dispatched to contain it |
| 💥 Accident | Traffic reroutes around the incident |
| 🕳️ Pothole | Maintenance crew auto-dispatched |
| 🚑 Emergency | Ambulance dispatched; signals preempt along its route |
| ⚡ Power Outage | Grid dispatcher reroutes load and repairs the plant |
| 🌊 Water Break | Repair crew dispatched to the main |
| 👾 Cyberattack | Hackers compromise signals; security isolates & restores them |
| 🗑️ Garbage Strike | Every bin overflows; extra trucks dispatched |
| 🌪️ Storm | Elevated incident rate city-wide until it passes |

**Stack multiple crises at once** to see how the AI prioritizes competing emergencies.

### Campus Mode
Press the 🎓 button to fly the camera to the university campus, with its own building set (academic towers, library, hostels, labs, stadium) and campus-specific crises (lab incidents, mess shortages, WiFi outages, fest overcrowding).

### Keyboard Shortcuts
Press **`?`** at any time for the full shortcut reference for build tools and crisis triggers.

### Other Controls
- 🖥️ Toggle full-screen 3D viewport
- 🎓 Fly between downtown and campus
- 💾 Save / Load your city as a downloadable JSON file
- Digital Twin road closures simulate a what-if scenario without triggering a real incident

---

## 🏆 Achievements

Unlockable milestones tracked automatically as you play, including:

`First Light` · `Green City` · `Town Founded` · `Metropolis` · `Clean Air Initiative` · `Digital Twin Master` · `Grid Guardian` · `Fire Contained` · `Boomtown` · `Grid Dispatcher` · `Water Whisperer` · `Cyber Shield` · `Crisis Veteran` · `Storm Chaser` · `Crisis Master`

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| 3D Rendering | [Three.js r128](https://threejs.org/) with `OrbitControls`, `EffectComposer`, and `UnrealBloomPass` |
| UI | [React 18](https://react.dev/) (via CDN, classic runtime) |
| Compilation | [Babel Standalone](https://babeljs.io/docs/babel-standalone) — in-browser JSX transform, no build step |
| AI | Custom tabular Q-learning implementation, per-intersection |
| Fonts | Space Grotesk (display) · JetBrains Mono (UI/monospace) |
| Persistence | Client-side save/load to JSON |

**No build tools, no bundler, no backend.** The entire simulation — rendering, UI, and AI — runs client-side inside a single HTML file.

---

## 🚀 Running It

Since everything loads from CDN and compiles in-browser, there's nothing to install:

1. Open the HTML file directly in a modern browser (Chrome/Edge/Firefox recommended for WebGL + bloom performance).
2. Or serve it locally for best results:
   ```bash
   npx serve .
   # or
   python3 -m http.server 8000
   ```
3. Navigate to the served URL and open the file.

> **Note:** Requires an internet connection on first load (Three.js, React, and Babel are fetched from `unpkg.com`). Ad blockers or strict corporate firewalls that block `unpkg.com` will prevent the app from loading — the app will show a clear diagnostic message if this happens.

---

## 📌 Project Notes

This project was built as a self-contained demonstration of applying reinforcement learning to a real-time interactive system, combined with procedural city simulation and 3D visualization — entirely in the browser, with no backend or build pipeline. It's designed to make an otherwise invisible ML process (an agent learning a policy) something you can directly *see* happen, tile by tile, intersection by intersection.

---

<p align="center"><i>tabular Q-learning · Three.js r128 · live in-browser</i></p>
