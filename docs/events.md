# Events

Three Event Dispatchers let you hook your own gameplay onto props — score, FX, damage, audio, statistics — **without touching the system itself**.

All three live on `BP_PropStreamingManager`.

---

## Why they are on the manager

This is worth one paragraph, because the obvious place would be the prop.

Pool objects are created at runtime inside `CreatePool()`. You never have a reference to one, and every object is constantly reused as a different prop. Binding to a prop actor would mean binding to something that does not exist yet, and whose identity changes every few seconds.

The manager, by contrast, is one actor you can find and bind to once.

---

## Subscribing

```
Event BeginPlay
  → Get Actor Of Class (BP_PropStreamingManager)
  → Is Valid?
      → Bind Event to On Prop Hit
      → Bind Event to On Prop Activated
      → Bind Event to On Prop Returned To Pool
```

Bind only to what you need. Nothing is slower for having an unbound dispatcher.

A working subscriber ships with the system: **`BP_PropEventListenerExample`** in `Examples/`. It is the simplest possible reference — open it, see how the binding is done, copy the pattern into your own actor.

---

## Signatures

| Dispatcher | Parameters | Broadcast when |
|---|---|---|
| **`OnPropActivated`** | `EventData` | A prop has become physical. Fires at the end of activation, after the prop's state and the peak-active counter are updated. |
| **`OnPropHit`** | `EventData`, `Hit`, `ImpactMagnitude`, `OtherActor` | **Every collision** involving an active prop. |
| **`OnPropReturnedToPool`** | `EventData` | A prop has gone back to being a dormant HISM instance and its pool slot is free again. |

### `OnPropHit` parameters in detail

| Parameter | Type | What it gives you |
|---|---|---|
| `EventData` | `FPropEventData` | Which prop, and where — see below |
| `Hit` | `FHitResult` | The full hit result: impact point, normal, the component that was hit, physical material |
| `ImpactMagnitude` | Float | How hard the collision was. Use it to scale volume, particle size, damage, screen shake |
| `OtherActor` | Actor | What hit the prop. Check this if you only care about hits from the player, or want to ignore prop-on-prop collisions |

⚠️ **`OnPropHit` fires on every collision, not only on the first one.** A barrel knocked into a wall and then onto the ground will broadcast several times. If you want "the moment this prop was hit by the player", filter on `OtherActor` and your own state, not on the event alone.

---

## `FPropEventData`

The context struct carried by all three dispatchers. Four fields:

| Field | Type | Notes |
|---|---|---|
| `PropDefinition` | `PDA_PropDefinition` reference | Which prop type this is. The cleanest way to branch your reaction — a hit on a bottle should not sound like a hit on a fence. |
| `GlobalPropID` | Integer | Identifies **this activation episode** |
| `PropActor` | `BP_PhysicalProp` reference | The pooled actor currently acting as this prop |
| `WorldLocation` | Vector | Where the prop is |

### 🔴 Never store `PropActor`

It is a pooled actor. Once the prop returns to the pool, that same actor will come back as a **different prop** — possibly a different type entirely. A stored reference does not become invalid; it silently starts pointing at something else, which is worse.

Use it inside the event handler and let it go. If you need to remember something, remember values, not the reference.

### 🔴 `GlobalPropID` is not a prop's identity either

It identifies one trip out of the pool. Hit the same barrel three times with sleeps in between and you will see three different IDs.

| You want to | Use |
|---|---|
| Correlate `OnPropActivated` → `OnPropHit` → `OnPropReturnedToPool` within one episode | `GlobalPropID` |
| Remember something about a specific prop for the whole level — "this barrel has been hit twice" | the prop's **zone and instance index**, read from `PropActor`'s runtime component during the event, and stored as values |
| React differently per kind of prop | `PropDefinition` |

---

## The example listener

`BP_PropEventListenerExample` subscribes to `OnPropHit` and plays the `ImpactSound` from the prop's Prop Definition, with volume and pitch driven by `ImpactMagnitude`.

It exists for two reasons: to give you a working binding to copy, and to make the shipped example Data Assets audibly complete out of the box.

**If you have your own audio solution** — FMOD, Wwise, your own component — delete this actor, leave `ImpactSound` empty on your Prop Definitions, and subscribe to `OnPropHit` yourself. The system does not play any audio on its own; all of it runs through this one example subscriber, so removing it removes the entire audio layer cleanly.

---

## Recipes

**Score for knocking things over**

Bind `OnPropHit`, filter `OtherActor` to the player, read `PropDefinition` to decide how many points, and guard against repeat hits on the same `GlobalPropID` if you only want to score once per episode.

**Impact FX**

Bind `OnPropHit`. Spawn your effect at `Hit → Impact Point`, orient it with `Hit → Impact Normal`, and scale it with `ImpactMagnitude`. `Hit → Phys Material` lets you pick a different effect for metal and wood without reading the Prop Definition at all.

**Pool pressure telemetry**

Count `OnPropActivated` minus `OnPropReturnedToPool` to see how many props are active, or just read the debug overlay. Useful during development to confirm your `PoolSize` is right — see [Manager](manager.md).

**Objective tracking**

For "destroy 10 crates", bind `OnPropHit`, filter by `PropDefinition`, and count distinct `GlobalPropID` values. For `DestroyOnSleep` props, `OnPropReturnedToPool` is the cleaner signal — it fires once, when the prop is finished with.

---

## What to read next

- **[Prop Definitions](prop-definitions.md)** — `ImpactSound`, and the lifecycle modes the events report on.
- **[Core concepts](concepts.md)** — what activation and return actually mean.
- **[Prop Streaming Manager](manager.md)** — where the dispatchers live.
