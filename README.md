<div align="center">

<img src="NICBumble.svg" width="200"/>

★ N.I.C. ★

# NIC-BumbleBee

**English** · [Čeština](README.cs.md) · [Русский](README.ru.md)

**NIC-FPLG, a free-piston linear generator** — an open concept: a two-stroke engine without a
crankshaft, its two pistons on one rod, a tubular linear generator at the rod's centre.

[![License: MIT](https://img.shields.io/badge/License-MIT-red.svg)](https://opensource.org/licenses/MIT)
![Version: 0.5 — concept](https://img.shields.io/badge/version-0.5%20concept-blue.svg)

</div>

> ⚠️ **Concept 0.5:** the architecture and the design are defined, and a 0D model backs the
> key numbers; nothing is built. What is open: [OPEN-QUESTIONS.md](OPEN-QUESTIONS.md).

## What is FPLG?

NIC-FPLG is an open concept for a two-stroke two-cylinder linear engine with an
integrated tubular linear generator. No crankshaft. No camshaft. No valvetrain.
Two pistons share a single rod; a tubular generator sits at the rod's centre.
The engine runs permanently at one operating point in mechanical resonance;
power output is regulated by the battery, not the engine.

The project grew out of a simple observation: a crankshaft converts linear
motion to rotary motion just to convert it back to linear in the generator.
Every intermediate conversion has losses and complexity. FPLG cuts the middle out.

---

## Why not a conventional crankshaft engine?

- Operating point follows a full RPM map — every fuel, every load needs its own calibration
- Crankshaft, camshaft, valvetrain, timing chain — every moving part is a failure mode
- Resonance is impossible — frequency is locked to RPM, not to the physical system
- Thermal expansion mismatch between dissimilar materials requires tight tolerances everywhere

## Why not a rotary generator?

- Linear motion converted to rotary and back — two mechanical conversions, two sets of losses
- Crankshaft bearings carry the full combustion load at an angle
- Multi-fuel operation requires a full RPM × load map per fuel

## Why a free-piston linear design?

- One permanent operating point — three numbers per fuel instead of a full map
- Resonance frequency set by geometry: air spring (under-piston pre-compression ~1:2) plus rod mass form a resonator — tuned by design, not software
- Matched alloy piston and sleeve — identical thermal expansion, constant clearance at all temperatures
- Geometry does the work: drop-shaped pockets in the piston face direct flow and spin the charge without a camshaft; valve inertia delays transfer timing so the exhaust leaves first

---

## How it works

### One operating point

The engine never changes RPM. The battery absorbs all variable demand.
Switching fuels (petrol / LPG / diesel+petrol) means changing three numbers
— advance, mixture, oil dose — not remapping an entire table.

### Mechanical resonance

Under-piston pre-compression (~1:2) forms an air spring. Air spring plus rod
mass form a resonator. The operating frequency is set by the volume below the
pistons and the rod mass — tuned by design, not by software. Running in resonance
means the air spring returns reversal energy for free; the generator only takes
useful work.

### Charge transfer

No transfer ports in the cylinder wall. Transfer happens through valves in the
piston face — racing motorcycle exhaust valves (~16 mm), running in a cold role
(washed by fresh mixture from below). Drop-shaped pockets around each valve
direct the charge toward the spark plug and impart rotation to the piston on
every firing stroke. Valve inertia creates a natural phase delay — exhaust opens
first, transfer follows.

### Generator

Tubular flux-switching machine with hybrid excitation (~50 % permanent magnet /
~50 % field winding). Magnets and coils sit in the stator; the rod carries only
passive laminated teeth — minimum moving mass, magnets in the cooled zone.
Field can be reduced to near-zero for start-up and ramped up gradually to
regulate output.

---

## Documentation

| Document | Description |
|---|---|
| [DESIGN-FPLG.md](DESIGN-FPLG.md) | Full technical concept — 20 chapters |
| [OPEN-QUESTIONS.md](OPEN-QUESTIONS.md) | What we don't know — simulation and test tasks |
| [calc/](calc/README.md) | The 0D models — dynamics, resonance, thermodynamic cycle, control — and what their numbers say |
| [CHANGELOG.md](CHANGELOG.md) | What changed, release by release |

---

## Status

**v0.5** — concept stage. Core architecture and design philosophy are defined,
and a 0D dynamics + thermodynamics model now backs the key numbers (see
[`calc/`](calc/)). A 1D charge-exchange / scavenging model, CFD and a prototype
are next.

Contributions welcome — simulation, dynamics, manufacturing, or anyone who
finds a hole in the reasoning. A specific objection is worth more than applause.

The software under the MIT licence, see [LICENSE](LICENSE).

## Acknowledgements

To the AI assistant Claude (Anthropic), for its great help with this project.

Vive la résistance ! ✊
