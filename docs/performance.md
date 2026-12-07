# Performance & tuning

Two things on this page: what was measured, and what to turn when something is slow.

The measurements come with their caveats attached. If a number here cannot be defended, it says so.

---

## The shape of the trade

Take 4500 props and leave them as plain non-interactive decoration. Now make them all physically interactive with this system.

| | |
|---|---|
| **Two of three measured scenarios** | the interactive version is **cheaper** than the dead one |
| **The third** — actively driving through a cluster, props waking up, Chaos bodies existing | costs **under 5% more** |
| Doing the same thing the naive way | **1.3× to 2.6×** more frame time and **8× the draw calls** |

That is the whole product argument. The rest of this page is the evidence and the fine print.

---

## The stress test

**4500 props — 5.6× the scale the architecture was designed for.** Nine zones of 500 instances each, all generated from the same `SpawnData`, so the three modes have byte-identical geometry.

| | |
|---|---|
| Build | Packaged **Development** |
| CPU | AMD Ryzen 5 1600X (2017, 6C/12T) |
| GPU | NVIDIA GeForce GTX 1660 Ti |
| RAM | 32 GB |
| Resolution | 1920 × 1080 |
| Structure | three sub-levels, one per mode |

> **Measured on a stone-age machine, on purpose.** A system whose job is to give back performance you do not have is honestly measured where there is not much of it. See *How hardware changes these numbers* below for what that does and does not imply.

### The three modes

| Mode | What it is | Interactive |
|---|---|---|
| **A** | `StaticMeshActor`, `Static` mobility, no physics | ❌ |
| **B** | `StaticMeshActor`, `Movable`, Chaos physics on everything | ✅ |
| **C** | **Prop Streaming System** | ✅ |

**Mode A is not a competitor.** It is the cost floor — what this scene looks like if you give up interactivity entirely. Mode B is the naive road to interactivity, and it is what most projects end up with.

---

## C against the non-interactive floor

The comparison that matters, and it is not uniform — it depends on what is happening.

| Scenario | A — no interactivity | **C — full interactivity** | |
|---|---|---|---|
| All 4500 props in frame, camera still | 7.43 ms | **6.20 ms** | C is **cheaper** |
| Level start — the load spike | 35.87 ms | **17.98 ms** | C is **2.0× cheaper** |
| Moving through a dense cluster | 7.61 ms | 8.02 ms | C costs **under 5% more** |

The first two are cheaper because 4500 HISM instances batch far better than 4500 separate static actors, and because nothing settles onto the ground at load time. The third is the only moment the system is doing real work — props activating, Chaos bodies existing, transforms being written back — and that costs a few percent.

## C against the naive way

| Metric | A | B | **C** | C vs B |
|---|---|---|---|---|
| Frame — static overview | 7.43 ms | 10.42 ms | **6.20 ms** | 1.7× |
| FPS — static overview | 135 | 96.8 | **162** | 1.7× |
| Draw calls | 981 | 4951 | **619** | **8.0×** |
| Frame — level start | 35.87 ms | 47.55 ms | **17.98 ms** | 2.6× |
| Game thread — level start | 28.14 ms | 46.93 ms | **12.48 ms** | 3.8× |
| Frame — through a cluster | 7.61 ms | 10.48 ms | **8.02 ms** | 1.3× |

In mode B, 4500 Chaos bodies settle onto the ground at once at level start. In mode C nothing happens at all — the props are still HISM instances.

## Deterministic counters

These are identical in every run **by construction**, so they carry no measurement noise at all.

| Metric | A | B | **C** |
|---|---|---|---|
| Primitive memory | 16.98 MB | 16.98 MB | **0.22 MB** |
| Processed primitives | 4730 | 4730 | **277** |
| Occlusion queries | 480 | 4440 | **50** |
| `StaticMeshActor` count | 4500 | 4500 | **0** |

🔴 **These are not a speed multiplier, and this page does not present them as one.** Occlusion queries improve 89× while the frame improves 1.7×, because visibility queries were not the bottleneck. The counters explain **why** the frame is cheaper; the frame numbers say **how much**. Multiplying one by the other would be dishonest.

---

## Why mode B cannot be "tuned better"

The important finding of the whole test, and the reason 619 is a statement about architecture rather than about settings.

Modes A and B have identical geometry — same meshes, same transforms, generated from the same data. **The only difference is physics.**

`Static` mobility lets the engine batch identical meshes into shared draw calls. Physics requires `Movable`. And a primitive whose transform can change every frame **breaks auto-instancing**.

So 4951 draw calls is not a mistake in how mode B was built. It is the unavoidable price of 4500 interactive props done the naive way, **no matter how skilled the developer**. There is no setting that recovers it, because the cause is the mobility that physics requires.

---

## How hardware changes these numbers

The measurements come from a 2017 CPU. The tempting conclusion — "it will be even better on modern hardware" — is **wrong** for the part that matters, so here is the honest breakdown.

The numbers fall into three groups:

**They do not react to hardware at all.** Draw calls, primitive memory, processed primitives, occlusion queries, actor count. 4951 draw calls is 4951 on any CPU. The 8×, 77×, 17× and 89× gaps are **properties of the architecture, not of the test machine.**

**They react, and C's advantage shrinks.** The level-start spike and mode B's game-thread time are game-thread work. A faster processor absorbs part of it, the bottleneck moves to the GPU, and the 3.8× gap narrows.

**They react, and C's advantage grows.** Weak CPUs — mobile, VR, Switch, laptops. There the game thread is the bottleneck all the time, and the difference between 4500 Chaos bodies and a pool of 50 is **larger** than measured here.

