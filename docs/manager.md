# Prop Streaming Manager

`BP_PropStreamingManager` is the orchestrator. **One per level**, placed anywhere — it has no visual representation and its transform does not matter.

It owns the pool, the registry of currently-active props, and the three periodic checks. It does **not** own HISM components, meshes, physics or audio; those belong to the zones and to the props. That separation is deliberate, and it is why the manager stays small.

---

## Setup

1. Drag `BP_PropStreamingManager` into your level. Once.
2. That is it.

Zones and activation sources register themselves at level start. There is no list to maintain, nothing to wire up, and no order dependency between placing the manager and placing anything else.

> **Two managers on one level is a configuration error.** Each would run its own pool and its own checks over the same zones, so props would be fought over. The editor tool's `Validate Level Setup` reports it as an error in its `SETUP:` row — see [Editor tools](editor-tools.md).

---

## Configuration reference

Every value below is the shipped default. All of them are `Instance Editable`, so you can override them per level.

### Pool

#### `PoolSize` — Integer · default **100**

The number of `BP_PhysicalProp` actors created at level start. **This is the hard ceiling on how many props can be physically active at the same moment.**

This is the single most important number on this page, and the only one with a reliable way to set it:

1. Run your level with `bEnableDebug` on.
2. Play the way a player will — including the worst case, several sources arriving at one dense cluster.
3. Read **Peak Active** from the debug overlay, or just press `ValidateAllZones()` and see whether it warns you.
4. Set `PoolSize` comfortably above the peak.

For reference: in the stress test, one activation source at 4500 props peaked at about **40** active. Ten sources needed **400**.

**What happens if it is too small:** nothing crashes. Props simply fail to activate until a slot frees up, and the log prints `Pool size may be too small — peak demand N`. Visually, you drive into a cluster and some of it does not react.

**What it costs to be generous:** one actor and one physics body shell per slot, resident for the whole level. Raising the pool does not make anything slower — only the number of *simultaneously simulating* props costs CPU, and that is capped by physics, not by the pool.

### Activation

#### `ActivationUpdateInterval` — Float · default **0.1**

Seconds between activation checks. Ten checks per second.

Lower it for faster response at higher CPU cost; raise it if the activation check shows up in your profile. Note that this interval multiplies into the latency formula below, so changing it changes how far ahead the system can see.

#### `InstanceCheckChunkSize` — Integer · default **50**

How many prop records the activation check examines **per zone, per update**. The check does not look at every prop in a zone every time; it walks a window and advances.

This is the parameter that governs **how early a prop wakes up**, and it is worth understanding rather than guessing:

```
full pass over a zone = (instances in that zone / InstanceCheckChunkSize) × ActivationUpdateInterval
```

The time budget you have is how long a source takes to reach a prop after entering its radius. With the default radius of 4000 units (40 m) and a car at 150 km/h (41.7 m/s), that is about **0.96 seconds**.

| Instances in your largest zone | Full pass at the default 50 | |
|---|---|---|
| 50 | 0.10 s | ✅ |
| 100 | 0.20 s | ✅ comfortable |
| 300 | 0.60 s | ✅ workable |
| 500 | 1.00 s | ⚠️ at the budget — raise the chunk size |

🔴 **A chunk size that is too small fails silently.** Unlike the pool, it prints no warning: props simply activate late, or not at all before the car has gone past. If you see props popping in visibly, this is the first number to check — not the activation radius.

If your zones are large, raise this rather than splitting zones. The stress test ran comfortably at 60, and a dedicated optimisation pass used 200.

#### `MaxActivationsPerSourcePerTick` — Integer · default **30**

The maximum number of props **one activation source** may activate in a single update.

This is the burst limiter. Without it, a car arriving at a cluster of 80 barrels would activate all 80 in one update and produce a visible hitch. With it, the work spreads over consecutive updates.

Each source has its own independent budget, which is why several cars arriving at the same place cannot combine into one spike.

⚠️ **Keep this below `PoolSize`.** A budget larger than the pool cannot limit anything — the pool runs dry first and you get the pool's failure mode instead of smooth spreading.

### Force sleep

A prop that gets wedged against geometry, or launched somewhere it will never settle, never reports itself asleep. Without a safety net it would hold its pool slot for the rest of the level. These two values run that net.

#### `ForceSleepCheckInterval` — Float · default **2.0**

Seconds between force-sleep sweeps. This does not need to be frequent — it is a safety net, not a mechanism.

#### `ForceSleepChunkSize` — Integer · default **50**

How many active props the sweep examines per pass, so a large pool never produces one long frame.

The per-prop time limit itself lives on the Prop Definition, as [`Max Active Lifetime`](prop-definitions.md) — it is a property of the prop type, not of the manager.

### Returning escaped props

These three only do anything if at least one Prop Definition has `bReturnAfterEscape` enabled. On a level with none, the check costs almost nothing: zones with nothing to return are skipped before any distance work.

#### `ReturnCheckInterval` — Float · default **1.0**

> ```
> How often the return check runs. The effective return delay is the prop's ReturnDelay
> plus up to one ReturnCheckInterval, because the check is polled rather than
> event-driven. It also sets how long due props wait once Return Chunk Size has been
> reached in a check. Lower = more responsive returns, slightly more CPU on levels that
> have escaped props; zones with nothing to return are skipped before any distance work.
> ```

