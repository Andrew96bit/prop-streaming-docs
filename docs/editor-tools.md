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

`Place`, `Select`, `Scatter` and `Spline` are **four modes of one tool**, switched in its settings — not four separate entries in the panel.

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

The settings worth knowing:

| Setting | What it does |
|---|---|
| `Count` | how many props to attempt |
| `Scatter Types` | which prop types, each with a `SpawnChance` — a weighted draw, so you can scatter 80% barrels and 20% cones in one pass |
| `Seed` / `Randomize Seed` | `Randomize Seed` on means every click gives a new arrangement, and **the seed used is written back into the field** — so when you get an arrangement you like, turn randomising off and that exact layout is reproducible |
| `Keep Previous` | off by default: a second click **replaces** the previous scatter rather than adding to it. Turn it on to layer — scatter barrels, then cones on top |
| `Edge Margin` | keeps props this far from the zone edges, in world units |
| `Min Distance` | minimum spacing between props |
| `Max Slope` | rejects positions on steep ground |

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

`Auto Generate` regenerates the props after each point you add, so you see the result as you build. Turn it off for long splines where the regeneration becomes noticeable.

⚠️ **Ctrl+Z over a spline undoes every point from this editing session, not the last one.** This is a known limitation with a better alternative: right-click a spline point in the viewport → **Delete Spline Point**. More convenient than undo anyway, since you can remove a point from the middle.

---

## Part 2 — `BP_PropSpline`

Unlike the other modes, a spline is **persistent**: it stays on the level as an actor you keep editing, and regenerates its props on demand.

![BP_PropSpline Details panel](images/spline-details.png)<!-- IMAGE SLOT: spline-details.png — BP_PropSpline Details panel -->

Edit the spline points with the normal gizmo, set the distribution parameters, then press **`Generate Props`** — the button lives in the actor's own Details panel, under `00 Actions`.

Working loop: **create the spline → edit points and parameters → `Generate Props` → `Bake Zone`.**

### Orientation

Two independent switches rather than one mode, because a single combined setting made the combinations unpredictable:

| Switch | Effect |
|---|---|
| `Follow Spline` | yaw comes from the spline direction; off means random yaw |
| `Align To Surface` | tilt follows the ground normal |

All four combinations are valid and each is useful: a fence follows the spline and aligns to the ground; scattered rocks do neither.

`Aim At Next Point` is for segmented props — fence sections, barriers — where each piece must point at the next one rather than along its own tangent, so the run joins up instead of leaving gaps at corners.

### Deleting a spline leaves its props behind

Deleting a `BP_PropSpline` does **not** delete the props it generated. They stay on the level as orphans.

This is not an oversight: the editor does not reliably fire destruction events, so automatic cleanup is not possible. Instead, orphans are **detected** — they are counted in the panel's Status block, and the **`Cleanup Orphaned Spline Props`** button removes them.

Orphaned means *tagged as spline-generated* **and** *having no valid parent*. Both conditions are required: without the tag, hand-placed and scattered props would be caught too; without the parent check, the props of living splines would be deleted.

---

## Part 3 — the Prop Placement Panel

The Editor Utility Widget. This is where baking, rebuilding, validating and cleanup live.

![The whole panel](images/widget-panel.png)<!-- IMAGE SLOT: widget-panel.png — the whole panel -->

### Baking

| Button | What it does |
|---|---|
| **`Bake Zone`** | The main workflow. Takes the selected zone, finds every spawn point that belongs to it, writes them into its `SpawnData` and deletes the actors. |
| **`Bake Selected Spawn Points`** | Only the actors you have selected. |
| **`Bake All In Level`** | Runs `Bake Zone` over every zone. Meant for a one-off migration of an existing level, not for daily use. |

**What is not baked, and whose actor is therefore not deleted** — the principle is *never delete what could not be saved*:

- a spawn point outside every zone;
- a spawn point with no `PropDefinition` set;
- a damaged actor with no root component.