> The advantage is largest exactly where there is least performance to spare. Weak hardware is not an excuse for these figures — it is the scenario the system is built for.

---

## Caveats — the fine print, up front

⚠️ **One run per scenario, not three.** The measurement plan called for three. The deterministic counters are unaffected — they are identical by construction. **The timings are affected:** the spread between runs is unknown, so **any difference smaller than roughly 10% is not formally proven.** That applies first of all to mode C's overhead in the third scenario, which is why this page says "under 5%" rather than naming a figure.

⚠️ **Draw calls from `stat unit` are an instantaneous snapshot.** The noise in that counter has been measured separately: 810 versus 688 on *identical* geometry. So the 981 ↔ 4951 ↔ 619 spread is defensible — it is two orders of magnitude above the noise — but **any difference of one or two hundred draw calls is not.**

⚠️ **Absolute milliseconds are conservative** because of the 2017 CPU. That does not make the *advantage* bigger on newer hardware — see the section above.

---

## Scaling to many activation sources

A separate measurement pass, at a deliberately extreme configuration: **4500 props, ten activation sources**, `PoolSize 400`, `Peak Active 350`, `InstanceCheckChunkSize 200`. All figures from the **worst frame** of an Unreal Insights trace, not an average — the subject of the measurement is the spike.

![Unreal Insights trace worst case scenario](images/performance-unreal-insights.png)<!-- IMAGE SLOT: performance-unreal-insights.png — Unreal Insights trace worst case scenario -->

After an optimisation pass on the activation check, the worst-frame cost of one activation update at that scale is **8.7 ms**, down from 33.4 ms (−74%).

🔴 **And here is the part that should change how you tune:**

```
UpdateActivation (worst frame)      8.7 ms
  ├── scanning instances            2.8 ms
  └── actually activating props    ~5.6 ms
```

**Roughly two thirds of the cost is activations, not scanning.** Once the scan was optimised, it stopped being the dominant term. The practical consequence: tuning `InstanceCheckChunkSize` further has diminishing returns, while **how many props end up active** — which is governed by the activation radius and the per-source budget — is where the remaining cost lives.

Note also that this update runs on a timer every `ActivationUpdateInterval` (0.1 s by default), not every frame.

---

## Tuning guide

### Set these three in this order

| Step | What | Where |
|---|---|---|
| **1** | **Activation radius**, from your fastest source's speed *and* from how far away props must still be able to react | [Activation Sources](activation-sources.md) |
| **2** | **`InstanceCheckChunkSize`**, from the instance count of your **largest** zone | [Manager](manager.md) |
| **3** | **`PoolSize`**, from the measured peak active count | [Manager](manager.md) |

The order matters: the radius decides how much time the scan has, the chunk size decides whether it gets there, and the pool only needs to be big enough for what actually ends up active.

### The latency formula

```
full pass over a zone = (instances in that zone / InstanceCheckChunkSize) × ActivationUpdateInterval
```

Your budget is how long a source takes to reach a prop after entering its radius — roughly **0.96 s** at the default 4000-unit radius and 150 km/h. Aim for a full pass comfortably under that.

At the shipped defaults (chunk 50, interval 0.1):

| Instances in your largest zone | Full pass | |
|---|---|---|
| 100 | 0.20 s | ✅ comfortable |
| 300 | 0.60 s | ✅ workable |
| 500 | 1.00 s | ⚠️ at the budget — raise the chunk size |

### Symptom → what to change

| Symptom | First thing to check |
|---|---|
| Props pop in visibly late | `InstanceCheckChunkSize` — **not** the radius. It fails silently and this is the usual cause |
| Some props in a dense cluster never react | `PoolSize`. The log warns, and `ValidateAllZones()` reports it |
| A frame hitch when arriving at a big cluster | `MaxActivationsPerSourcePerTick` — lower it to spread the work over more updates |
| Props far from the player act like walls when hit | `ActivationRadius` — see reason 2 on [Activation Sources](activation-sources.md) |
| A long pause when restarting | `ResetAllProps()` is synchronous; see [Limitations](limitations.md) |
| Escaped props never come home | `ReturnRadiusMultiplier`, or the level is too compact for the feature |

### What raising each knob costs

| Knob | Cost of raising it |
|---|---|
| `ActivationRadius` | more props active at once → bigger pool. Does **not** make the scan more expensive |
| `InstanceCheckChunkSize` | more instances examined per update. Cheap after the optimisation pass — the scan is no longer the dominant term |
| `PoolSize` | one actor and one physics body shell per slot, resident for the level. Does **not** cost CPU; only simultaneously *simulating* props do |
| `MaxActivationsPerSourcePerTick` | raising it risks a spike; lowering it delays activation |

---

## Verifying it yourself

The stress test ships as a packaged **Development** build, which means the console and `stat` commands work. You can re-run every number on this page on your own hardware:

| | |
|---|---|
| `stat unit` | frame, game thread, draw thread, GPU |
| `stat rhi` | draw calls, primitive counts |
| `stat memory` | primitive memory |

Switch between modes A, B and C in the build and compare. The point of shipping it is that you do not have to take this page's word for anything.

---

## What has not been measured

| | |
|---|---|
| **World Partition** | architecturally supported; no measurement from a World Partition map. Level Streaming **is** exercised — the three modes are three sub-levels, and the level-start figures come from sub-level load |
| **Consoles, mobile, VR** | no measurements. The reasoning for why the advantage grows on weaker CPUs is above, but reasoning is not a measurement |
| **`ReturnRadiusMultiplier`** | the default of 4.0 is reasoned, not calibrated |
| **Run-to-run spread** | one run per scenario, so sub-10% timing differences are not proven |

→ [Limitations & scope](limitations.md) for the full list.
