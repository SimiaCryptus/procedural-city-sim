# Procedural City Sim

A systemic, procedurally generated 3D Roblox city populated by autonomous citizens who live out full daily schedules—built in strict vanilla Luau (`--!strict`). Roam a seeded 5×5-block city of multi-story buildings, stairs, sidewalks, public restrooms, and commuting cars, and talk to any NPC to pull up a complete live diagnostic report of their day.

- **Player Guide:** [`COGNOTIK.md`](./COGNOTIK.md)
- **Repo & Toolchain Guide:** [`TOOLCHAIN.md`](./TOOLCHAIN.md) *(setup, `rojo serve`, Lune tests, `.rbxl` builds, and releasing)*
- **Latest `.rbxl` Release:** [GitHub Releases](https://github.com/SimiaCryptus/procedural-city-sim/releases)

## Highlights

- **Deterministic Seeded City (`src/shared/`):** Generates a 5×5 city grid with 2- and 3-story residential, workplace, and civic buildings, waypoint graphs, and car commuting from a single PRNG seed.
- **Organic Schedule Interrupts ("Not Always in That Order"):** Citizens balance baseline routines (*wake up, commute, work, eat, use the restroom, come home, sleep*) against dynamic hunger, fatigue, urgency, and facility contention.
- **Radical Diagnostic Transparency:** Talking to any NPC displays their vitals, timestamped event log, active interruptions, and remaining planned schedule.
- **Friend-Seeded + Procedural NPCs:** Pulls appearances and names from connected players' Roblox friends lists when available, seamlessly mixing with procedural citizens.
- **Headless 24-Hour Simulation Tests (`tests/run.luau`):** Simulates full days in milliseconds under Lune before touching 3D rigs.

## Design Docs

- [`game-plan.md`](./game-plan.md) — Procedural city zoning, waypoint graph, citizen brain, and diagnostic UI plan
- [`idea.md`](./idea.md) — Original concept notes

## Quick Start

```bash
rokit install
./validate.sh
rojo serve
```

See [`TOOLCHAIN.md`](./TOOLCHAIN.md) for full Windows/Linux/macOS instructions, CI details, and Open Cloud publishing.
