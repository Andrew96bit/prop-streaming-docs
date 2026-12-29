# Editor tools

Placing props is done with **two separate tools**, and knowing which is which saves a lot of hunting:

| | What it is | What it does |
|---|---|---|
| **Prop Placement Tool** | a **Scriptable Tool** — lives in the Scriptable Tools panel | places and edits props on the level: `Place`, `Select`, `Scatter`, `Spline` |
| **Prop Placement Panel** | an **Editor Utility Widget** — opened from the Content Browser | bakes, rebuilds, validates, cleans up |

Plus `BP_PropSpline`, which has its own settings in the normal Details panel.

---

## The two-phase workflow

Everything below makes sense once this does.

```
Working phase                      Baked phase
─────────────                      ───────────
BP_PropSpawnPoint actors  ──Bake──▶   SpawnData → HISM
place, move, delete freely            one component per type,
cheap, undoable                        no actors at all
         ▲                                   │
         └──────────── Extract ──────────────┘
```

While you are working, you move ordinary actors around with the normal gizmo. **The HISM is not touched at all.** When the layout is right, you bake: the actors are written into the zone's `SpawnData` and removed from the level.

The cost of rebuilding the HISM is paid **once per zone**, not on every click. That is the whole reason for the two phases — direct editing would rebuild a zone's HISM on every single action, which on a zone of a thousand props makes the tool unusable exactly where it is most needed.

> **The inverse of Bake is Extract, not Ctrl+Z.** Keep that in mind — see *Undo limitations* at the end.

---

## Part 1 — the Prop Placement Tool

A Scriptable Tool. Activate it from the Scriptable Tools panel; its settings appear in the tool's own properties panel.

![Scriptable Tools panel with Prop Placement Tool visible](images/tool-where.png)<!-- IMAGE SLOT: tool-where.png — Scriptable Tools panel with Prop Placement Tool visible -->

`Place`, `Select`, `Scatter` and `Spline` are **four modes of one tool**, switched with `Tool Mode` at the top of its settings — not four separate entries in the panel.

The settings are grouped, and the grouping tells you what applies where:

| Group | Applies to |
|---|---|
| **01 Mode** | `Tool Mode` — the switch between the four modes |
| **02 Prop** | what you are placing: `Prop Type`, `Rotation Mode`, `Scale Min` / `Scale Max`, `Random Seed` |
| **03 Placement Rules** | `Max Slope Angle`, `Min Distance` — **shared by every mode**, not just Scatter |
| **04 Scatter** | the Scatter mode only |
| **05 Limits** | safety caps: `Max Scatter Count`, `Max Attempts Per Prop` |
| **06 Spline** | `Auto Generate Spline` |
| **Debug** | `Draw Debug Trace` — draws the placement traces so you can see why a position was rejected |

⚠️ **`Max Slope Angle` and `Min Distance` live in `03 Placement Rules`, not in `04 Scatter`.** They apply to single clicks as well, which is the usual surprise: a `Min Distance` left over from a scatter pass will silently refuse your next hand-placed prop.

`Rotation Mode` sets how a placed prop is oriented — `AlignToSurfaceRandomYaw` is the default, which tilts the prop to the ground and spins it randomly so a row of identical meshes does not look stamped.

### Place

Click in the viewport to place one prop where you clicked.

A trace finds the surface, the prop is aligned to it, and `GroundOffset` from the Prop Definition lifts it so the mesh sits correctly rather than sinking in.

![Place mode: tool settings + preview under the cursor](images/tool-place.png)<!-- IMAGE SLOT: tool-place.png — Place mode: tool settings + preview under the cursor -->

### Select

Click props to select them, for moving, deleting, or extracting individual baked props back into editable actors.

![Select mode with props selected](images/tool-select.png)<!-- IMAGE SLOT: tool-select.png — Select mode with props selected -->

You can also **drag a placed prop** to move it — the trace and surface alignment run again at the new position, so a dragged prop lands correctly rather than keeping its old orientation.

