# Core concepts

Read this once before the reference pages. Every other page in this documentation uses the vocabulary defined here, and two of these ideas — **the two forms of a prop** and **the shared pool** — explain almost every behaviour you will see at runtime.

---

## A prop has two forms, never both at once

This is the whole system in one sentence. Everything else follows from it.

| Form | What it actually is | Cost |
|---|---|---|
| **Dormant** | One instance inside a Hierarchical Instanced Static Mesh component. No actor. No physics body. Nothing ticking. | Shares a draw call with every other instance of its type. Effectively free. |
| **Active** | A pooled Static Mesh Actor placed exactly where the instance was, with Chaos physics simulating. | One actor, one physics body — for as long as it is moving. |

A prop is in exactly one of these forms at any moment. The transition between them is invisible to the player: the physical actor appears at the instance's exact transform in the same frame the instance is hidden.

> **Dormant does not mean absent.** A dormant prop keeps its real collision by default, so other props, explosions and vehicles still bump into it correctly. It simply has no physics body of its own to move. This is deliberate — see [Limitations & scope](limitations.md) for the cost side of that choice.

---

## The six things in the system

### Prop Definition — `PDA_PropDefinition`

A Data Asset describing **one type** of prop: its mesh, its mass and physics, its sound, its lifecycle, how long it waits before going back to sleep.

This is where all configuration lives. There are no prop settings anywhere in the Blueprint graphs.

**Adding a new type of prop means creating one of these and nothing else.** No new Blueprint, no change to the manager, no change to the pool. The shipped examples — `DA_Barrel`, `DA_Cone`, `DA_RoadSign`, `DA_Fence` — are examples, not part of the system; you are expected to make your own.

→ [Prop Definitions](prop-definitions.md)

### Prop Zone — `BP_PropZone`

A box in the level that owns a group of props.

A zone owns three things: the HISM components for every prop type inside it (one component per type), the records describing every prop instance it holds, and its own bounds. Props belong to exactly one zone.

Zones are the unit of streaming and the unit of filtering. The manager asks "is any activation source near this zone?" before it looks at a single prop inside it, which is why a level can hold thousands of props cheaply. Zones are also self-contained enough to be streamed in and out by World Partition or Level Streaming without the architecture caring.

→ [Prop Zones](zones.md)

### Activation Source — `BPAC_ActivationSource`

A component you add to any actor that should wake props up.

A character, a vehicle, an AI, a flying camera, a moving trigger — anything. Each source carries its own radius and its own independent budget of activations per update, so two cars arriving at the same cluster cannot combine into one frame spike.

There can be any number of sources on a level, and they work independently in different places at the same time.

→ [Activation Sources](activation-sources.md)

### The Manager — `BP_PropStreamingManager`

One actor per level. The orchestrator.

It owns the pool, the registry of currently-active props, and the list of registered zones and sources. It runs the periodic checks on timers.

What it deliberately does **not** own: no HISM components, no meshes, no physics, no audio. Those belong to the zone and to the prop. A manager that owned them would be the God Object the architecture exists to avoid.

→ [Prop Streaming Manager](manager.md)

### The Pool

A fixed number of `BP_PhysicalProp` actors, created **once** at level start and then never created or destroyed again.

When a prop needs to become active, the manager takes a free actor from the pool and tells it to become a barrel, or a cone, or whatever the Prop Definition says. When the prop is done, the same actor is reset and handed back.

This is the reason there are no allocation hitches mid-game, and it is also the system's main hard limit: **the pool size is the maximum number of props that can be physically active at the same moment.** Size it for your worst case, not your average — several sources arriving at one dense cluster at once.

A pool that is too small does not crash; props simply fail to activate until a slot frees up, and the system warns you in the log.

### The Physical Prop — `BP_PhysicalProp`

The single universal actor that every active prop uses. There is exactly one of these Blueprints in the system, and there will never be a `BP_Barrel` or a `BP_Cone`.

It carries a runtime component (`BPAC_PropRuntime`) that holds its current state and applies whichever Prop Definition it has been handed.

---

## The lifecycle of one prop

### States

A prop is always in exactly one of three states:

```
Dormant  ──activate──▶  Active  ──falls asleep──▶  PendingSleep  ──delay──▶  Dormant
   ▲                                                                            │
   └────────────────────────────────────────────────────────────────────────────┘
```

| State | Meaning |
|---|---|
| **Dormant** | A HISM instance. No actor, no physics. |
| **Active** | A pooled actor with Chaos physics running. |
| **PendingSleep** | Physics has reported the body asleep, but the prop waits a configurable delay before being packed away — so a nudge that is about to arrive does not require a full re-activation. |

There is no fourth state. `Retired` — described below — is a flag on a prop's record, not a state of its own.

### Activation, step by step

```
A source comes within its radius of a zone
   → the manager takes a free actor from the pool
   → the runtime component applies the Prop Definition (mesh, mass, physics, sound)
   → the HISM instance is hidden
   → Chaos takes over
   → OnPropActivated fires
```

### Deactivation, step by step

