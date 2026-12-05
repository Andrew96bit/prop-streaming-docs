# Prop Streaming System

A pooled, data-driven system for large numbers of interactive props in Unreal Engine 5.

Props that nobody is near exist only as **Hierarchical Instanced Static Mesh** instances — no actors, no physics bodies, no ticking. When an activation source comes close, a prop is handed a pooled **Static Mesh Actor** with Chaos physics enabled; once it has settled and the source has moved away, its final transform is written back into the HISM instance and the actor returns to the pool.

Nothing is spawned or destroyed at runtime. Not once, by design.

---

## What it is for

A racing track with 800 barrels, cones, signs and fences that the car can hit, that costs almost nothing while nobody is hitting them.

It is not limited to vehicles. An **activation source** is a component you add to any actor — a car, a character, a camera, a trigger — so the same system works for a shooter, a top-down game or a walking simulator.

## What you get

- **One universal prop Blueprint** for every prop type. A new type of prop is a new Data Asset and nothing else: no new Blueprint, no change to the manager, no change to the pool.
- **Object pooling only.** No `SpawnActor`, no `DestroyActor` during play, so no allocation hitches.
- **No Event Tick dependency.** Periodic work runs on timers with controlled frequency, and deactivation is event-driven off `OnComponentSleep`.
- **Editor tooling** for placing props: a placement panel, scatter into a zone, placement along a spline, a bake step and a level validator.
- **A debug overlay** showing live pool, activation and HISM statistics, and a one-click level validation pass.

## Requirements

| | |
|---|---|
| Engine | Unreal Engine 5.7 or newer |
| Project type | Blueprint or C++ — the system itself is Blueprint |
| Physics | Chaos (engine default) |
| Vehicles | **Not required.** Chaos Vehicle is what the demo uses, not what the system needs |
| Platforms | No platform-specific code |
| Multiplayer | **Not supported in v1.** See [Limitations](limitations.md) |

## Performance at a glance

> **To be filled from the measured stress-test results (A/B/C scenarios) once the performance page is written.**
> The numbers come from a shipped, re-runnable stress-test build, not from an estimate — see [Performance](performance.md).

---

## Where to go next

- **[Quick Start](quick-start.md)** — get props streaming in your own level.
- **[Core Concepts](concepts.md)** — what a zone, a pool and an activation source actually are. Read this before the reference pages; every other page uses this vocabulary.
- **[Limitations](limitations.md)** — what this system deliberately does not do. Worth reading **before** you buy.
