# Activation Sources

`BPAC_ActivationSource` is the component that wakes props up. Add it to any actor that should bring props to life.

**This is the only edit you make inside your own Blueprint for the entire system.** Everything else is assets, actors and Data Assets.

---

## Setup

1. Open the Blueprint of whatever should wake props — your vehicle, your character, a moving obstacle.
2. **Add Component → Activation Source.**
3. Set its `Activation Radius` to suit how fast that actor moves.

The component registers itself with the manager at `BeginPlay` and unregisters at `EndPlay`. There is no list to add it to, and no manual registration anywhere.

> **The system has no dependency on vehicle classes.** It only ever works with the list of registered activation source components, never with `Get All Actors Of Class` or actor tags. That is why a camera, a character, a trigger volume or a rolling boulder works exactly as well as a car.

---

## Field reference

Three fields. That is the whole component.

#### `ActivationRadius` — Float · default **4000.0**

How far from this source props become physical, in Unreal units — so the default is **40 metres**.

> ```
> Distance from this source within which props become physical, in Unreal units (4000 = 40 m).
> Size it for two things: how fast this source moves, so props are ready before it arrives, and
> how far away props must still be able to react to being hit by something else. A prop outside
> every radius keeps its collision but has no physics body, so it behaves like an immovable
> object. A larger radius means more props active at once - check Pool Size on the Prop
> Streaming Manager.
> ```

There are **two independent reasons** to make the radius larger, and most people only think of the first one.

##### Reason 1: the source's speed

The radius has to be large enough that the system finishes waking a prop before the source arrives at it.

| Source speed | Time to cross 4000 units | |
|---|---|---|
| 5 km/h (walking) | 29 s | far more than needed |
| 50 km/h (13.9 m/s) | 2.9 s | plenty |
| 100 km/h (27.8 m/s) | 1.4 s | comfortable |
| 150 km/h (41.7 m/s) | 0.96 s | the shipped default assumes roughly this |
| 250 km/h (69.4 m/s) | 0.58 s | **raise the radius** |

If props visibly pop in, this is the number to look at: the radius must leave room for one activation check (0.1 s of travel at the default interval) plus time to react.

##### Reason 2: how far away props must still be able to react

🔴 **This one is easy to miss and it looks like a physics bug when it bites.**

A dormant prop keeps its real collision, but it has no physics body — so it cannot move. Anything that hits it bounces off as though it were bolted to the ground.

Picture a small bottle standing just **outside** the radius, but well within sight. You knock a barrel into it. The bottle cannot react, so the barrel rebounds off the bottle like it hit a wall. A heavy object bouncing off a light one is exactly the kind of thing a player notices immediately, and nothing about it looks like a radius setting.

So the radius should cover not only *what this source will reach*, but *what might get hit by something this source sets in motion*. In practice that means sizing it generously around the source rather than minimally — roughly the distance a prop can realistically be thrown, added to the reach of whatever the player does directly.

**What a larger radius costs:** more props active at once, so a bigger pool and more activations per update. Finding them is cheap — the search uses the engine's spatial index — but waking them is not, so the radius is the main cost lever in the system.

#### `SupportsPersistentActivation` — Boolean · default **true**

Whether this source **keeps** props awake while it is nearby, or only wakes them once.

> ```
> Whether this source keeps props awake while it stays nearby (true) or only wakes them once
> (false). Leave it on for anything the player controls or that drives the action. Turn it off
> for a physics object that carries a source - a rolling rock, a wrecking ball - because one
> that comes to rest next to a prop would otherwise hold that prop active, and its pool slot,
> for the rest of the level.
> ```

| Value | Behaviour | Use for |
|---|---|---|
| **`true`** — *persistent* | While this source is inside the radius, props stay active and will not be packed away, even if physics has reported them asleep. | The player's own actor, AI opponents — anything the player controls or that drives the action. |
| **`false`** — *temporary* | The source wakes props once and then stops influencing them. Props go to sleep normally even if it is still sitting right there. | A rolling rock, a wrecking ball, a falling container, any physics object that happens to carry a source. |

🔴 **This field exists to prevent a specific failure.** A physics object with a persistent source that comes to rest next to a barrel would hold that barrel active forever — one pool slot gone for the rest of the level, repeated for every such object. Marking moving physics objects as temporary is what stops that.

The rule of thumb: **if the thing carrying the source can come to a stop and stay there, make it temporary.**

#### `IsEnabled` — Boolean · default **true**

Turns this source's participation off without removing the component. The manager keeps it registered and simply skips it.

Use it for cases where the actor is in the level but should stop waking props: a competitor that has been eliminated, a character who has been knocked out, a camera taking over for a cutscene, or AI opponents you want inert during a tutorial.

> If **every** registered source is disabled, the startup check reports it as a warning — because "nothing reacts" with sources present but all switched off is otherwise a confusing thing to debug.

---

## Several sources at once

Any number of sources can be active in different places at the same time, and they are genuinely independent:

- Each has its own radius.
- Each has its own **activation budget** per update (`MaxActivationsPerSourcePerTick` on the manager), so two sources reaching the same cluster together cannot combine into one frame spike.
- A prop stays awake while **any** persistent source is near it.

⚠️ **The cost that actually scales with source count is pool size, not CPU.** Each extra source brings its own radius, and every prop inside it needs a pool slot. In the stress test, one source peaked at about 40 active props; ten sources needed around 400. The game-thread cost of the extra scanning is small by comparison.

So when you add AI opponents, the number to re-check is `PoolSize` — see [Manager](manager.md). Measured figures and the configuration they came from are on the [Performance & tuning](performance.md) page.

---

## Debug visualisation

With `bEnableDebug` on, each source draws its activation radius as a sphere in the world. It turns a number in the Details panel into something you can actually judge against your level: you can see whether the radius reaches the next cluster of props early enough, and whether it covers the props a player could knock something into.

→ [Debugging](debugging.md)

---

## Known limitation: a temporary source that arrives late

A temporary source — say a boulder — rolling towards a prop from a long way off can wake it, and the prop's `Sleep Delay` can expire and pack it away **before the boulder physically arrives**. The boulder then hits a dormant prop, which reacts by waking up again, so the interaction is not lost, but it may look like a beat of hesitation.

This is known and **deliberately not worked around in v1.0**. Fixing it in general would mean predicting arrival times from velocity, which is a lot of machinery for a case most projects never hit. If it matters to you, raise `Sleep Delay` on the affected Prop Definition, or give the source a larger radius so the prop wakes later relative to the approach.

---

## What to read next

- **[Prop Streaming Manager](manager.md)** — the activation budget and the scan rate.
- **[Core concepts](concepts.md)** — how activation and deactivation actually run.
- **[Events](events.md)** — reacting to props being hit.
