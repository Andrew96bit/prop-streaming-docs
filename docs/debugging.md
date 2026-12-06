# Debugging

Seven diagnostic tools ship with the system. All of them are behind **one switch**.

---

## The switch

```
BP_PropStreamingManager → bEnableDebug
```

Boolean, default `false`, Instance Editable, category `Debug`.

One global switch rather than seven separate ones is deliberate: somebody turning debugging on for the first time wants to *see what is going on*, not work out which of seven flags shows the thing they are missing.

🔴 **Set it as an override on the manager actor in your level, not in Class Defaults.** A value set in Class Defaults travels into every level and every project. This is the usual way a debug setting escapes into a shipped build.

> The one thing that is not behind this switch is `DebugZoneColor` on a zone — that is a colour, not an on/off, and it only means anything while debugging is already on.

---

## Runtime statistics overlay

A compact translucent panel in the top-left corner, updated continuously while the game runs.

![The runtime statistics overlay](images/debug-overlay.png)

| Row | What it tells you |
|---|---|
| **Zones** | How many zones registered themselves. A zero here when you have zones on the level means they are not registering — check that the manager exists. |
| **Sources** | How many activation sources registered. **A zero here is the most common reason "nothing works".** |
| **Active / Pool Size** | Props physically active right now, against the pool's capacity |
| **Free Pool** | Slots still available |
| **Peak Active** | The highest the active count has reached this session |
| **HISM Instances** | Total dormant instances across all zones |
| **HISM Components** | Total HISM components — one per prop type per zone |

### The pair that matters: `Peak Active` against `Pool Size`

This is the direct answer to *"is my pool big enough?"*, and it is the reason to turn the overlay on at all.

Play the level the way a player will — including the worst case, several sources arriving at one dense cluster — then compare. In the screenshot above, 21 peak against a pool of 100 means there is a lot of headroom. If `Peak Active` reaches `Pool Size`, props were failing to activate; raise the pool.

> `HISM Components` is worth a glance too: it should equal the number of distinct prop types summed across your zones. A number far higher than you expected usually means prop types are spread across more zones than you intended.

---

## Zone bounds and names

Zones are `Box Component`s with collision disabled, so without this they are invisible in play. Each zone draws its own outline in its own `DebugZoneColor`, with its `ZoneName` rendered above it.

![Two zones with outlines and name labels](images/debug-zones.png)

This is what per-zone colour is for: when zones overlap — which is a normal way to cover an irregular area — colour is the only practical way to tell which box is which.

**The colour can be changed during play.** The timer re-reads `DebugZoneColor` each cycle, so you can recolour a zone in the Details panel while the game is running and see the change immediately.

> **Known compromise:** the name text does not turn to face the camera. Viewed from behind or from directly above it will be mirrored or edge-on. Making it face the camera would mean per-frame work for a debug label, which is not a trade worth making.

---

## Activation radius and active props

Two tools that are usually looked at together, and they appear together in this shot:

![Activation radius sphere with active props boxed](images/debug-radius.png)

**The blue sphere** is the activation source's `ActivationRadius`, drawn in the world. It turns a number in the Details panel into something you can actually judge: does the radius reach the next cluster early enough, and does it cover the props a player might knock something into?

**The green boxes** are props that are **physically active right now** — out of the pool, with Chaos simulating. Dormant props are not boxed.

Two states rather than four is deliberate. The question this tool answers is *"which props are costing me a pool slot?"*, and for that, active-or-not is the whole answer. Colouring all four states would mean reading a legend to answer a yes/no question.

---

## The startup check

With `bValidateOnBeginPlay` on — it is on by default — the system checks its own configuration about two seconds after level start and reports problems both on screen and to the log.

![Validation error on screen at level start](images/debug-log-error.png)

The messages are written to say **what to do**, not what is wrong:

```
Prop Streaming System: no activation sources registered.
Add the BPAC_ActivationSource component to your vehicle or character
Blueprint. Props will never become physical without it.
```

Four checks run, in roughly the order they turn out to be the cause:

| Check | Severity |
|---|---|
| No activation sources registered | 🔴 Error — by far the most common |
| No zones registered | 🔴 Error |
| Every registered source is disabled | 🟡 Warning |
| A zone has no HISM instances | 🟡 Warning if some zones are empty · 🔴 Error if all are |

