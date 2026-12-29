# Limitations & scope

This page exists because honest boundaries are cheaper than refunds — for you and for us. Read it before you buy, not after.

Nothing here is a defect list. These are decisions, their consequences, and the things that have not been measured yet.

---

## Not in version 1.0

Four capabilities are deliberately out of scope. The architecture does not *block* any of them, and each could be added later without rebuilding anything — but none of them is here today.

| | |
|---|---|
| **Multiplayer** | No replication, no network synchronisation. If you need props to be consistent across clients, this system does not do that for you in v1. |
| **Shattering destruction** | Props are rigid bodies that get knocked around and roll. No Chaos Geometry Collection, no breaking into pieces. |
| **Save / load between sessions** | Props always start a level in their authored positions. See the note on `ResetAllProps()` below for restarting within a session. |
| **Specialised prop behaviours** | Explosive, breakable, fuel-leaking and similar components are not included. The `Features` field on a Prop Definition is a declared extension point with no working values in v1.0. |

## Engine and distribution

| | |
|---|---|
| Engine | **Unreal Engine 5.7+.** Builds for earlier versions are not available yet. |
| C++ toolchain | **Not needed.** The plugin ships precompiled for every supported engine version, so Blueprint-only projects work as they are. |
| Platforms | No platform-specific code. See *What has not been measured* below for what that does and does not promise. |

---

## Behaviours that can look like bugs

These are the ones worth knowing in advance, because every one of them has an innocent-looking surface and a real reason underneath.

### Dormant props have collision but cannot move

By default, a prop that is not active keeps its real collision, and has no physics body. So it blocks things, but nothing can push it.

The visible consequence: knock a barrel into a **dormant** bottle and the barrel bounces off as though the bottle were bolted down. A heavy object rebounding off a light one is immediately noticeable, and nothing about it suggests a settings problem.

🔴 **This is a trade between two imperfect options, not an oversight.** The alternative — no collision on dormant props — was the original design, and it was reversed after two real failures: when the pool runs dry, a vehicle drove straight through a fully visible prop; and anything thrown at a prop from outside the activation radius passed through it as if it were not there. Being blocked by something that should have moved is the less damaging of the two.

**What to do about it:** size `ActivationRadius` generously enough to cover props that could be hit by something the player sets in motion, not just props the player will reach. → [Activation Sources](activation-sources.md)

