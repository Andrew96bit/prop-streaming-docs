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

🟢 **How many instances a zone holds does not affect how quickly its props wake up.** Every prop in range is found on every check, whether the zone holds fifty or five thousand. A prop entering range waits at most one `ActivationUpdateInterval` — 0.1 s at the default — and that number does not move with zone size.

So there is no instance budget to calculate and nothing to split a zone for. Shape zones around how you want to author the level, not around the system.

**What does still cost something** is a zone far larger than the area its props occupy. Each zone gets one cheap proximity test per source per update; an oversized box returns true while the source is still nowhere near anything, and the zone is examined for nothing. Fit the box to the props.

Many small zones cost very little in this system — one proximity test each — but they are not free in the engine: each zone that holds a given prop type gets its own HISM component, and more components mean more draw calls. Measured on an identical layout, splitting 27 components into 75 produced **no measurable difference** in draw calls; whether it ever does at larger counts was not resolved.

🟢 **So shape zones around the level, not around a number.** Keep them fitted to the props they hold, do not split a zone just to make it smaller, and do not merge two distant clusters just to have fewer.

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

### A zone should not straddle a streaming boundary

The rule above is enforced by the bake. This one is not, and it is the one that bites.

```
A zone and its props belong to one streaming unit,
and they should sit where that unit sits.
```

| Your setup | What that means |
|---|---|
| **Level Streaming** | zone and props in the same sub-level, **and** geographically within the area that sub-level covers |
| **World Partition** | the zone's box fits inside one grid cell — compare it against `Cell Size` in World Settings |
| **No streaming** | nothing to worry about; make zones whatever size suits the level |

**Why, for level streaming.** An actor belongs to one level and a HISM component belongs to an actor. Every instance in a zone loads and unloads with the sub-level holding the **zone actor**, no matter where in the world those instances stand. The pivot has nothing to do with it.

So a zone in sub-level A whose props stand over sub-level B's area will keep rendering while A is loaded and the player is in B — and will **vanish around the player** the moment A unloads.

🔴 The bake cannot catch this one. If you make sub-level A current, fly the camera over B's area and place props there, both the zone and the props are in A, the bake is happy, and the problem only appears at runtime.

**Why, for World Partition.** Every spatially loaded actor is assigned to **one** cell, chosen from its bounds. Epic's own World Building Guide warns that large actor bounds "can lead to content being promoted up to persistent which defies the automatic streaming purpose" — a zone stretched across several cells stops unloading at all, and holds every one of its props in memory for the whole session.

🟢 **This is what the engine does for foliage**, which hit the same problem first: one `InstancedFoliageActor` per grid cell, split automatically as you paint. This system does not split zones for you, so the rule is yours to follow — and it is a rule about where you draw the box, nothing more.

⚠️ There is a second reason not to put everything in one giant sub-level: **unloading it costs a frame** proportional to how many instances it holds. See [Limitations](limitations.md).

---

## What to read next

- **[Editor tools](editor-tools.md)** — placing props into a zone, scatter, spline, bake, validate.
- **[Activation Sources](activation-sources.md)** — what wakes a zone's props up.
- **[Prop Streaming Manager](manager.md)** — the parameters that govern how zones are scanned.
