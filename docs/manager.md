# Prop Streaming Manager

`BP_PropStreamingManager` is the orchestrator. **One per level**, placed anywhere — it has no visual representation and its transform does not matter.

It owns the pool, the registry of currently-active props, and the three periodic checks. It does **not** own HISM components, meshes, physics or audio; those belong to the zones and to the props. That separation is deliberate, and it is why the manager stays small.

---

## Setup

1. Drag `BP_PropStreamingManager` into your **persistent** level. Once.
2. That is it.

Zones and activation sources register themselves at level start. There is no list to maintain and nothing to wire up.

🔴 **The persistent level matters if you use streaming.** Put the manager in a streaming sub-level and anything that starts before that sub-level loads — a pawn spawned by your GameMode, for instance — will look for the manager, not find it, and never register. The log says `no activation sources registered` even though the component is plainly on your vehicle. The manager also owns the pool, so unloading its sub-level takes the pool away from props still active in the world.

With the manager in the persistent level there is no ordering problem in either direction. Zones and sources may live in sub-levels freely; they register when their level loads, and unregister when it unloads.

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

Lower it for faster response at higher CPU cost; raise it if the activation check shows up in your profile.

Every prop in range is examined on **every** check — there is no window to walk and nothing to size. The interval is therefore the only thing standing between a prop entering range and waking up: at the default, at most 0.1 s.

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

⚠️ **This default is not measured.** 4.0 is a reasoned starting point — far enough that a returning prop is out of sight — but it has not been calibrated against a real level. With the default activation radius of 4000, it means every source must be 16 000 units (160 m) away from the zone's bounds.

**On a compact circuit that condition may never be met,** and props will simply never return. That is configuration, not a defect — see [Limitations & scope](limitations.md). If you want returns on a compact level, lower this and accept that props may come back within view.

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

This is what you call when restarting a level: it is far cheaper than reloading the level, and it is the reason the system does not need save/load of prop state.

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

The two numbers worth deriving rather than guessing, in the order you should set them:

| Step | What to do |
|---|---|
| **1. Activation radius** | Set it from your fastest source's speed, on the [activation source](activation-sources.md), not here. The system needs enough room to wake props before the source arrives. |
| **2. `PoolSize`** | Run the level, read **Peak Active** from the debug overlay, set the pool comfortably above it. |

Do them in that order: the radius decides how many props end up active at once, and the pool only needs to be big enough for that number.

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
