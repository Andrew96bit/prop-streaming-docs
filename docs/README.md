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

→ The full measurement, its configuration and everything it does **not** prove: **Performance & tuning**.

---

## What a developer gets

These are architectural guarantees, not features that happen to be present. Each one is enforced throughout the system.

- **Zero `SpawnActor` / `DestroyActor` at runtime.** The whole pool is created once at level start, then objects are only handed out and taken back. No allocation hitches, no garbage collection spikes mid-game.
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
- **Two lifecycle modes (v1.0).** *Reusable* props go back to being HISM instances forever. *DestroyOnSleep* props retire permanently after their first real hit.
- **Dormant props keep real collision by default.** They react correctly to unexpected interaction — another prop thrown at them, an explosion, a stray vehicle — not only to the "official" approach of an activation source.
- **Props that escape their zone can come home.** A reusable prop knocked out of its own zone returns to its spawn point once the area has been clear long enough, in chunks, so a wrecked area resets itself without a frame spike.
- **World Partition and Level Streaming compatible.** Zones are self-contained and can be streamed in and out without the architecture caring.

## Best suited for

| | |
|---|---|
| **Racing games** | Dense clusters of knockable props, several cars at speed in different places at once. |
| **Open world** | Thousands of props across the map, with World Partition or Level Streaming. |
| **Weak CPUs** | Mobile, VR, Switch, laptops. The game thread is the bottleneck there, and that is exactly what this system cuts. A small pool also acts as a deliberate hard cap on worst-case physics cost. |
| **Anything with interactive clutter** | An activation source is a component you add to any actor — a car, a character, a camera, a trigger. |

---

## Requirements

| | |
|---|---|
| Engine | **Unreal Engine 5.7+** |
| Project type | **Blueprint-only projects work out of the box.** The plugin ships with precompiled binaries for every supported engine version — no Visual Studio, no Xcode, no compile step |
| Physics | Chaos (engine default) |
| Platforms | No platform-specific code |

### Engine plugins
 
Four plugins appear in your Plugins list after installing. **All four already ship with Unreal Engine** — nothing to download, nothing to switch on by hand. `PropStreamingSystem` declares them as dependencies, so they are enabled along with it.

That list can look alarming for a prop system. It should not, and here is the short version:

```
What your packaged game needs:         nothing
What baking props in the editor needs: Editor Scripting Utilities
What the Prop Placement Tool adds:     Scriptable Tools ×2
What the example impact sounds need:   MetaSound
```

**The runtime streaming path depends on no plugin at all.** Pooling, activation, the HISM swap and the physics handoff use engine core and Chaos only. Three of the four are declared `Editor`-only in the `.uplugin`, so they are not part of a packaged runtime build — they exist for the tooling you use while authoring, not for the game you ship.

#### Required

| Plugin | Why | What breaks without it |
|---|---|---|
| **Editor Scripting Utilities** | `EUW_PropPlacementTool` — the management widget | The widget will not compile, so you lose **Bake**, level validation, system status and the maintenance tools. Props cannot be baked into zones, and unbaked props never appear in game |

⚠️ Only **one** node in the widget actually comes from this plugin — the confirmation dialog on `Extract Zone To Actors`. Everything else, including spawning, deleting and selecting actors in the editor, goes through `Editor Actor Subsystem`, which is part of the engine itself. One node is still enough to stop the widget compiling, so the plugin stays required.

#### Optional

| Plugin | What it is for | What you lose by removing it |
|---|---|---|
| **Scriptable Tools Editor Mode** | hosts the Prop Placement Tool | the editor mode the tool lives in — it cannot be selected at all |
| **Scriptable Tools Framework** | the tool itself and its settings | Place, Select, Scatter and Spline placement. **Props can still be placed by hand** and baked as usual |
| **MetaSound** | the example impact sounds | the included `MSS_Impact_Template` and its presets. The audio layer is **event-driven**, so Wwise, FMOD or your own setup works regardless — the system tells you a prop was hit and does not care what plays the sound |

🟢 The Prop Placement Tool is a convenience for populating a level quickly. It is not the system. Everything it does you can do by placing `BP_PropSpawnPoint` actors yourself.

#### Removing one you do not want

🔴 **Unchecking it in the Plugins browser will not stick.** `PropStreamingSystem.uplugin` lists these as dependencies, so the engine switches them back on at the next launch. That is not a bug — it is how plugin dependencies work.

To actually remove one:

1. Open `Plugins/PropStreamingSystem/PropStreamingSystem.uplugin` in a text editor
2. Delete its entry from the `"Plugins"` array
3. **Delete the assets that used it**, or they will fail to load and fill your log with warnings:
   - Scriptable Tools → `EUB_PropPlacement`, `TPS_PropPlacement`
   - MetaSound → `MSS_Impact_Template` and its presets

⚠️ Editing `.uplugin` means an update to this plugin will overwrite your change. Note it somewhere.

🟢 **Before you do any of that, check whether it is worth it.** The three editor-side plugins add nothing to your packaged game and cost only a little editor startup time. Removing them buys you a shorter list in the Plugins browser and not much else.
 
**The system is Blueprint-first by design, with one C++ class.** `FastSetPropCollision` exists for a single reason: toggling collision through the normal Blueprint route rebuilds the physics state, and at the rate props activate and deactivate, that cost is measurable. Everything else is Blueprint, and that is deliberate — you can read, debug and change the whole system without a compiler.

## Known limits — read this before you buy

Honest boundaries are cheaper than refunds.

- **Multiplayer is not supported in v1.** There is no replication and no network synchronisation. The architecture does not *block* adding it later, but it does not do it today.
- **No Chaos Geometry Collection destruction.** Props are rigid bodies that get knocked around; they do not shatter.
- **No save/load of prop state between sessions.** Props always start a level in their authored positions. For restarting a level, `ResetAllProps()` returns every prop to its spawn point in one call, so you do not need to reload the level to get a clean slate.
- **Specialised prop behaviour** (explosive, breakable, fuel leak) is not included.

→ Full detail, plus the smaller behavioural limits worth knowing: **Limitations & scope**.

---

## Where to go next

- **Quick start** — get props streaming in your own level.
- **Core concepts** — zones, pool, activation sources, prop lifecycle. Read this before the reference pages; everything else uses this vocabulary.
- **Limitations & scope** — what this system deliberately does not do.