### Scatter

Click inside a zone to fill it with props.

![Scatter settings + result in a rotated, elongated zone](images/tool-scatter.png)<!-- IMAGE SLOT: tool-scatter.png — Scatter settings + result in a rotated, elongated zone -->

The settings, by the group they live in:

| Setting | Group | What it does |
|---|---|---|
| `Scatter Count` | 04 Scatter | how many props to attempt |
| `Scatter Types` | 04 Scatter | an array of prop types, each with a `SpawnChance` — a weighted draw, so one pass can place 80% of one type and 20% of another |
| `Scatter Seed` / `Randomize Seed` | 04 Scatter | with `Randomize Seed` on, every click gives a new arrangement and **the seed used is written back into `Scatter Seed`** — so when you get an arrangement you like, turn randomising off and that exact layout is reproducible |
| `Keep Previous` | 04 Scatter | off by default: a second click **replaces** the previous scatter rather than adding to it. Turn it on to layer one type over another |
| `Scatter Edge Margin` | 04 Scatter | keeps props this far from the zone edges, in world units |
| `Min Distance` | 03 Placement Rules | minimum spacing between props |
| `Max Slope Angle` | 03 Placement Rules | rejects positions on ground steeper than this |
| `Max Scatter Count` | 05 Limits | a hard ceiling on `Scatter Count`, so a mistyped number cannot fill a zone with ten thousand actors |
| `Max Attempts Per Prop` | 05 Limits | how hard to try before giving up on a position. The total attempt budget is `Scatter Count × Max Attempts Per Prop` |

#### Scatter tells you what happened

```
Scatter: placed 43 of 50  seed 157902  attempts 500 / 500
         rejected: noHit 12 outside 3 slope 40 distance 389 blocked 56
```

The breakdown by reason is the point. "Placed 43 of 50" alone tells you something is wrong; `distance 389` tells you **`Min Distance` is too large for this zone**, and you know what to change without guessing.

⚠️ **Scatter slows down sharply as density rises, and there is no guaranteed uniform distribution.** It places random points and rejects the ones that fail, so the fuller a zone gets, the more attempts are wasted. That is why there is an attempt budget and an honest report rather than a silent partial result. If you need a lot of props packed tightly, scatter in several passes with `Keep Previous` on rather than asking for all of them at once.

> **A scatter result is a draft until you bake it.** Nothing has been written into the zone yet.

### Spline

Click to build a spline point by point.

![Spline mode + props along a curve](images/tool-spline.png)<!-- IMAGE SLOT: tool-spline.png — Spline mode + props along a curve -->

**The rule for where points go:** if a `BP_PropSpline` is selected, the point is added to it. If anything else is selected, or nothing, a new spline is created.

`Auto Generate Spline` (under `06 Spline`) regenerates the props after each point you add, so you see the result as you build. Turn it off for long splines where the regeneration becomes noticeable.

⚠️ **Ctrl+Z over a spline undoes every point from this editing session, not the last one.** This is a known limitation with a better alternative: right-click a spline point in the viewport → **Delete Spline Point**. More convenient than undo anyway, since you can remove a point from the middle.

---

## Part 2 — `BP_PropSpline`

Unlike the other modes, a spline is **persistent**: it stays on the level as an actor you keep editing, and regenerates its props on demand.

![BP_PropSpline Details panel](images/spline-details.png)<!-- IMAGE SLOT: spline-details.png — BP_PropSpline Details panel -->

Edit the spline points with the normal gizmo, set the parameters, then press **`GenerateProps`** — under `00 Actions`, in the actor's own Details panel.

Working loop: **create the spline → edit points and parameters → `GenerateProps` → bake.**

### 01 Prop — what to place

`Prop Type` for a single type, or `Spline Types` for a weighted mix along the same run — the same mechanism as Scatter's `Scatter Types`.

### 02 Distribution — how many and how far apart

