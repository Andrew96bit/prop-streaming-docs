# Prop Streaming System v1.0

**Hundreds to thousands of physically interactive objects on a level — barrels, cones, bottles, boxes, signs — at the cost of ordinary static decoration, until something actually touches them.**

Physics only turns on for the handful of objects something is happening to right now. Everything else stays cheap, visually identical geometry, ready to come alive in a fraction of a second.

Dormant props are **Hierarchical Instanced Static Mesh** instances: no actors, no physics bodies, no ticking. When an activation source comes close, a prop is handed a pooled Static Mesh Actor with Chaos physics enabled. Once it has settled and the source has moved away, its final transform is written back into the HISM instance and the actor goes back to the pool.

Nothing is spawned or destroyed at runtime. Not once, by design.

---

## Built on five principles

Every architectural decision in this system was evaluated against these, in this order.

| | |
|---|---|
| **Performance** | Minimise CPU, GPU and memory. Optimisation is built into the architecture, not added afterwards. |
| **Scalability** | The system grows by adding **data**, not code. Large prop counts across large levels. |
| **Data-driven** | Every prop type is configured through a Data Asset. Zero hardcoded behaviour in the logic. |
| **Maintainability** | One class, one responsibility. Every piece of state has exactly one owner. |
| **Production ready** | Built to hold up in a real commercial project, not to look good in a demo. |

---

## The claim, in one line

Take 4500 props and leave them as plain non-interactive decoration. Now make them all physically interactive with this system. **In two out of three measured scenarios the interactive version is cheaper than the dead one** — and in the third, the moment physics is genuinely running, it costs under 5% more.

Doing the same thing the naive way costs 1.3× to 2.6× more frame time and **8× the draw calls**.

That is not a marketing figure. It is the measured result of a three-mode stress test, and the test build ships with the product so you can re-run it yourself.

## Measured results

Stress test at **4500 props** — 5.6× the scale the architecture was designed for — in a **packaged Development build**, 9 zones × 500 instances.

| | |
|---|---|
| CPU | AMD Ryzen 5 1600X (2017, 6C/12T) |
| GPU | NVIDIA GeForce GTX 1660 Ti |
| RAM | 32 GB |
| Resolution | 1920 × 1080 |

> **Measured on a stone-age machine, on purpose.** A 2017 Ryzen 5 and a GTX 1660 Ti is the honest place to measure a system whose whole purpose is to give you back performance you do not have. The advantage is largest exactly where there is least to spare.
>
> - **The counters do not move.** 4951 draw calls is 4951 on any CPU. The 8×, 77×, 17× and 89× gaps are properties of the architecture, not of the test machine.
> - **A faster CPU narrows the timing gaps.** The level-start spike is game-thread work; a quicker processor absorbs part of it and the bottleneck moves to the GPU.
> - **A slower CPU widens them.** Mobile, VR, Switch, laptops — the game thread is pinned there, and 4500 Chaos bodies against a pool of 50 hurts more, not less.
>
> So do not expect "even better on a modern CPU." Expect the counters to hold everywhere, and the timing gaps to track how CPU-bound your platform is.

| Mode | What it is | Interactive |
|---|---|---|
| **A** | `StaticMeshActor`, `Static` mobility, no physics | ❌ |
| **B** | `StaticMeshActor`, `Movable`, Chaos physics on everything | ✅ |
| **C** | **Prop Streaming System** | ✅ |

Mode A is not a competitor — it is the **cost floor**, what the same scene looks like if you give up interactivity entirely. Mode B is the naive road to interactivity.

### C against the non-interactive floor

This is the comparison that matters, and it is not uniform — it depends on what is happening.

| Scenario | A — no interactivity | **C — full interactivity** | |
|---|---|---|---|
| All 4500 props in frame, camera still | 7.43 ms | **6.20 ms** | C is **cheaper** |
| Level start — the load spike | 35.87 ms | **17.98 ms** | C is **2.0× cheaper** |
| Driving through a dense cluster | 7.61 ms | 8.02 ms | C costs **under 5% more** |