⚠️ **The check runs about two seconds in, not at frame zero.** Zones and sources register in their own `BeginPlay`, and there is no guaranteed order between actors, so an immediate check would report failures that are not real.

Success is logged but not shown on screen, so this does not put a message in front of you every time you press Play.

---

## On-demand tools

All of these are **Call In Editor**: select the actor in the World Outliner during play and press the button in its Details panel.

### `ValidateAllZones()` — on the manager

A different check from the startup one, and the more useful of the two while tuning.

| Check | Report |
|---|---|
| No zones registered | 🔴 Red — either there are none, or you pressed this on an editor-preview copy of the manager rather than the running one |
| **`Peak Active` has reached `Pool Size`** | 🟡 Yellow — *"Pool size may be too small — peak demand reached full pool capacity"* |
| A zone has an empty instance list | 🟡 Yellow, naming the zone |
| Nothing found | 🟢 Green — *"All zones valid"* |

The middle row makes this the quickest way to answer the pool question without watching the overlay: play, press, and if it stays green your pool survived.

### `ResetAllProps()` — on the manager

Returns everything to its authored state: active props are taken back, the pool is restored, every zone is reset.

Its main job is restarting a race or a level, but as a debug tool it lets you **repeat the same test scenario over and over without restarting play** — which is what you want when tuning radius, chunk size or pool size.

⚠️ On a level with thousands of disturbed props this takes on the order of 1–2 seconds. Fine between runs, not something to call mid-action.

### `PrintRuntimeStatistics()` — on the manager

A one-off text snapshot of the same statistics the overlay shows, written to the Output Log. Useful when you want a figure you can copy, paste or diff, rather than a number on screen.

### `DebugCountInstances()` — on a zone

Prints the real number of HISM components and instances in that specific zone. The tool to reach for when the overlay's totals do not match what you expect and you need to know which zone is responsible.

### `DebugTestGetHISM()` — on a zone

Checks that the zone resolves each of its prop types to the right HISM component. A narrow tool, useful when a prop type is visibly not rendering.

---

## Filtering the log

Everything the system writes to the Output Log contains the word **`PropStreaming`**, so one filter finds all of it. Errors additionally carry the prefix `PropStreaming ERROR:`.

---

## What debug costs when it is off

The overlay is a real UMG widget, and it is **never created** while `bEnableDebug` is false. Everything else collapses to a flag check:

| Class | Cost with `bEnableDebug = false` |
|---|---|
| `BP_PropStreamingManager` | one Boolean comparison every 0.5 s |
| `BP_PropZone` | one `Is Valid` + one Boolean comparison every 0.5 s, per zone |
| `BP_PhysicalProp` | **zero** — the timer never starts |
| `BPAC_ActivationSource` | one `Is Valid` + one Boolean comparison every 0.1 s, per source |

In a **Shipping** build the question is moot: `Draw Debug *` and `Print String` nodes are stripped by the engine automatically.

---

## Troubleshooting

| Symptom | Look at |
|---|---|
| Nothing reacts at all | **Sources: 0** in the overlay, or the startup error. You are missing `BPAC_ActivationSource` |
| Props pop in visibly late | `InstanceCheckChunkSize` — it fails silently with no warning → [Performance](performance.md) |
| Some props in a cluster never react | `Peak Active` against `Pool Size`, or press `ValidateAllZones()` |
| A zone shows no props | `DebugCountInstances()` on that zone; most likely it was never baked → [Editor tools](editor-tools.md) |
| An invisible obstacle on the level | an unbaked spawn point — its preview mesh keeps collision. Run the level validator |
| Props act like walls when hit | `ActivationRadius` is too small to cover them → [Activation Sources](activation-sources.md) |
| Escaped props never come home | `ReturnRadiusMultiplier`, or the level is too compact → [Limitations](limitations.md) |

---

## Adding your own debug tool

If you extend the system, a new diagnostic should meet the same three conditions the built-in ones do:

1. driven by the same `bEnableDebug`, not its own flag;
2. living in the class it concerns — a zone draws zones, a prop draws itself — not in the manager;
3. on a timer, never on Event Tick.

A tool that fails one of these usually duplicates something that already exists.