| Setting | What it does |
|---|---|
| `Spacing` | distance between props along the spline, in world units |
| `Use Fixed Count` + `Fixed Count` | ignore `Spacing` and fit exactly this many props along the whole run, evenly. Use it when the count matters more than the gap |
| `Start Padding` / `End Padding` | leave this much empty at each end — for a fence that should stop short of a gateway |
| `Closed Loop` | joins the last point back to the first |
| `Skip Chance` | randomly omits this fraction of positions, so a run looks worn or incomplete rather than mechanical |

### 03 Offset — sideways placement

| Setting | What it does |
|---|---|
| `Lateral Offset` | shifts props sideways from the spline. A spline down the centre of a road with a lateral offset gives you one line of cones along the edge |
| `Mirror Sides` | places a second line on the opposite side — one spline, both edges |
| `Mirrored Side Yaw Offset` | default `180.0`, so the mirrored line faces back across. Correct for signs and barriers; set it to `0` for props that should keep the same facing on both sides |
| `Zig Zag` | alternates props between the two offsets instead of mirroring them, for a staggered run |

### 04 Rotation — which way props face

Six independent switches rather than one mode, because a single combined setting made the combinations unpredictable.

| Setting | What it does |
|---|---|
| `Follow Spline` | yaw comes from the spline direction; off means random yaw |
| `Snap to Ground` | drops each prop onto the surface below instead of leaving it at the spline's height |
| `Align to Surface` | tilts the prop to the ground normal |
| `Aim at Next Point` | each prop points at the next one rather than along its own tangent. **For segmented props** — fence sections, barriers — where tangent rotation leaves gaps at corners |
| `Invert Sides` | swaps which side the lateral offset goes to |
| `Yaw Offset` | a constant rotation added on top, for meshes whose forward axis is not where you would like it |

All the combinations are valid and each has a use: a fence follows the spline and aligns to the ground; scattered rocks do neither.

### 05 Scale

`Scale Min` / `Scale Max` give each prop a random scale in that range — leave them equal for uniform props. `Randomize Seed` and `Random Seed` work exactly as in Scatter: randomise while exploring, then fix the seed on the arrangement you want.

### 06 Rules

`Max Slope Angle` and `Min Distance` reject positions the same way they do in the placement tool. **`Max Spline Props`** (default `500`) is the safety cap: a long spline with small `Spacing` can otherwise ask for thousands of actors.

### 07 Copy — reuse another spline's shape

| Setting | What it does |
|---|---|
| `Source Spline Actor` | pick another spline actor in the level with the eyedropper |
| `Move to Source` | also move this spline to the source's position, rather than copying only the shape |
| `Copy Rotation` | also copy the source's rotation |

Then press **`CopyFromSpline`** under `00 Actions`.

⚠️ **The copy is one-off, not a live link.** Changing the source afterwards does not update this spline — press the button again. A live link would mean tracking changes to another actor, which is fragile for little gain.

⚠️ **Landscape Splines cannot be used as a source.** They are a different type entirely — a graph that can branch, owned by the landscape actor, with its data unreachable from Blueprint. Place a `BP_PropSpline` over the road instead; `Snap to Ground` will put every prop on the surface.

### Deleting a spline leaves its props behind

Deleting a `BP_PropSpline` does **not** delete the props it generated. They stay on the level as orphans.

This is not an oversight: the editor does not reliably fire destruction events, so automatic cleanup is not possible. Instead, orphans are **detected** — they are counted in the panel's Status block, and the **`Cleanup Orphaned Spline`** button removes them.

Orphaned means *tagged as spline-generated* **and** *having no valid parent*. Both conditions are required: without the tag, hand-placed and scattered props would be caught too; without the parent check, the props of living splines would be deleted.

---

## Part 3 — the Prop Placement Panel

The Editor Utility Widget. This is where baking, rebuilding, validating and cleanup live.