The first two are cheaper because 4500 HISM instances batch far better than 4500 separate static actors, and because nothing settles onto the ground at load time. The third is the only moment the system is doing real work — props activating, Chaos bodies existing, transforms being written back — and that costs a few percent.

### C against the naive way

| Metric | A | B | **C** | C vs B |
|---|---|---|---|---|
| Frame — static overview | 7.43 ms | 10.42 ms | **6.20 ms** | 1.7× |
| FPS — static overview | 135 | 96.8 | **162** | 1.7× |
| Draw calls | 981 | 4951 | **619** | **8.0×** |
| Frame — level start | 35.87 ms | 47.55 ms | **17.98 ms** | 2.6× |
| Game thread — level start | 28.14 ms | 46.93 ms | **12.48 ms** | 3.8× |

### Deterministic counters

Identical in every run by construction, so they carry no measurement noise:

| Metric | A | B | **C** |
|---|---|---|---|
| Primitive memory | 16.98 MB | 16.98 MB | **0.22 MB** |
| Processed primitives | 4730 | 4730 | **277** |
| Occlusion queries | 480 | 4440 | **50** |
| `StaticMeshActor` count | 4500 | 4500 | **0** |

> These counters explain **why** the frame is cheaper. They are not a speed multiplier and are not presented as one: occlusion queries improve 89× while the frame improves 1.7×, because visibility queries were not the bottleneck.

### Why mode B cannot be "tuned better"

Modes A and B have identical geometry — same meshes, same transforms, generated from the same data. The only difference is physics. `Static` mobility lets the engine batch identical meshes into shared draw calls; physics requires `Movable`, and a primitive whose transform changes every frame **breaks auto-instancing**. 4951 draw calls is the unavoidable price of 4500 interactive props done the naive way, no matter how skilled the developer. That is why 619 is a statement about architecture, not about settings.

### Scaling to many sources

Ten activation sources instead of one costs **+1.49 ms** of game thread. That is the answer to "what about AI opponents."

→ Full configuration, caveats and measurement limits: **Performance & tuning**.

---

## What a developer gets

These are architectural guarantees, not features that happen to be present. Each one is enforced throughout the system.

- **Zero `SpawnActor` / `DestroyActor` at runtime.** The whole pool is created once at level start, then objects are only handed out and taken back. No allocation hitches, no garbage collection spikes mid-race.
- **No Event Tick dependency anywhere.** Periodic work runs on timers with controlled, configurable frequency. Deactivation is fully event-driven off `OnComponentSleep` — the system does not poll to find out that a prop has stopped moving.
- **One universal prop Blueprint for every prop type.** No `BP_Barrel`, no `BP_Cone`. A new prop type is a new Data Asset and nothing else: no new Blueprint, no change to the manager, no change to the pool, no change to the activation system.
- **Single responsibility, explicit ownership.** The manager coordinates. The zone owns its HISM registry. The runtime component owns runtime state. The Data Asset owns configuration. Nothing duplicates anyone else's state.
- **Time-sliced work.** Instance checks, force-sleep checks and prop returns all process in configurable chunks, so a large level never produces one long frame.
- **Three event dispatchers** — `OnPropActivated`, `OnPropHit`, `OnPropReturnedToPool` — with a payload struct, so you hook gameplay (score, sound, FX, damage) onto props without touching the system.
- **A clean path to C++.** The Blueprint architecture maps 1:1 onto its future C++ form: same class names, same function names, same responsibilities. Migration is mechanical, and it can be done **partially** — one subsystem at a time — not as a rewrite.

## What a designer gets

