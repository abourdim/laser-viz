# 🔥 Laser Viz

**57 phase-stepped visualizers for laser-cut robot construction.** The missing manual between "I want a robot" and "I have an STL file to cut." Joinery, chassis patterns, fasteners, materials, safety, and mini-robot builds — all shown step-by-step with a recurring cast of characters.

Part of the **Workshop-DIY** visualizer family:
- 🔥 [laser-viz](https://github.com/abourdim/laser-viz) — laser-cut construction (you are here)
- 🤖 [robots-viz](https://github.com/abourdim/robots-viz) — 62 robotics visualizers
- 🛠️ [maker-viz](https://github.com/abourdim/maker-viz) — 17 sensors/motors
- 🚁 [drone-viz](https://github.com/abourdim/drone-viz) — 32 drone subsystems
- ⚡ [electro-viz](https://github.com/abourdim/electro-viz) — 70 electronics for kids

## Live demo

👉 **[abourdim.github.io/laser-viz](https://abourdim.github.io/laser-viz/)**

## Recurring cast

- **👻 Doctor Kerf** — the laser ghost that eats 0.2mm off every line
- **👑 Princess Goldilocks** — judges every fit (too loose / just right / too tight)
- **☠️ PVC Skull** — screams whenever chlorine chemistry is mentioned
- **🐦 Magpie** — hoards missing M3 bolts
- **🧙 The Calibrated One** — mythic elder who ran test cuts first
- **🧦 The Sock** — blocks cable paths and charger beacons
- **🐈 The Cat** — rearranges nested layouts overnight

## Top 5
| Viz | What you learn |
|---|---|
| [Kerf](kerf.html) | Doctor Kerf eats your lines — compensate! |
| [Finger Joint](finger-joint.html) | Bread + butter joinery, Goldilocks judges |
| [Slot + Captured Nut](slot-nut.html) | THE robot chassis joint |
| [PVC is Forbidden](pvc-forbidden.html) | Non-negotiable safety |
| [Focus & Power](focus-power.html) | Biggest beginner gotcha, fixed |

## 11 categories, 57 total
- Design fundamentals (5): kerf, thickness, materials, vec/raster, nesting
- Joinery (8): finger, T-slot, snap-fit, living-hinge, dovetail, M&T, slot-nut, flex-box
- Chassis (8): box, sandwich, tower, tread, 4-bar, cascade, drop-center, west-coast
- Fasteners (4): heat-set, standoff, heads, nut capture
- Motors/wheels (5): mounts, coupling, gear-ratio, omni/mecanum, chain/belt
- Electronics (4): PCB, battery, cable, panel
- Manufacturing (6): focus, fume, PVC, cut order, test cuts, calibration
- Assembly (5): exploded, torque, char wipe, flame polish, BOM
- Mini-robots (8): 2WD, hexapod, line follower, desk arm, claw, biped, quad, Roomba
- Meta (4): iterate, formats, design rules, hardware git

## Architecture

Shared ~200-line engine:
```js
MakerViz.create({ vars, phases, lines, stage, run });
```

## Run locally
```bash
python -m http.server 8000
```

## License
MIT — see [LICENSE](LICENSE).