![The whole panel](images/widget-panel.png)<!-- IMAGE SLOT: widget-panel.png — the whole panel -->

### Baking

Baking is **one button with a mode**, not three buttons: pick the mode in the `Bake mode` dropdown, then press the red **`Bake`**.

| Mode | What it bakes |
|---|---|
| **`Selected`** | only the spawn point actors you have selected. The default, because it is the safest |
| **`Zone`** | the selected `BP_PropZone` and every prop that belongs to it. **The main working mode** |
| **`AllInLevel`** | every zone in one pass. Meant for a one-off migration of an existing level, not for daily use |

Zone ownership is decided by **containment depth**, not by the first zone found: a prop in the overlap of two zones goes to the zone it sits deepest inside. This is what keeps `Bake → Extract` reversible on overlapping zones.

The result is reported on the **`LOG:`** line at the bottom of the panel — `Baked: 1  Skipped: 0`. A non-zero `Skipped` means something was refused, and the three select buttons above will find it.

**What is not baked, and whose actor is therefore not deleted** — the principle is *never delete what could not be saved*:

- a spawn point outside every zone;
- a spawn point with no `PropDefinition` set;
- a damaged actor with no root component.

### Finding problems: the three select buttons

`Select UnBaked`, `Select Outside Zone` and `Select Orphaned Spline` each select the matching actors in the viewport, so you press one and the offending objects are already highlighted and ready to fix or delete.

### `Refresh`

Re-reads the level and updates the status lines. The panel refreshes itself after every operation it performs, so you need this only when you have changed something **outside** the panel — deleted actors by hand, or switched levels.

### Maintenance

Three buttons under a collapsible `Maintenance` heading, because you need them rarely but need them badly when you do.

| Button | What it does |
|---|---|
| **`Extract Zone To Actors`** | turns the selected zone's baked data back into editable spawn point actors. **This is the inverse of Bake** — not Ctrl+Z |
| **`Cleanup Broken Spawn Points`** | removes actors with no root component — the debris Ctrl+Z can leave behind |
| **`Cleanup Orphaned Spline`** | removes props whose spline has been deleted |

Individual props can also be extracted one at a time with `Select` mode in the placement tool.

### `Rebuild All Zones`

Rebuilds every zone's HISM from its `SpawnData`.

It is the cure for a zone whose visual representation has gone stale — most often after Ctrl+Z, or after you move, rotate or scale a zone and its props vanish. **The data is fine in all of those cases**; only the derived HISM is wrong, and this button regenerates it.

🔴 It does **not** re-assign props to zones or re-bake anything. Moving a zone does not move props into or out of it — ownership is recorded at bake time.

**It rebuilds every zone in every loaded level, not just the one you are working in.** That is deliberate — on a map split into sub-levels or using World Partition, one button should fix all of it. The log says how many levels were touched, so `Rebuilt zones: 18 across 2 levels` on a level you thought held nine is telling you a second level is loaded, not that something went wrong. Remember that a level hidden with the eye icon is still loaded.

⚠️ One consequence worth knowing: rebuilding a zone **marks its level as modified**. Pressing this button while two levels are loaded will offer to save both, including the one you never touched.

## The Status block

Three lines, each answering a different question.

![Status block reporting problems](images/widget-status-error.png)<!-- IMAGE SLOT: widget-status-error.png — Status block reporting problems -->
![Status block all clear](images/widget-status-ok.png)<!-- IMAGE SLOT: widget-status-ok.png — Status block all clear -->

| Line | Answers | Updates |
|---|---|---|
| **`SETUP:`** | can this level work at all? | continuously |
| **`VALIDATE:`** | is the baked data itself correct? | when you press `Validate Level Setup` |
| **header** | is everything baked? | continuously |

### The header — four counters

```
UN-BAKED: 1   OUTSIDE ZONE: 0   ORPHANED SPLINE: 0   BROKEN: 0
BP_PropZone5 -> 1
```