#### `ReturnChunkSize` — Integer · default **20**

> ```
> Maximum number of escaped props returned to their spawn points in a single check.
> Returns are spread across several checks so that a large pile of escaped props never
> costs one long frame. Props that are already due but over this limit wait for the next
> check, Return Check Interval seconds later. Each return writes one HISM instance
> transform. Values below 1 behave as 1.
> ```

#### `ReturnRadiusMultiplier` — Float · default **4.0**

> ```
> Multiplies each activation source's own Activation Radius to set how far away every
> source must be before escaped props are allowed to return. The distance is measured
> from the owning zone's bounds, not from the individual prop. This keeps props from
> snapping back into place within plain sight just outside the activation radius, so
> values below 2 are rarely useful. Has no effect unless a Prop Definition has Return
> After Escape enabled.
> ```

⚠️ **This default is not measured.** 4.0 is a reasoned starting point — far enough that a returning prop is out of sight — but it has not been calibrated against a real track. With the default activation radius of 4000, it means every source must be 16 000 units (160 m) away from the zone's bounds.

**On a compact circuit that condition may never be met,** and props will simply never return. That is configuration, not a defect — see [Limitations & scope](limitations.md). If you want returns on a tight track, lower this and accept that props may come back within view.

### Validation

#### `bValidateOnBeginPlay` — Boolean · default **true**

Runs a startup check that answers the question *"why is nothing happening?"* without you having to open a single Blueprint. It reports both to screen and to the log.

Four checks, in order of how often each one turns out to be the cause:

| Check | Severity |
|---|---|
| No activation sources registered | 🔴 **Error** — by far the most common reason nothing works |
| No zones registered | 🔴 Error |
| Every registered source is disabled | 🟡 Warning |
| A zone has no HISM instances | 🟡 Warning if some zones are empty · 🔴 Error if all of them are |

The messages tell you what to do, not what is wrong. For example:

```
Prop Streaming System: no activation sources registered.
Add the BPAC_ActivationSource component to your vehicle or character
Blueprint. Props will never become physical without it.
```

⚠️ **The check runs about two seconds after level start, not immediately.** Zones and activation sources register themselves in their own `BeginPlay`, and there is no guaranteed order between actors — so a check at frame zero would report failures that are not real. If you are watching for validation output, wait for it.

Leave this on during development. Success is reported to the log only, so it does not put a message on screen every time you press Play.

### Debug

#### `bEnableDebug` — Boolean · default **false**

Creates the debug overlay and enables the system's informational logging.

🔴 **Turn this on as an override on the manager actor in your level, not in Class Defaults.** A value set in Class Defaults travels into every level and every project that uses the plugin. This is the single most common way a debug setting escapes into a shipped build.

→ [Debugging](debugging.md)

---

## Functions you will call

#### `ResetAllProps()`

Returns every prop on the level to its authored spawn point and clears all retired flags. One call.

This is what you call when restarting a race or a level: it is far cheaper than reloading the level, and it is the reason the system does not need save/load of prop state.

`ResetAllProps()` is marked **Call In Editor**, so you can also trigger it from the Details panel while the game is running — select the manager in the World Outliner and press the button. Useful while tuning.

#### `ValidateAllZones()`

A different check from the startup one, and the more useful of the two while tuning. Also **Call In Editor**, so you press it from the Details panel during play.

| Check | Report |
|---|---|
| No zones registered | 🔴 Red — either there are genuinely no zones, or you pressed this outside a running game |
| **`Peak Active` has reached `PoolSize`** | 🟡 Yellow — *"Pool size may be too small — peak demand reached full pool capacity"* |
| A zone has an empty instance list | 🟡 Yellow, naming the zone |
| Nothing found | 🟢 Green — *"All zones valid"* |

The second row is why this function matters: **it is the quickest way to find out whether your pool is big enough.** Play the level the way a player will, press the button, and if it stays green your pool survived the worst you threw at it.

---

## Sizing guide

The three numbers worth deriving rather than guessing, in the order you should set them:

| Step | What to do |
|---|---|
| **1. Activation radius** | Set it from your fastest source's speed, on the [activation source](activation-sources.md), not here. The system needs enough room to wake props before the source arrives. |
| **2. `InstanceCheckChunkSize`** | Use the formula above with the instance count of your **largest** zone. Aim for a full pass under half your time budget. |
| **3. `PoolSize`** | Run the level, read **Peak Active** from the debug overlay, set the pool comfortably above it. |

Do them in that order: the radius determines how long the scan has, the chunk size determines whether it gets there, and the pool only needs to be big enough for what actually ends up active.

---

## What the manager does not do

Worth knowing, because it tells you where to look for everything else.

| Not here | Where it lives |
|---|---|
| HISM components, instance records | [the zone](zones.md) |
| Mesh, physics, sound, lifecycle | [the Prop Definition](prop-definitions.md) |
| Activation radius | [the activation source](activation-sources.md) |
| Per-prop time limit (`Max Active Lifetime`) | [the Prop Definition](prop-definitions.md) |
| Gameplay reactions to prop events | [events](events.md) |
