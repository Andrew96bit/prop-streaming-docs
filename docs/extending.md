# Adding prop types

**A new type of prop is one new Data Asset. Nothing else.**

That sentence is the headline claim of this system, so this page spells out exactly what it covers — and what it would take to break it.

---

## The whole workflow

### 1. Prepare the mesh

| Requirement | Why |
|---|---|
| **Simple collision primitives** — boxes, spheres, capsules, or a convex hull | Unreal cannot simulate per-triangle collision. A mesh with only complex collision will not work as a physics body, in this system or anywhere else. |
| **Pivot at the base** | The convention the editor tools assume. If the pivot sits inside the mesh instead, the prop will sink into the ground when placed — fix it with `GroundOffset` rather than re-exporting. |
| **One mesh, not an LOD-less hero asset** | The same mesh is used both as the HISM instance and on the physical actor, and there may be hundreds of instances. Treat it like any other instanced prop: sensible triangle count, LODs if you have them. |

### 2. Duplicate a Prop Definition

Pick the closest shipped example in `Examples/DataAssets/` — `DA_Barrel`, `DA_Cone`, `DA_RoadSign`, `DA_Fence` — and duplicate it. Name it `DA_` + your prop.

Starting from an example rather than a blank asset means the physics and sound are already sensible and you change two or three fields instead of filling in everything.

### 3. Fill in the fields

The ones that actually matter for a new type:

| Field | What to think about |
|---|---|
| `Static Mesh` | your mesh |
| `Mass` | the single biggest influence on how the prop feels when hit |
| `Angular Damping` | raise it for anything that should not spin for a long time |
| `Lifecycle Type` | `Reusable` for permanent furniture, `DestroyOnSleep` for one-use clutter |
| `Start Asleep` | enable it if the prop has a high centre of mass and would topple on a slope |
| `Ground Offset` | only if the mesh pivot is not at its base |
| `Impact Sound` | leave empty if you have your own audio layer |

→ [Prop Definitions](prop-definitions.md) for the full reference.

### 4. Place the props

Use the editor tools: place them one at a time, scatter them into a zone, or distribute them along a spline. Then **bake**.

→ [Editor tools](editor-tools.md)

### 5. Press Play

There is no step 5. The zone creates the HISM component for your new type on its own, the manager finds it through the zone, and the pool hands out the same universal actor it uses for everything else.

---

## What you did not have to do

This is the part worth checking against whatever system you are comparing this one to.

- ❌ No new Blueprint class
- ❌ No change to the manager
- ❌ No change to the pool, and no change to `PoolSize` unless you have genuinely raised how many props can be active at once
- ❌ No enum to extend
- ❌ No registration list to add your type to
- ❌ No HISM component to create or configure
- ❌ No code, in Blueprint or C++

If you ever find yourself doing one of these to add a prop type, something has gone wrong — either in your setup or in our documentation. The former is more likely; the latter is worth telling us about.

---

## Going further than a new prop type

### Reacting to props in your own gameplay

Everything beyond "a prop exists and can be knocked over" is done through the three event dispatchers, from your own actor, without touching the system: score, FX, damage, screen shake, objectives, statistics.

→ [Events](events.md)

### Your own audio

The system plays no audio itself. All of it runs through one shipped example subscriber, so if you use FMOD, Wwise or your own component: delete `BP_PropEventListenerExample`, leave `Impact Sound` empty, and subscribe to `OnPropHit` — you get the impact magnitude and the full hit result.

### Behaviour the `Features` field would have provided

Explosive, breakable, fuel-leaking props are not in v1.0. You do not need to wait for them: an explosive barrel is `OnPropHit` → check `PropDefinition` → check `ImpactMagnitude` → run your own explosion. The system's job is getting the prop physical and telling you it was hit; what that means in your game is yours.

What you should **not** do is add that logic inside the system's Blueprints. Keep it in your own actor, and plugin updates stay painless.

---

## What not to do

Each of these has a practical consequence, not just an architectural objection.

### Do not create a Blueprint per prop type

`BP_Barrel`, `BP_Cone`, `BP_Crate` — this is the instinct the system exists to replace.

**The practical consequence:** the pool hands out one universal actor class. A prop type backed by its own Blueprint is not in the pool, so it would not stream at all — you would have built an ordinary physics actor and lost every benefit you bought this for.

### Do not put per-type values in a Blueprint graph

Mass, sound, delays, lifecycle — if any of it lives in a graph instead of a Data Asset, the "new type is one asset" property is gone, and so is the ability to tune props without recompiling.

### Do not spawn or destroy props at runtime

The whole measured advantage comes from a pool created once. Spawning props next to the system does not extend it; it reintroduces exactly the cost the system was built to remove.

If you need more props active at once, raise `PoolSize`. That is what it is for.

### Do not edit the plugin's own assets

Not the enums, not the universal prop Blueprint, not the manager. Your changes would be overwritten or conflict on the next plugin update, and the conflict shows up as compile errors that are hard to trace back to their cause.

Everything you need is reachable from the outside: Data Assets you own, the component on your actor, and the three dispatchers.

### Do not hold on to `PropActor` from an event

It is a pooled actor. After the prop returns to the pool, that reference silently points at a different prop. → [Events](events.md)

---

## About the move to C++

The system is Blueprint-first by design, with one C++ class where it was measurably necessary. The architecture was built to map **1:1** onto its C++ form — same class names, same function names, same responsibilities, same data structures.

What that means for you: migration is mechanical rather than a rewrite, and it can be done **one subsystem at a time** rather than all at once. If you plan to take parts of this into C++ in your own project, nothing in the Blueprint design will fight you.

---

## What to read next

- **[Prop Definitions](prop-definitions.md)** — every field, in detail.
- **[Editor tools](editor-tools.md)** — placing and baking.
- **[Limitations & scope](limitations.md)** — what the system deliberately does not do.