**If the other trade suits a prop type better,** `DormantCollision` turns dormant collision off for that type. It is the right choice only for props nothing can physically reach, and it brings back both failures described above for anything else. It is also the single largest performance lever in the system — see [`DormantCollision`](prop-definitions.md#dormantcollision--boolean).

### `ReturnDelay` measures zone quiet time, not prop time

Every escaped prop in a zone counts its delay from **one shared clock** belonging to that zone. The clock restarts when an activation source comes near, and when any other prop escapes.

Set 3 seconds, knock props out one after another, and the whole batch returns noticeably later than 3 seconds after the first one left. This is the most commonly misread behaviour in the system.

### On a compact level, escaped props may never return

Props return only once **every** activation source is further than `ActivationRadius × ReturnRadiusMultiplier` from the zone's bounds. At the shipped defaults that is 160 metres.

On a tight level where the player never gets that far from anything, the condition is never met and props simply stay where they landed. That is configuration, not malfunction — lower the multiplier and accept that props may reappear within view, or leave the feature off.

### A prop knocked out of its zone is retired

The system cannot manage a prop whose owning zone no longer contains it, so such a prop is hidden and not activated again. With `bReturnAfterEscape` it comes home instead; without it, it is gone for the rest of the level.

### A slow-moving temporary source can arrive after the prop has gone back to sleep

A rolling object with a *temporary* activation source can wake a prop from far away, and the prop's `Sleep Delay` can expire before the object physically arrives. The object then hits a dormant prop, which wakes again — so nothing is lost, but there can be a visible beat of hesitation.

Deliberately not worked around in v1.0: solving it in general means predicting arrival from velocity, which is a lot of machinery for a case most projects never hit.

### Two fields are inert on `DestroyOnSleep` props and do not look it

`bReturnAfterEscape` and `ReturnDelay` only work on `Reusable` props. On a `DestroyOnSleep` Prop Definition they do nothing — and Unreal cannot grey out a Blueprint field conditionally, so they look perfectly editable.

### A pool that is too small fails loudly

If `PoolSize` is below the peak number of props active at once, some props in a dense cluster simply do not react.

🟢 **This one tells you.** The log says so, and `ValidateAllZones()` reports it. Read **Peak Active** from the debug overlay after a representative run and set the pool comfortably above it. → [Manager](manager.md)

### `ReturnChunkSize = 0` behaves as 1

The per-call limit is checked after a return rather than before it, so zero and one do the same thing. Documented rather than fixed: a clamp would mean editing a working graph for a value nobody sets deliberately.

### The editor tools see every loaded level, including hidden ones

The placement tool, the bake buttons and `Rebuild All Zones` all operate on **loaded** levels, and in the Unreal editor a level hidden with the eye icon in the **Levels** panel is still loaded. Only `Remove Selected` unloads one.

So `Rebuild All Zones` reporting more zones than the level you are looking at contains is correct behaviour, not a bug — it found zones in a second loaded level. The log names the level count for exactly this reason. The side effect to watch for is that a rebuild marks each touched level as modified, so you may be offered a save for a level you never opened.

Props and zones are matched **within a level** (see [zones](zones.md)), so no prop can be baked across that boundary. But a `Bake: Zone` that reports `Baked: 0` on a zone full of props is nearly always this: the props and the zone are in different levels.

---

### The manager must live in the persistent level

🔴 **Place `BP_PropStreamingManager` in your persistent level — never in a streaming sub-level or a World Partition cell.**

Two things break if you do not. Zones and activation sources look the manager up when they start; anything that starts *before* the manager exists logs an error and never registers, so props never activate. And the manager owns the pool — if it unloads with its sub-level, the pool goes with it while activated props are still out in the world.

The symptom is a log line from the manager itself: `no activation sources registered`, on a level where the component is clearly present.

🟢 With the manager in the persistent level there is no ordering problem in either direction: placed actors start before a spawned pawn, and a zone arriving later with its sub-level finds the manager already there.

### Unloading a sub-level full of props costs a frame

Measured on a sub-level holding 4500 instances across 27 HISM components:

```
whole unload frame                 10.1 ms   100%
├─ returning active props to pool  0.45 ms     4.5%
└─ engine destroying HISM          ≈9.4 ms    93%
```

🔴 **The 93% is the engine, not this system**, and there is no setting that changes it — the cost scales with how many HISM instances the unloading level holds. Part of it is the collision bodies of dormant props, which is the deliberate trade-off described above.

At 60 FPS that is a dropped frame when crossing a streaming boundary. The lever is **fewer instances per sub-level**, not configuration.

### A full reset of a large level costs about a second

`ResetAllProps()` is synchronous. On a level with thousands of props where most have been disturbed, it takes on the order of **1–2 seconds**.

The cost is concentrated in one place: resetting every prop instance back to its authored position, which is one HISM transform update per instance. Three of the four steps in a full reset are cheap; that one is not.

That is acceptable for its purpose — restarting a level, where a pause is expected and far cheaper than reloading the level — but it is not something to call mid-action. An optimisation pass for this is planned, not done.

---

## What has not been measured

Being specific about this is the point of the page.

| | |
|---|---|
| **The published figures** | come from one stress-test configuration on one machine: 4500 props, 9 zones, packaged Development build, Ryzen 5 1600X with a GTX 1660 Ti at 1920 × 1080. → [Performance & tuning](performance.md) |
| **Level Streaming** | **exercised** — the stress test runs its three modes as three sub-levels, and the level-start measurements are taken on sub-level load. |
| **World Partition** | **architecturally supported but not separately measured.** A zone owns its own HISM components and instances, so unloading a zone takes all of it with it and the manager carries on — but there is no measurement from a World Partition map in this documentation. |
| **`ReturnRadiusMultiplier`** | the default of 4.0 is reasoned, not calibrated against a real level. |
| **Consoles, mobile, VR** | no measurements. The system contains no platform-specific code, and the reasoning for why its advantage grows on weaker CPUs is on the performance page — but reasoning is not a measurement, and this documentation does not present it as one. |

---

## What the architecture leaves open

So you know the ceiling is not where v1.0 stops. Each of these can be added without changing the existing data model or class structure:

multiplayer replication · a save system · replay · shattering destruction · analytics · richer debug visualisation · the `Features` behaviours

The one thing that is **not** on this list is removing the pool. A fixed pool created once is the load-bearing decision of the whole design, and the measured results come from it.

---

## What to read next

- **[Performance & tuning](performance.md)** — the measurements, their configuration, and their limits.
- **[Core concepts](concepts.md)** — why the system behaves the way it does.
