# Prop Definitions

`PDA_PropDefinition` is the single source of configuration for one type of prop. Its mesh, its physics, its sound, its lifecycle — all of it lives here, and nowhere else.

**This is the page you will come back to most.** It is also the only asset you need to touch to add a new type of prop.

---

## Creating one

1. Find the shipped examples in `Examples/DataAssets/`.
2. **Duplicate** the one closest to what you want.
3. Rename it `DA_` + your prop name. Names must be unique.
4. Point `Static Mesh` at your mesh, adjust the physics, save.

That is the whole process. No Blueprint is edited, no manager is touched, no pool is resized, nothing is registered anywhere.

> **Why duplicate rather than create from scratch?** The examples already have sensible physics and sound wired up, so you change two or three fields instead of filling in a blank asset. Creating a fresh one from the `PDA_PropDefinition` class works identically — you just start from engine defaults.

The shipped `DA_*` assets are **examples, not part of the system**. Delete them, edit them or ignore them; nothing in the system references them.

---

## Field reference

Fields are grouped into categories exactly as they appear in the Details panel.

### General

#### `LifecycleType` — `EPropLifecycleType`

**Default: `Reusable`**

What happens to this prop after it has been hit and has settled.

| Value | Behaviour |
|---|---|
| **`Reusable`** | Goes back to being a dormant HISM instance, forever. The prop can be hit again and again for the whole level. |
| **`DestroyOnSleep`** | After its first real hit, the prop is retired permanently — hidden, and never activated again. |

Use `Reusable` for permanent scenery that should stay interactive. Use `DestroyOnSleep` for anything that should look consumed once used.

`DestroyOnSleep` props do not come back when the level is still running. [`ResetAllProps()`](manager.md) restores them, which is what you call when restarting a level.

#### `bReturnAfterEscape` — Boolean

**Default: `false`**

Lets a prop that has been knocked **out of its own Prop Zone** come back to its spawn point, instead of being retired where it landed.

> ```
> When enabled, a prop that has been knocked out of its own Prop Zone returns to its
> spawn point once the zone has been clear of activation sources long enough. Reusable
> props only: it has no effect on DestroyOnSleep props. The wait is set per prop by
> Return Delay, and how far sources must be is set by Return Radius Multiplier on the
> Prop Streaming Manager.
> ```

**Does nothing** on a `DestroyOnSleep` prop — the check requires `Reusable` **and** this flag.

The default is `false` on purpose: this is opt-in behaviour, so updating the plugin never makes your existing props start moving by themselves.

#### `ReturnDelay` — Float

**Default: `3.0`**

How long the zone must stay quiet before this prop goes home.

> ```
> Seconds the owning zone must stay clear of all activation sources before this prop
> returns to its spawn point. The countdown restarts whenever an activation source comes
> near the zone or another prop escapes it. Reusable props with Return After Escape only.
> ```

🔴 **This is not time since the prop was knocked out.** Every prop in a zone measures its delay from **one shared clock** belonging to that zone, and that clock restarts on two events: an activation source coming near the zone, and any other prop escaping it.

The practical consequence: set 3 seconds, knock out props one after another, and the last one to escape resets the wait for all of them. A zone that gets thoroughly wrecked can take noticeably longer than the number in this field.

**Does nothing** unless `bReturnAfterEscape` is enabled on this asset.

### Visual

#### `StaticMesh` — Static Mesh reference

The mesh used for this prop.

🔴 **The same mesh is used in both forms of the prop** — as the HISM instance while dormant, and on the physical actor while active. There is no "low-detail dormant mesh" and no second slot: one asset, both forms. That is what makes the transition invisible.

### Physics

#### `PhysicsSettings` — `FPropPhysicsSettings`

All physics parameters live inside this one struct. There are no physics settings anywhere else.

| Field | Type | Default | What it does |
|---|---|---|---|
| **Mass** | Float | **1.0** | Mass in kilograms, applied as a mass override. The single most important field for how a prop behaves when hit. |
| **Linear Damping** | Float | **0.01** | How quickly linear motion bleeds off. Higher values make a prop stop sliding sooner. |
| **Angular Damping** | Float | **0.0** | How quickly rotation bleeds off. Higher values stop a prop rolling or spinning for a long time. |
| **Sleep Delay** | Float | **2.0** | Seconds the prop waits in `PendingSleep` after physics reports it has stopped, before it is packed back into the HISM. |
| **Max Active Lifetime** | Float | **15.0** | Hard upper limit on how long one prop may stay out of the pool. The force-sleep safety net. |
| **Physical Material** | Physical Material reference | **None** | Surface properties — friction and restitution. The shipped examples use `PM_Metal`, `PM_Plastic`, `PM_Wood`. |
| **Start Asleep** | Boolean | **false** | Puts the body to sleep immediately on activation, so the prop stands still regardless of the surface under it. |


**`Sleep Delay` — why there is a delay at all.** When a prop stops moving, packing it away immediately would mean a full re-activation if anything touches it a moment later. The delay keeps the physical actor around briefly so a follow-up nudge costs nothing. Lower it to free pool slots faster; raise it for props that tend to be hit repeatedly in quick succession.