- **Place props with editor tools, not by hand.** A placement panel, **scatter** into a zone with edge margin and collision avoidance, placement **along a spline**, a **bake** step that turns editor placement into runtime data, and a **level validator** that tells you what will not work before you press Play.
- **No Blueprint editing to add a prop type.** Duplicate a Data Asset, point it at your mesh, set its physics and lifecycle. Done.
- **Almost every parameter has a tooltip** that says what it does, what it interacts with, and when it does nothing.
- **A debug overlay** with live pool, activation and HISM statistics, plus one-click level validation and a one-click reset of every prop on the level.
- **Everything the system logs contains the word `PropStreaming`**, so one filter in the Output Log finds all of it. Errors are being consolidated under a single `PropStreaming ERROR:` prefix.

## Feature highlights

- **Per-source activation budget.** Each activation source — the player, each AI — has its own independent cap on activations per tick, so several activation sources arriving at the same cluster at once cannot spike the frame.
- **Force-sleep safety net.** A prop that gets stuck, wedged or thrown somewhere unreachable cannot hold a pool slot forever. Maximum active lifetime is configurable, and the sweep is chunked.
- **Two lifecycle modes (v1.0).** *Reusable* props (barrels, cones) go back to being HISM instances forever. *DestroyOnSleep* props (bottles, boxes) retire permanently after their first real hit.
- **Dormant props keep real collision by default.** They react correctly to unexpected interaction — another prop thrown at them, an explosion, a stray vehicle — not only to the "official" approach of an activation source.
- **Props that escape their zone can come home.** A reusable prop knocked out of its own zone returns to its spawn point once the area has been clear long enough, in chunks, so a wrecked track resets itself without a frame spike.
- **World Partition and Level Streaming compatible.** Zones are self-contained and can be streamed in and out without the architecture caring.

## Best suited for

| | |
|---|---|
| **Racing games** | Dense clusters of knockable props, several cars at speed in different places at once. |
| **Open world** | Thousands of props across the map, with World Partition or Level Streaming. |
| **Weak CPUs** | Mobile, VR, Switch, laptops. The game thread is the bottleneck there, and that is exactly what this system cuts. A small pool also acts as a deliberate hard cap on worst-case physics cost. |
| **Anything with interactive clutter** | The system is not vehicle-specific. An activation source is a component you add to any actor — a car, a character, a camera, a trigger. |

---

## Requirements

| | |
|---|---|
| Engine | **Unreal Engine 5.7+** |
| Project type | **Blueprint-only projects work out of the box.** The plugin ships with precompiled binaries for every supported engine version — no Visual Studio, no Xcode, no compile step |
| Physics | Chaos (engine default) |
| Vehicles | **Not required.** Chaos Vehicle is what the demo uses, not what the system needs |
| Platforms | No platform-specific code |

**The system is Blueprint-first by design, with one C++ class.** `FastSetPropCollision` exists for a single reason: toggling collision through the normal Blueprint route rebuilds the physics state, and at the rate props activate and deactivate, that cost is measurable. Everything else is Blueprint, and that is deliberate — you can read, debug and change the whole system without a compiler.

## Known limits — read this before you buy

Honest boundaries are cheaper than refunds.

- **Multiplayer is not supported in v1.** There is no replication and no network synchronisation. The architecture does not *block* adding it later, but it does not do it today.
- **No Chaos Geometry Collection destruction.** Props are rigid bodies that get knocked around; they do not shatter.
- **No save/load of prop state between sessions.** Props always start a level in their authored positions. For restarting a level or a race, `ResetAllProps()` returns every prop on the level to its spawn point in one call, so you do not need to reload the level to get a clean track.
- **Specialised prop behaviour** (explosive, breakable, fuel leak) is not included.

→ Full detail, plus the smaller behavioural limits worth knowing: **Limitations & scope**.

---

## Where to go next

- **Quick start** — get props streaming in your own level.
- **Core concepts** — zones, pool, activation sources, prop lifecycle. Read this before the reference pages; everything else uses this vocabulary.
- **Limitations & scope** — what this system deliberately does not do.