```
The physics body stops moving
   → OnComponentSleep fires  (an event — the system does not poll for this)
   → the prop enters PendingSleep
   → after the sleep delay, its final transform is written into the HISM instance
   → the actor is fully reset and returned to the pool
   → OnPropReturnedToPool fires
```

> **Deactivation is event-driven, not polled.** The system is told that a prop has stopped moving; it does not check every frame to find out. This is why there is no Event Tick anywhere in the system.

### Props stay where you knocked them

If a prop ends up somewhere new, that is where it stays. The final transform of the physical actor is written back into the HISM instance, so the dormant prop you see afterwards is in its new position and rotation — not back where it started.

A knocked-over barrel stays knocked over for the rest of the level.

---

## Lifecycle modes

Each Prop Definition picks one of two modes. This is the v1.0 set.

| Mode | Behaviour | Typical use |
|---|---|---|
| **Reusable** | Goes back to being a dormant HISM instance after every interaction, forever. | Barrels, cones, tyres — anything that should keep being hittable. |
| **DestroyOnSleep** | After its first real hit, the prop is retired permanently: hidden, and never activated again. | Bottles, crates, anything that should look consumed once used. |

### Retired props

A **retired** prop is one that will not be activated again. There are two ways a prop becomes retired:

1. It is a `DestroyOnSleep` prop that has been hit.
2. It is any prop that has been knocked **out of its own zone** — the system cannot manage a prop that is no longer inside the zone that owns it.

Retiring is a flag on the prop's record, not a state. A retired prop is Dormant, with its instance hidden.

### Props that escape can come home

A reusable prop knocked out of its zone does not have to stay gone. If its Prop Definition has **Return After Escape** enabled, it goes back to its spawn point once the zone has been clear of all activation sources for long enough.

Two details worth knowing before you enable it:

- The wait is measured from **the last time anything happened in that zone**, not from the moment this particular prop was knocked out. A source coming near, or another prop escaping, restarts the clock for the whole zone.
- Returns happen **in chunks**, a configurable number per check, so a badly wrecked zone does not pay for all its returns in one frame.

→ [Prop Zones](zones.md) covers the parameters.

---

## Authoring vs runtime: spawn points and baking

Props are placed in the editor and then **baked**. These are two different kinds of data and confusing them is the most common setup mistake.

| | Editor time | Runtime |
|---|---|---|
| What it is | `BP_PropSpawnPoint` actors you place, scatter or distribute along a spline | A list of records inside each zone |
| Where it lives | On the level, visible, selectable, movable | In the zone's baked data |
| After baking | **Gone from the level** | Built fresh at level start |

**Bake** converts the spawn points you placed into the zone's stored data and removes the spawn point actors from the level. That is why a packaged game contains no spawn point actors at all.

🔴 **A spawn point you forgot to bake is the classic first problem.** It is not part of any zone, so no prop will ever stream there — but the spawn point's preview mesh is still on the level, and you will drive into something you cannot see. The **level validator** exists to catch exactly this, and it reports it before you press Play.

→ [Editor tools](editor-tools.md)

---

## Identifying a prop in your own code

If you hook the event dispatchers, you will see two kinds of identifier in the payload. They are not interchangeable.

| | What it identifies | Lifetime |
|---|---|---|
| **Global Prop ID** | One **activation episode** — one time a prop was taken out of the pool | Issued on activation, dead the moment the prop returns to the pool |
| **Zone + Instance Index** | The **prop itself** | Permanent for the life of the level |

🔴 **A Global Prop ID is not a prop's identity.** Hit the same barrel three times and you will see three different IDs. Use it to correlate `OnPropActivated` → `OnPropHit` → `OnPropReturnedToPool` within a single episode. If you need to remember something about a specific prop across activations — "this barrel has been hit twice" — key it on the zone and instance index instead.

→ [Events](events.md)

---

## How the system spends its time

Understanding this makes the tuning parameters obvious instead of mysterious.

**Nothing runs on Event Tick.** Three periodic checks run on timers, each with its own configurable interval:

1. **Activation check** — which props should wake up.
2. **Force-sleep check** — has any active prop been active too long? A prop that gets wedged, or thrown somewhere it will never settle, would otherwise hold a pool slot forever.
3. **Return check** — are any escaped props due to go home? Zones with nothing to return are skipped before any distance work, so this costs nothing on a clean level.

**The activation check does not walk your props.** It asks the engine's own spatial index for instanced meshes which instances fall inside the source's radius, and gets back only those. A zone holding five thousand props costs no more to check than one holding fifty, because neither number is ever iterated.

The two clean-up checks are time-sliced instead: force-sleep and return both process a bounded number of props per update, so a level-wide event cannot turn into one long frame.

The practical consequence: **a prop wakes up within one activation interval of entering the radius** — 0.1 s at the default — no matter how large the level is. The radius still has to be generous enough that 0.1 s of travel leaves room to react, so a faster vehicle wants a larger radius rather than a shorter interval.

→ [Performance & tuning](performance.md)

---

## What to read next

- **[Quick start](quick-start.md)** — put this into your own level.
- **[Prop Definitions](prop-definitions.md)** — the Data Asset, field by field. The page you will come back to most.
- **[Limitations & scope](limitations.md)** — the boundaries, stated plainly.
