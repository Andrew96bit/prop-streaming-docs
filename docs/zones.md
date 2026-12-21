# Prop Zones

`BP_PropZone` is a box in the level that owns a group of props. It is a **data container**, not a decision-maker: it stores what its props are and where they are, answers the manager's questions, and contains no activation logic of its own.

It is also the unit that makes the whole system cheap at scale. The manager asks one question per zone — *"is any activation source near this box?"* — before it looks at a single prop inside it.

---

## Setup

1. Drag `BP_PropZone` into your level.
2. Size its box over the area you want props in.
3. Place props inside it with the [editor tools](editor-tools.md) and bake.

HISM components are **not** added by hand. The zone creates one per prop type automatically when it builds, so a zone holding barrels and cones ends up with two HISM components and you never touch either.

---

## Sizing a zone

**Scale the actor in the viewport.** That is how you set a zone's volume.

It is safe to do: only the bounds inherit the zone's scale. The props inside, and the debug name text, are treated as *content* and keep their own scale — so a zone scaled to `(0.25, 1.5, 0.5)` gives you a differently-shaped box with undistorted barrels in it.

The bounds have collision disabled. The box is a region, not a physical object; nothing ever collides with it.

**Rotation is supported too.** A rotated zone's proximity and containment checks account for the rotation, so you can lay zones along a curving path without them reaching into places they do not cover.

> **Zones may overlap.** Nothing breaks: a prop belongs to whichever zone owns its record, not to whatever boxes happen to surround it. Overlapping is a normal way to cover an irregular area.

---

## How many zones, and how big

🔴 **This is the one zone decision with a performance consequence, and it is not about the box — it is about how many prop instances the zone holds.**

The activation check walks a window of `InstanceCheckChunkSize` records **per zone, per update**. So the instance count of your **largest** zone sets how long a full pass takes:

```
full pass = (instances in that zone / InstanceCheckChunkSize) × ActivationUpdateInterval
```

At the shipped defaults (chunk 50, interval 0.1) that is `instances ÷ 500` seconds, against a budget of roughly one second for a source moving at 150 km/h.

| Instances in a zone | Full pass | |
|---|---|---|
| 100 | 0.20 s | ✅ comfortable |
| 300 | 0.60 s | ✅ workable |
| 500 | 1.00 s | ⚠️ at the budget |

**Practical guidance:** keep a zone under roughly 300 instances at the default chunk size, or raise the chunk size to match. There is no penalty for having many zones — the per-zone cost is one proximity test — so splitting a dense area into several zones is cheap and gives the scan less to walk through each time.

What *does* cost something is a zone far larger than the area its props occupy: the proximity test then returns true while the source is still nowhere near anything, and the scan runs for nothing. Fit the box to the props.

→ [Prop Streaming Manager](manager.md) covers `InstanceCheckChunkSize` in full.

---

## Field reference

A zone has exactly **two** editable fields in its Details panel. Its volume comes from the actor's scale, and everything else is runtime state the system manages.

#### `ZoneName` — Name · category `Zone Info`

⚠️ **Cosmetic only.** It labels the zone in the debug overlay and nothing else. Validation messages and log output identify zones by their actor display name, not by this field, so renaming it will not change what you see in an error message.

#### `DebugZoneColor` — Linear Color · category `Debug`

The colour of this zone's debug outline. Per-zone on purpose: when several zones overlap, being able to tell them apart by colour is the only practical way to see which is which.

### Not editable, deliberately

| | Why |
|---|---|
| `SpawnData` | Your authored placement — the **source of truth** for what this zone contains. It can hold thousands of records; editing them by hand in the Details panel is not a workflow. It is written by the editor tools and read at level start. |
| `PropInstances` | The runtime records, rebuilt from `SpawnData` every time the level starts. Editing them would be editing a cache. |
| `HISMRegistry` | The map from prop type to HISM component, built automatically. |

---

## Rebuilding

Zones are rebuilt from the editor tool, with the **`Rebuild All Zones`** button. There is nothing to press on an individual zone.

| It does | It does not |
|---|---|
| Recreate the HISM components and their instances from `SpawnData` | Re-assign props to a different zone |
| Refresh the visual preview in the viewport | Re-bake spawn points you have moved |

🔴 **Moving or resizing a zone does not move its props into or out of it.** Prop ownership is recorded in `SpawnData` at bake time. If you reshape a zone and expect its contents to change, you need to re-place and re-bake — a rebuild only redraws what the zone already owns.

The [level validator](editor-tools.md) catches the common result of this: records that sit outside the zone that owns them.

---

## Props that leave their zone

A prop knocked **outside the bounds of the zone that owns it** is retired: the system cannot manage a prop whose owning zone no longer contains it, so it stays hidden rather than behaving unpredictably.

If its Prop Definition has `bReturnAfterEscape` enabled, it comes back to its spawn point instead — and the zone owns the clock that decides when:

🔴 **Each zone has one shared "quiet since" timestamp, not one per prop.** It restarts whenever an activation source comes near the zone, and whenever any prop escapes it. Every escaped prop in that zone measures its own `ReturnDelay` from that single clock.

So a zone that gets thoroughly wrecked — props flying out one after another — keeps pushing its own clock forward, and the whole batch returns later than any individual `ReturnDelay` suggests. This is the behaviour buyers most often report as a bug; it is not one.

→ [Prop Definitions](prop-definitions.md) for `ReturnDelay`, [Manager](manager.md) for `ReturnRadiusMultiplier`.

---

## Streaming

Zones are self-contained: bounds, records, HISM components and all. They can be streamed in and out by **World Partition** or **Level Streaming** without the system caring — a zone registers itself with the manager when it loads and is simply absent when it is not.

This is what makes the system usable on an open-world map rather than only on a closed circuit.

### A zone and its props must live in the same level

🔴 **A prop is only ever baked into a zone that lives in the same level it does.** A prop in a sub-level cannot be owned by a zone in the persistent level, or by a zone in a different sub-level, even when it sits squarely inside that zone's bounds.

This matters the moment you have two levels loaded at once — which in the editor is more often than you think. A level with its eye icon switched off in the **Levels** panel is still **loaded**; only `Remove Selected` actually unloads it. So a hidden sub-level's zones are just as visible to the editor tools as the ones you are looking at.

Without this rule, duplicating a sub-level produces two zones with the same name, the same transform and the same bounds, and a prop in one level can be baked into the other's zone — its placement record ends up in a level you never opened, and the prop actor is deleted from the level you did. That is silent data loss across a level boundary, and it is the reason the rule exists.

**What you do about it:** nothing, as long as a zone and the props it owns are authored in the same level. If `Bake: Zone` reports `Baked: 0` on a zone that visibly contains props, check which level each is in — that is almost always the answer.

---

## What to read next

- **[Editor tools](editor-tools.md)** — placing props into a zone, scatter, spline, bake, validate.
- **[Activation Sources](activation-sources.md)** — what wakes a zone's props up.
- **[Prop Streaming Manager](manager.md)** — the parameters that govern how zones are scanned.