### `Extract` — the inverse of Bake

Turns baked data back into editable spawn point actors, so you can adjust a zone that has already been baked. Available for a whole zone, or for individual props using `Select` mode in the placement tool.

### `Rebuild All Zones`

Rebuilds every zone's HISM from its `SpawnData`.

It is the cure for a zone whose visual representation has gone stale — most often after Ctrl+Z, or after you move, rotate or scale a zone and its props vanish. **The data is fine in all of those cases**; only the derived HISM is wrong, and this button regenerates it.

🔴 It does **not** re-assign props to zones or re-bake anything. Moving a zone does not move props into or out of it — ownership is recorded at bake time.

### Cleanup

| Button | What it removes |
|---|---|
| `Cleanup Broken Spawn Points` | actors with no root component — the debris Ctrl+Z can leave behind |
| `Cleanup Orphaned Spline Props` | props whose spline has been deleted |

---

## The Status block

Three lines, each answering a different question.

![Status block reporting problems](images/widget-status-error.png)<!-- IMAGE SLOT: widget-status-error.png — Status block reporting problems -->
![Status block all clear](images/widget-status-ok.png)<!-- IMAGE SLOT: widget-status-ok.png — Status block all clear -->

| Line | Answers | Updates |
|---|---|---|
| **header** | is everything baked? | continuously |
| **`SETUP:`** | can this level work at all? | continuously |
| **`VALIDATE:`** | is the baked data itself correct? | when you press `Validate Level Setup` |

### The header — four counters

`UN-BAKED` · `OUTSIDE ZONE` · `ORPHANED SPLINE` · `BROKEN`

Green **`All spawn points baked`** when all four are zero.

🔴 **This exists because an unbaked spawn point is invisible trouble.** It is not part of any zone, so no prop ever streams there — but its preview mesh is still on the level with collision, and you drive into something you cannot see. The counters catch it before you do.

`Select Un-Baked` and `Select Orphaned` select the problem actors in the viewport, so you press the button and the offending objects are already highlighted.

### `SETUP:` — can the level work

Counts the actors on the level: is there exactly one manager, are there zones, do they contain anything, what is the pool size. This is the line that answers *"why does nothing happen when I press Play?"* before you press Play.

### `VALIDATE:` — is the baked data correct

Runs on demand, because it is a heavier check. It looks for records with no Prop Definition, and records stored in a zone that does not geometrically contain them — the kind of thing that happens after zones are moved around.

Per-record detail goes to the Output Log under `[PropStreaming Validate]`; the panel shows the summary.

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
> **Ctrl+Z after Cleanup Orphaned Spline Props** brings the props back as damaged. Run **Cleanup Broken Spawn Points** after it.

**Why all of these look alike:** a transaction records the state of an *actor*, while the data that matters lives in separate component objects. Undo restores the actor and the components no longer match.

✅ **What is never at risk in any of these cases is `SpawnData`** — your authored placement. Everything above is a derived representation that one button regenerates. That is the reason the system is built around a single source of truth rather than around undo.

---

## Common problems

| Symptom | Cause | Fix |
|---|---|---|
| An invisible obstacle on the level | an unbaked spawn point — its preview mesh keeps collision | check the header counters, `Select Un-Baked`, bake |
| A zone's props vanished after moving the zone | stale HISM | `Rebuild All Zones` |
| Props left behind after deleting a spline | orphans, by design | `Cleanup Orphaned Spline Props` |
| Scatter places far fewer props than asked | see the rejection breakdown in its report | usually `Min Distance` or `Max Slope` |
| A prop sinks into the ground when placed | the mesh pivot is not at its base | set `Ground Offset` on that Prop Definition |
| Nothing happens when you press Play | read the `SETUP:` line | usually a missing activation source |

---

## What to read next

- **[Prop Zones](zones.md)** — what you are placing props into.
- **[Adding prop types](extending.md)** — the full path from mesh to placed props.
- **[Debugging](debugging.md)** — the runtime side of the same questions.