Green **`All spawn points baked`** when all four are zero. When they are not, the line underneath breaks the count down **per zone**, so you know where to look without hunting through the Outliner.

🔴 **This exists because an unbaked spawn point is invisible trouble.** It is not part of any zone, so no prop ever streams there — but its preview mesh is still on the level with collision, and you collide with something you cannot see. The counters catch it before you do.

### `SETUP:` — can the level work

Counts the actors on the level: is there exactly one manager, are there zones, do they contain anything, what is the pool size. This is the line that answers *"why does nothing happen when I press Play?"* **before** you press Play — for example `SETUP: No Prop Streaming Manager in level`.

### `VALIDATE:` — is the baked data correct

Runs on demand, because it is a heavier check. It reports four kinds of problem:

| Reported | What it means |
|---|---|
| **Missing Prop Definition** | a baked record has no Data Asset, so that prop will never appear |
| **Stored in the wrong zone** | the record sits in a zone that does not geometrically contain it — happens after zones are moved |
| **Outside every Prop Zone** | the record is inside no zone at all |
| **Manager must be in the persistent level** | 🔴 `BP_PropStreamingManager` was placed in a streaming sub-level. Anything that starts before that sub-level loads will never register with it → [Limitations](limitations.md) |

Per-record detail goes to the Output Log under `[PropStreaming Validate]`; the panel shows the summary.

🟢 **The log also carries one line that is information rather than a problem:** the size of your largest zone, in Unreal units. If you use World Partition, compare it against `Cell Size` in World Settings — a zone whose box spans several cells stops unloading at all. → [Zones](zones.md)

### The status icons

Each of the two lines has its own indicator: **green** when fine, **red** when not, **grey** for `VALIDATE:` before you have run the check.

The circle is binary on purpose — it answers *good / not good*. Severity lives in the message text, not in the colour.

---

## Undo limitations

> **Undo limitations**
>
> **Ctrl+Z over a spline** undoes every point added in the current editing session, not the last one. To remove a single point, right-click it in the viewport and choose **Delete Spline Point**.
>
> **Ctrl+Z after Bake or Extract** restores the zones' visual representation incorrectly. Press **Rebuild All Zones** afterwards.
>
> **The same happens when you simply move, rotate or scale a zone** — its props disappear from view. The data is intact; press **Rebuild All Zones**.
>
> **The inverse operation for Bake is Extract, not Undo.** If you do press Ctrl+Z over a Bake, you will additionally need **Cleanup Broken Spawn Points**.
>
> **Ctrl+Z after Cleanup Orphaned Spline** brings the props back as damaged. Run **Cleanup Broken Spawn Points** after it.

**Why all of these look alike:** a transaction records the state of an *actor*, while the data that matters lives in separate component objects. Undo restores the actor and the components no longer match.

✅ **What is never at risk in any of these cases is `SpawnData`** — your authored placement. Everything above is a derived representation that one button regenerates. That is the reason the system is built around a single source of truth rather than around undo.

---

## Common problems

| Symptom | Cause | Fix |
|---|---|---|
| An invisible obstacle on the level | an unbaked spawn point — its preview mesh keeps collision | check the header counters, press `Select UnBaked`, bake |
| A zone's props vanished after moving the zone | stale HISM | `Rebuild All Zones` |
| Props left behind after deleting a spline | orphans, by design | `Cleanup Orphaned Spline` |
| Scatter places far fewer props than asked | see the rejection breakdown in its report | usually `Min Distance` or `Max Slope` |
| A prop sinks into the ground when placed | the mesh pivot is not at its base | set `Ground Offset` on that Prop Definition |
| Nothing happens when you press Play | read the `SETUP:` line | usually a missing activation source |

---

## What to read next

- **[Prop Zones](zones.md)** — what you are placing props into.
- **[Adding prop types](extending.md)** — the full path from mesh to placed props.
- **[Debugging](debugging.md)** — the runtime side of the same questions.