**`Max Active Lifetime` — why you want this.** A prop that gets wedged against geometry, or thrown somewhere it will never settle, never reports itself asleep and would hold a pool slot for the rest of the level. This field caps that: after this many seconds the prop is forced back into the pool regardless of what physics thinks.

**`Start Asleep` — for props that should not fall over.** A prop with a high centre of mass, such as a road sign, will topple the moment physics takes over if it is standing on any kind of slope — even though it looked perfectly fine as a dormant instance. Enabling this makes the body start asleep, so the prop stands exactly as authored until something actually hits it.

#### `DormantCollision` — Boolean

**Default: `true`**

> ```
> Collision for dormant props of this type.
>
> True (default): a dormant prop blocks movement, so anything that reaches
> it before it activates is stopped instead of passing through.
>
> False: no collision until the prop activates. Removes the HISM physics
> bodies for this type — roughly 60% cheaper to hide and restore instances.
> ```

This field sits beside `PhysicsSettings` rather than inside it, because it is applied to a different object at a different time. Everything in `PhysicsSettings` goes onto the pooled actor on every activation; this goes onto the HISM component once, when the zone starts.

**Why `true` is the default.** Dormant collision is the safety net for props that did not activate in time — the pool was exhausted, the prop was retired, or something reached it from outside the activation radius. Without it, those props are visible but not there. This was the original v1.0 design and it was reversed after both failures showed up in practice; see [Limitations](limitations.md#dormant-props-have-collision-but-cannot-move).

**What `false` buys.** Measured on the shipped stress test: hiding and restoring a HISM instance costs **49.6 µs** with collision and **19.0 µs** without — about 60% of that operation, and roughly a quarter of the total cost of one activation. It also shortens `ResetAllProps()` and the frame spent unloading a sub-level full of props.

**What `false` costs.** Props of that type can be passed through until they activate. For a prop that nothing can physically reach — decoration behind a barrier, props above or below the playable surface — that costs nothing at all. For anything reachable, it reintroduces both failures above.

**It is per type, and it is all-or-nothing within a type.** Collision belongs to the HISM component, and each zone builds exactly one component per Data Asset. One component, one mesh, one prop type — so this setting maps onto a component one-to-one. Setting it on your barrel asset does not affect cones, and there is no way to vary it between individual barrels.

🟢 **No re-bake is needed.** The zone reads this field when it builds its HISM components at `BeginPlay`, so a change takes effect the next time you press Play. `Rebuild All Zones` is an editor preview operation and has nothing to do with it.

### Audio

#### `ImpactSound` — Sound Base reference

**Default: `None`**

> ```
> Sound played when this prop is hit. Accepts any Sound Base asset — Sound Wave,
> Sound Cue or MetaSound, including your own. Volume and pitch are driven by impact
> strength. Used by the built-in example listener (BP_PropEventListenerExample):
> leave this empty if you use your own audio solution such as FMOD or Wwise — an
> empty slot references no asset and costs no memory.
> ```

Playback is handled by the shipped example listener, not by the system itself. If you use FMOD, Wwise or your own audio layer, leave this empty and subscribe to [`OnPropHit`](events.md) instead — you get the impact magnitude in the payload.

### Features

#### `Features` — Array of `EPropFeature`

In v1.0 this enum holds only `None`. It is a declared extension point, not a working feature set.

Specialised behaviours — explosive, breakable, openable — are **not included in v1.0**. See [Limitations & scope](limitations.md).

### Placement

#### `GroundOffset` — Float

**Default: `0.0`**

Vertical offset applied when the editor tools place a prop of this type, multiplied by the prop's scale.

This exists for meshes whose origin is not at their base. If your barrel's pivot sits in the middle of the mesh, placing it on the ground buries half of it; a `GroundOffset` equal to half its height lifts it to sit correctly. Set it once per prop type and every placement tool respects it.

This field affects **editor placement only**. It has no effect at runtime.

---


## Gotchas

🔴 **`ReturnDelay` is a zone clock, not a prop clock.** The most common misreading on this page. Re-read it above if you skipped it.

🔴 **`bReturnAfterEscape` and `ReturnDelay` do nothing on a `DestroyOnSleep` prop.**

🔴 **The mesh must be the same in both forms, so swapping `Static Mesh` changes both.** If you change the mesh on a Data Asset that is already used on a level, re-bake the affected zones: the HISM instances were built from the old mesh's dimensions, and placement offsets will be wrong.

⚠️ **Every field here is `Instance Editable`,** so each `DA_*` asset carries its own values. There is no inheritance between Data Assets — two barrel variants are two independent assets.

---

## What to read next

- **[Prop Zones](zones.md)** — where props live, and the return parameters' other half.
- **[Prop Streaming Manager](manager.md)** — pool size, activation and return intervals.
- **[Adding prop types](extending.md)** — the full workflow from mesh to placed props on a level.
