# ProperShieldWalls — AI Handoff Log


## 2026-08-18 — Mark ENABLED PSW and played; verification session (no code touched, still `master@9287e57` / DLL `70a5b10`)

Mark played a few battles with PSW on and asked whether it's working, esp. the weapon-swing pass-through-allies feature.

**LIVE-STATE CHANGE (supersedes the 08-15 "kept DISABLED" handoff):** PSW is now `<IsSelected>true</IsSelected>`
in the live `LauncherData.xml` — Mark enabled it himself. The doc said disabled; the live system wins. He played
**4 launches on 08-17** (PerfScope run_ids 18:23 / 18:52 / 19:41 / 20:46).

**Verified from disk:** deployed DLL = current master (`70a5b10`, sha-matched `deployed.json`); module loaded and
its behaviours executed (`ShieldRotationBehavior.OnMissionTick`, `CrowdStateBehavior.OnAgentBuild` in PerfScope);
zero PSW error lines anywhere visible. `Settings : AttributeGlobalSettings<Settings>` (valid Id/DisplayName) so MCM
auto-registers it and **code defaults apply**: `Enabled`, `WindupTransparency`, `FriendlyBlockPassthrough` all
**true**, `DiagnosticLogging` **false**. No `ModSettings/Global/ProperShieldWalls/` folder exists — explained (the
MCM page was never opened, so no JSON was written), NOT evidence of non-registration.

**THE DURABLE FINDING — with `DiagnosticLogging=false`, PSW is a runtime black box.** Every channel the mod uses to
report itself routes to `Debug.Print` (captured by nothing on this box) or is gated on that flag: the
`[PSW] Patches: N OK` load summary, `LogErrorThrottled`, the census, and the per-hit `friend=1 → BYPASS` traces.
And **PerfScope only instruments MissionBehaviours, not the two combat Harmony patches** (`Mission.MeleeHitCallback`
/ `MissionCombatMechanicsHelper.GetDefendCollisionResults`), so those two — the actual pass-through — cannot be
confirmed from any log. => I could NOT prove the pass-through fired; only that the mod was loaded, configured on,
and error-free. This is why arming `DiagnosticLogging` for one battle is the only clean proof path.

**Framing reminder given to Mark:** an ally *body* in the live arc **past** the 25% wind-up still stops the blade —
that's the unbuilt Stage 2 (census measured ~29.6% rear-rank thrusts blocked by the man ahead in packed ShieldWall),
**designed, not a bug**. The two live halves are wind-up transparency (first 25%) + friendly-shield crush-through.

**Next:** Mark tests tomorrow (2026-08-18+). For hard proof: tick **Diagnostic Logging** ON in MCM for PSW, fight
one battle, then read the census + `friend=1 prog=0.000 → BYPASS` lines. Arm via the MCM tick, not by editing the
live config (unless the game is confirmed closed with the broad `bannerlord|taleworlds` match).

## 2026-08-15 (pt2) — DEPLOYED + positioned in the load order, kept DISABLED (Mark's request)

Deployed the fixed DLL and re-added PSW to the live modlist. Two facts the deploy surfaced, both worth knowing:
**PSW had never actually been deployed** — `Modules/ProperShieldWalls/bin/Win64_Shipping_Client/` was EMPTY (only
the folder + SubModule.xml existed) — and **PSW had fallen out of the load order entirely** (absent from today's
live LauncherData AND the 08-13 backup; last seen in the 07-14 GoldStandard). So this was a first real deploy +
re-add, not an update.

- `bl-deploy ProperShieldWalls bin/Release/ProperShieldWalls.dll` — sha256-verified at destination,
  `deployed.json` provenance = `master@70a5b10`. Game confirmed closed first (broad `bannerlord|taleworlds` match).
- Inserted into SP load order at **slot 38, between `RealisticCombatSounds` and `PickupMeleeWeapons`**,
  `IsSelected=false` (DISABLED). That is the exact slot PSW held in the 07-14 GoldStandard (tail of the combat
  cluster); all deps (Harmony/ButterLib/UIExtenderEx/MBOptionScreen/Native/SandBoxCore/Sandbox) load above it, and
  PSW's Harmony priorities (`Priority.Last` on GetDefendCollisionResults, `Priority.High` on MeleeHitCallback)
  handle combat-patch ordering independent of load position. LauncherData backed up first
  (`Configs/LauncherData.xml.bak_20260815_prePSWinsert`); XML re-parsed clean at 78 mods.

Because it is disabled it will not load — nothing to validate in-game until Mark enables it in the launcher (the
census stays gated behind `DiagnosticLogging=False` even then).

## 2026-08-15 — both census instrument defects FIXED (TDD); dt-clamp question closed as a negative result

Mark picked "fix the instrument debt." Both recorded defects fixed under TDD — 98 tests green (was 95),
mod DLL builds clean (0 warnings). **NOT deployed:** the game was running (Mark playing), and the code is
inert unless `DiagnosticLogging` is on (it is off), so deploy waits for the game to close. No urgency.

**Defect 1 — reach bucketing. The real fix was to STOP having a threshold, not to move it.** The advisor's
call, and it is the load-bearing decision here: re-picking `reach≥200` → `reach≥180` would be the same sin
with a new number — another cutoff chosen from an assumption we can't verify, which is exactly what produced
the degenerate row 3. Instead the aggregate now renders a per-bucket `rank>=1 reach distribution`
(`<120/120-149/150-179/180-199/200+`); any future threshold question is answered by summing. The bucket
boundaries live in ONE place, `LiveArcCensus.LengthBucketOrder`, deliberately — a second copy of the
thresholds in the aggregate is precisely the drift trap that let the denominator bug survive onto a second
line last time. Before editing I grepped the whole repo for a second `200`/reach copy (incl. `Diagnostics.cs`,
which I had not read): none — `Diagnostics` just reads `WeaponLength` and passes it through. That grep is the
check this project skipped before.

**Defect 2 — IN FRONT denominator.** Was `% of rank>=1` (mixes in ~3000 sword swings → reads ~3%); now
`% of rank>=1 polearm thrusts` (the meaningful ~30%). The regression test reproduces the exact 3-vs-30
divergence with an assertion on the rendered fragment `"30.0% of rank>=1 polearm thrusts"` — NOT a bare
`"30.0%"` (which contains `"0.0%"`; substring asserts in this file are fragile). The advisor caught that the
existing line-210 test would have falsely passed against the new label (its setup made both denominators
100%), so it was repurposed to the 100% ceiling case with a tightened assertion.

**dt-clamp slow-motion — CLOSED as a negative result.** Mark's play report ("big battles were normal, no slow
motion") answers the standing gameplay question the last three sessions kept deferring. The ~62k clamps/launch
were expected by construction; the symptom does not exist. Documented as a negative result so nobody re-derives
it, and the DEFERRED/AWAITING sections in SESSION-STATE are deleted.

**Also answered Mark's mechanism question** about the friendly-passthrough behaviour: the mod does NOT slow a
swing through a friendly — it makes the contact cost nothing during wind-up (`WindupTransparencyPatch`, first
25%) and forces crush-through on a friendly's *shield* block (`FriendlyBlockPassthroughPatch`). Past the 25%
wind-up, a friendly directly in the live arc STILL stops the blade — that is the unbuilt Stage 2 collision case.

**Files:** `LiveArcCensus.cs`, `LiveArcAggregate.cs`, both test files, the spec (two RESOLVED notes added).
**Next:** nothing pending here. Commit is awaiting Mark's go (no-auto-commit rule). Deploy when the game closes.

---
## 2026-07-29 — closing the loop: the wielding fix was VALIDATED, and this repo's census was the outcome instrument

No PSW code touched (still `9fae4a1` / `master@fb6bf4b`). Doc correction only. The 07-21 pt3 entry below
left the wield validation as a conditional ("if one battle is to both calibrate AND validate,
`DiagnosticLogging` must be armed here") — that battle happened the same day and the SESSION-STATE files
in both repos had gone stale still saying "awaiting Mark's battle." Verified against git + live config,
not docs: SpearPreferenceFork git `835b747` ("VALIDATED in-game") post-dates its own state file, and the
live MCM config already reads `DiagnosticLogging=False` / `CrampedAttackGating=True` (toggles restored).

**The outcome, from THIS repo's census (2026-07-21 15:20:35 battle):** rank≥1 polearm wield
**3.2% → 39.5%**, swing share 88.2% → 52.6%, absolute polearm thrusts 108 → 408 (3.8×). Mark:
*"I like the way the battle is going visually."* SpearPreferenceFork defaults kept, no code change.

**Still-open debt (not blocking — the census did its job):** the two instrument defects stay unfixed —
`reach>=200` bucketing (`LiveArcCensus.cs:48-49`) and the `IN FRONT` denominator (`LiveArcAggregate.cs:137`).
They only bite if this census is reused for a Stage 2 collision measurement, which is not built.

---
## 2026-07-23 (touched from the claude-harness session) — deleted the unconfigured file-placement.md

`docs/agent/file-placement.md` was still the shipped template. `scripts/inject-context.mjs:110` pushes that
file into context whenever a new file is created under `src/` (gate at line 90), so this project was
injecting a placeholder — one live sentence plus a commented-out Next.js layer example under the line
"Customize this file for your project". Context noise, and proof the injection was never configured here.

Deleted rather than filled in: `inject-context.mjs` skips the file via `existsSync`, so absence is the clean
state, and inventing a layout nobody verified would be worse than nothing. This repo's real docs
(`diagnostics.md`, `harmony-patches.md`, `mcm-settings.md`) and its configured ROUTES block are untouched and
still fire on edits to `Patches/` and `Behaviours/`; only the placeholder went. It was dormant here anyway —
there is no `src/` directory, so the pass-1 gate never opened.

Found by an audit of all 14 project-level `.claude/settings.json`:
`~/AI/projects/claude-harness/audits/2026-07-23-project-settings-audit.md`.

---
## 2026-07-21 (pt2): STAGE 1 ANSWERED — §5 row 3 FIRES. Blocker 2 is real; wielding fix comes FIRST.

Battle 2 fought to spec: `ShieldWall spacing=0 interval=0.000 eligible=1 x1215` present, shield rotation
fired 1412 swaps, `cramped=0`, 6296 live-arc rejects, cross-check **MATCH**. Valid sample.

### The verdict (pre-registered §5, evaluated in order — first match decides)
| Row | Test | Value | Fires? |
|---|---|---|---|
| 1 | rank>=1 < 5% of weapon strikes | **80.6%** | no |
| 2 | rank>=1 polearm Thrust >= 20% of weapon strikes | **2.6%** | no |
| 3 | rank>=1 >=5% but <20% of them carry reach>=200 | **0.0% of rank>=1** | **FIRES** |

**=> Blocker 2 is REAL. Stage 2 is the WIELDING fix first; the collision fix alone would have been wasted.**

### The conclusion does NOT rest on the reach>=200 threshold (which is badly chosen — see below)
Counting **polearms of ANY length**, rear ranks wield one in only **108 of 3387 rank>=1 strikes = 3.2%**.
**88.2% of rank>=1 strikes are Swings.** Rear ranks are not idle — they attack constantly — they are simply
holding swords. That is Blocker 2 stated directly, independent of any length cutoff.

### The premise IS sound, and formation is the variable — measured, not assumed
The `IN FRONT` line must be read against **rank>=1 polearm thrusts**, NOT against `% of rank>=1` (that
denominator mixes in ~3000 sword swings and reads as ~1%, which is meaningless). Correctly:
- **Loose Line (spacing=2): 9/282 = 3.2%** of rear-rank spear thrusts blocked by the man directly ahead.
- **Packed ShieldWall (spacing=0): 32/108 = 29.6%.**

**~30% in a packed formation.** So the 07-21 pt1 worry — that `rel=front` was negligible and Stage 2 targeted a
case that barely occurs — is **REFUTED for packed order**. It was a loose-formation artifact, exactly as
predicted. Once rear ranks actually hold spears, the collision fix has a real target.

### Instrument defects found by using it (fix before any Stage 2 measurement)
1. **`reach>=200` is mis-calibrated and row 3 is near-degenerate.** The threshold came from my assumption of
   "~3m spears"; that is wrong for this game's data. Across ~9000 events in two battles the ONLY buckets ever
   seen are `<120` and `120-199` — `200-279` and `280+` never appeared once. Native `mpitems.xml`'s entire
   roster tops out at weapon_length=200. Long weapons ARE constructible (crafted Handle pieces reach 295.5cm,
   verified in `crafting_pieces.xml`), so it is not impossible — but it is the extreme tail, so a row testing
   "<20% carry >=200" fires almost regardless of the army. **Re-bucket around 150/180/200 before reusing it.**
   `WeaponLength` itself is sound: verified by decompile to be a plain int cm read from the `weapon_length`
   XML attribute.
2. **The `IN FRONT` line prints the wrong denominator** (`% of weapon strikes`, `% of rank>=1`). The only
   meaningful one is `% of rank>=1 polearm thrusts`. This is the SAME denominator trap the Task 7 review caught
   on the reach line, surviving on a different line — and it nearly produced a wrong read here (1% vs 30%).

### Next
Stage 2 = **wielding fix first**: make rear-rank troops actually draw their polearm. Likely lands in RBMFork or
PickupMeleeWeapons, NOT here. Note the standing constraint from memory
[[project_spearpreference_clobbers_rbm_favors]] before touching weapon favours — that route is dead on arrival.
Then re-measure with the two instrument defects above fixed, and only then consider the collision fix.


## 2026-07-21: rank-2 thrust census ARMED — battle 1 is a VALID INSTRUMENT RUN but an OUT-OF-SPEC SAMPLE

Stage 1 instrument (branch `feat/rank2-thrust-census`, 9 commits, 95 tests, deployed `fac57bd`) fired correctly
on its first battle. **The instrument is proven; the decision rule is NOT yet answered.**

### The instrument works
`cross-check vs windup rejects[live-arc]=2691: MATCH`. Every field populated, `detached` only 4 (0.2%), the new
`other-formation` bucket appeared (x2) so the same-formation guard is live. Arming gate PASSED.

**The alt-attack fix demonstrably mattered: 799 of 2691 rejects (29.7%) are alternative attacks** — friendly
kicks/shield-bashes, tagged with the attacker's *wielded* weapon. Without the fix they would have sat in the
denominator, reading rank>=1 as 58.8% instead of 83.6% and polearm-Thrust as 10.5% instead of 14.9%. The review
that caught this was worth its cost.

### Battle 1 numbers (weapon strikes = 1892, alt excluded)
- rank>=1: **1581 (83.6%)** — rear ranks attack constantly. Row 1 (<5%) does not fire.
- rank>=1 polearm Thrust: **282 (14.9% of weapon strikes, 17.8% of rank>=1)** — row 2 needs >=20%, does not fire.
- rank>=1 with reach>=200: **0 (0.0%)** — *zero*, not merely low.
- rank>=1 polearm Thrust vs Swing: **282 vs 0** (100% Thrust) — row 4 does not fire.
- rank>=1 polearm Thrust IN FRONT (rel=front): **9 (0.6% of rank>=1)**.

### Why this is NOT the measurement, and the rule was NOT applied
The spec calls for a **spear-heavy force in a packed order**. This battle was neither:
- **Formation census shows ONLY `Line spacing=2 interval=0.760` x1428 — no Shield Wall, no Square.** Loose order.
- **`OneHandedSword` dominates the census overwhelmingly**; polearms are a minority and *every one* logged as
  `len=120-199`. Zero >=200cm weapons is a genuine property of this sample, not a bad read — verified that
  Native `crafting_pieces.xml` has pieces up to 295.5cm, so long polearms exist and would have bucketed.

Applying the rule here would fire row 3 ("Blocker 2 is real — rear ranks hold short weapons") **purely because
this army carried swords and short spears**. That is the CLAUDE.md "dormant in the case you MEASURED is not the
same as INNOCENT" trap: concluding from a sample that could not have shown the alternative.

### The finding that may matter more than the rule
**`rel=other-file` dominates; `rel=front` is almost nothing (9 of 1581 rank>=1 events).** The men blocking these
strikes are overwhelmingly in *other files*, not the man directly ahead. If that survives into a packed Shield
Wall, the Stage 2 premise ("let him thrust past the man in front") addresses a case that barely occurs — the real
obstruction would be lateral neighbours, which forward transparency does not help.
**Do not over-read it yet:** at `spacing=2` the files ARE spread, so lateral collisions dominating is exactly what
a loose Line predicts. This is precisely the variable the packed-order battle exists to change.

### Next
Battle 2, to spec: **Shield Wall** (or Square), **spear-heavy** troops, normal end, `cramped=0` again
(it was correctly 0 this run). Then apply §5. Both toggles back off afterwards.


---

## 2026-07-17 — weapon-flapping fix VALIDATED in-game, item CLOSED

No PSW code touched (still `9fae4a1`). Doc-only session.

Mark played and confirmed **the weapon flapping stopped**. That closes `SpearPreferenceFork@10f2e06`, deployed
2026-07-13 and awaiting his verdict since. The handoff carried a discriminator asked twice and never answered —
*were the flappers spearmen toggling spear↔sidearm, or could a sword-only/archer second cause be hiding?* A **full**
stop answers it: `SpearPreferenceFork`'s Schmitt trigger only runs for polearm carriers, so if flapping is entirely
gone, what was flapping was in-scope and there is no second cause outside the mod. Marked VALIDATED/CLOSED in
`SESSION-STATE.md` and removed from AWAITING.

**Still open, still gated on Mark, not code:** do heavy (800+ agent) battles feel like slow motion? (the dt-clamp
question). Everything else remains PARKED with no symptom — do not reopen.

---


## 2026-07-13 (night, 2nd) — VALIDATION: the fixes work. The leak survives. And the bytes were never there.

No PSW code touched (still `9fae4a1`). Post-fix snapshot: 6 battles, `psw_after2.gcdump`.

### The fixes are good. All three roots are GONE from the heap.
`advanceScaleStartStorage`/`advanceTimerStorage`, `MemoryTracker._lastMission` and vanilla `_missionSpawnLogic` no
longer root anything. RBMFork `ed216a3` and MapEventNullFix `7f6a3b2` do exactly what they were written to do.

### And 6 Missions were still retained after 6 battles. Still 1:1.
Three MORE roots were hiding underneath: **`[StrongHandle]`** (a GC handle — native interop holding a
`List<Formation>`; dominant, 3 of 5 sampled), `FormationFilter...CustomFormationItemVM._mixinReverseDictionary`,
and `ArtemsCinematicCharges.SprintMixin.<Instance>`.

**A multi-rooted leak hides its own roots.** A spanning tree shows ONE parent per node, so while RBMAI held every
Mission the other holders were redundant and *invisible*. Fix the top layer, the next appears. **Expect to peel a
leak, never to one-shot it** — and never promise "this fixes it" from a single root.

The pre-registered success bar (*"the count must stop tracking the battle count"*, NOT "zero") is the only reason
this got called honestly instead of as a partial win. Setting the bar **before** the run is what made it binding.

### The finding that ends the hunt: THE BYTES WERE NEVER THERE
| retained Missions | total managed heap |
|---|---|
| 3 (3 battles) | 86.5 MB |
| 6 (6 battles) | 86.9 MB |

**Doubling the retained Missions cost 0.4 MB.** The husks are near-empty shells (~22 Agents each). This **refutes
the "each husk weighs ~26 MB" claim that this project carried as ESTABLISHED FACT for five sessions** — it came
from `MemoryTracker`'s forced-collect `GC.GetTotalMemory`, and it never reconciled with PerfView's ~87 MB total
heap (a 3x gap the advisor flagged this morning and I did not chase). **Even a forced-collect counter is an
in-process guess; the heap dump is ground truth.**

Native plateaus too: **6.64 GB fresh menu → 8.28 GB after 3 battles → 8.40 GB after 6.** Three more battles cost
**+0.12 GB**. A ~500 MB/battle native leak would have put the 6-battle run near 9.8 GB. It is a one-time
first-mission warm-up (~1.6 GB of scene/asset cache), then flat. *(Caveat: three different launches. Strong, not
airtight.)*

### The real root cause was the QUESTION, not the code
I asked Mark what user-visible symptom started all this. **"I really don't know the symptom that started all
this!"** Six sessions. Many battles he had to fight. Several bespoke in-process instruments. A 21-agent workflow.
For an object leak that costs **hundreds of KB against an 8.4 GB process**.

**A hunt with no symptom has no magnitude test — so nothing can ever refute it, and it cannot terminate.** Every
suspect stays alive, every growing counter looks damning, and each "root" yields a tempting one-line fix that
recovers nothing. That is the whole story of this bug, and it outranks every technique lesson learned along the
way (the metric traps, counts-vs-bytes, get-a-profiler) — all of those were only *needed* because the hunt could
not end. **Write down the symptom before you hunt. If nobody can name one, don't start.**

### Kept anyway (they are real bugs, just not THE bug)
The three fixes stay: unbounded object retention is a genuine defect, and the vanilla `_missionSpawnLogic` one is a
**correctness** bug independent of memory — assigned only-when-null and never reset, so every battle after the
first reads a stale spawn logic belonging to a dead mission.

### Next
**Nothing. The hunt is closed** — do not reopen without a symptom. Turn `EnableMemoryTracker` OFF (its forced
per-mission GC is not free). The **2026-07-12 hard freeze remains unresolved and is a separate bug**; it has not
recurred in ~23 battles and still has no dump.

---

## 2026-07-13 (late night) — the weapon-flapping residual fixed, and a 28 MB/day log storm found in our own crash mod

No PSW code touched (still `9fae4a1`). Work is `SpearPreferenceFork@10f2e06` and `MapEventNullFix@ff9e4ee` (v3.11.28).

### The feature Mark asked for was one I had recommended AGAINST — correctly, and it came due
Last session I fixed the weapon oscillation (a preference function that read its own output) and **deliberately
left a single hard threshold at 2.0 m**, arguing the residual only bites when a *lone* enemy hovers exactly on the
line, and that "adding machinery for a symptom you're not seeing means new per-agent state and a new way to be
wrong." Mark then saw it. That is the system working: the residual was **named, priced, and left open in writing**,
so when the symptom appeared the fix was already designed and took one edit. **Say what you are NOT fixing and why
— then it is a decision, not an omission.**

### The fix is a Schmitt trigger on the DECISION, not on the distance
The naive read is "add hysteresis to the 2.0 m radius". Wrong target. The weapon flips wherever `num > num2`
crosses, and an agent in contact crosses that comparison on **two** knife-edges: the distance line (footwork —
step in to stab, step back to guard) and the **foot-count itself, because men are dying mid-melee**. Latching the
*boolean* covers both; latching the distance covers one. `num2` (cavalry) stays in both comparisons on purpose, so
a charge still pulls the unit back onto its spear immediately — **that is why hysteresis and not a commit-timer**,
which would hold him on a sword while he was ridden down.

Per-agent state lives in a **`ConditionalWeakTable`** (weak keys). A `Dictionary<Agent,_>` on that game-scoped
model would pin `Agent -> Team -> Mission` and leak a Mission per battle — **the exact bug class the last six
sessions were spent closing.** The leak hunt paid for itself here, in a mod that never had the leak.

### A slider that promised something and did nothing
`HoldFireHysteresisGap` was **already in the MCM menu and wired to zero lines of code** — shipped in the DLL,
orphaned when the Hold-Fire sweep machinery was stripped in `e71e2c6`. Mark could drag it and nothing happened.
Renamed `SidearmHysteresisGap` and it now does what its hint text always claimed. **A stripped feature leaves its
settings behind; grep the settings class when you delete machinery.**

### Then Mark asked the question that found the real problem: "any logging still active?"
**94% of a 28 MB single-day log was ONE line.** `SpawnedItemEntityFix: Initialize() fired` — 175,359 of 186,482
lines — logged **unconditionally on the battle hot path** for every legitimate dropped weapon. Not a diagnostic
flag; a **production crash-fix logging its own normal operation**. And `SubModule.Log` does three things per call:
file write, `Debug.Print`, **and a UDP datagram**. Gated behind `EnableMissionTickDiagnostics` in v3.11.28.

**The audit method that worked: don't read the flags, read the LOG FILES.** Every diag flag in MapEventNullFix was
already `false` — the storm came from code no flag governs. `find -mtime -3` on `*.log` found in seconds what
reading the config would never have shown. **A config audit answers "what did we ask for"; the artifacts on disk
answer "what is actually happening."**

### Honest limit on that finding
The **UDP send per call is INFERRED, not observed.** `UdpLogger`'s own init line goes through `LogLocal`, which
only calls `Debug.Print` — **and `Debug.Print` is captured by nothing on this machine**, so the sender's liveness
cannot be confirmed from any log. The file-write and `Debug.Print` costs are certain; the datagram is very likely
(the ctor and `IPAddress.Parse` on a literal address cannot fail) but unproven. Labelled as such in the CHANGELOG
rather than left to be inherited as fact.

### Next: the dt clamp, and why it is probably NOT a bug
`MissionTickGuard` clamped dt **62,000 times in a single launch** today. Before anyone hunts that: **the clamp
fires whenever a frame exceeds the cap, and above 800 agents the cap is `MaxDtHighLoad = 0.020f` — 50 fps.** A
1000-agent battle almost certainly runs below 50 fps, so the guard clamps **nearly every frame by construction.**
The count is expected; it is not evidence of a fault.

**The real question, and it is a good one:** clamping dt below the true frame time makes the simulation advance
less game-time than wall-clock — i.e. **heavy battles may be running in slow motion.** That is a gameplay symptom
Mark can confirm or refute in one battle, and it costs nothing to ask. **Do not start from the counter; start
from whether he can feel it.** (This is the same trap as the leak: a growing number with no named symptom.)

**Awaiting Mark's in-game verdict on the hysteresis**, and the discriminator that decides whether it is complete:
**were the flapping units spearmen toggling spear↔sidearm?** That is all `SpearPreferenceFork` can explain — its
block only runs for polearm carriers. Sword-only troops or archers flapping ⇒ a second cause, outside this mod.

---

## 2026-07-13 (night, 3rd) — the +230/battle Harmony counter got a root AND a park, in the same session

No PSW code touched (still `9fae4a1`). The only edit is a **comment** in `RBMFork/Source/RBMAI/RBMAI/RBMAiPatcher.cs`.
Nothing built, nothing deployed.

### The item nobody had chased: `HarmonySharedState.originals +230/battle`
The census logged it three sessions ago as "something re-patches Harmony every mission — real bug, not THE bug" and
it sat there. It is **RBMAI, in our own fork**. `RBM.RBMAIPatchLogic` is a `MissionLogic`, and its `EarlyStart()`
calls `RBMAiPatcher.DoPatching()` — which does `UnpatchAll("com.rbmai")` and then re-patches **every type in the
RBMAI assembly**. Once per mission.

**Why that costs anything at all — from the live DLL, not from memory.** Decompiled `0Harmony.dll` **2.4.2**: both
`Patch` and `Unpatch` route through `PatchFunctions.UpdateWrapper`, which calls `MethodCreator.CreateReplacement()`
**unconditionally, with no caching** — a brand-new `DynamicMethod` every time. `HarmonySharedState.UpdatePatchInfo`
then does `originals[replacement.Identifiable()] = original;`, and `originals` is keyed by the **replacement** with
**no `.Remove()` anywhere in the assembly**. Write-only. Every superseded detour is pinned for the life of the
process, two per patched original per battle.

Heap measurement and DLL source converged from opposite directions. That is the bar this project settled on after
the leak hunt, and it is the reason this one is trustworthy in a single session.

### And then it got PARKED, which is the actual point of the session
**It is not a memory leak** — the bytes are the same trivial class as the leak that was closed last session, and
filing it as one would have reopened the exact symptomless hunt that burned six sessions. The only cost that could
be *felt* is IL-emit + JIT of ~200 detours at every battle load. So I asked Mark the one question that would make
it real — *does battle loading stall, and does it get worse the longer you play?* — and he said **loading feels
fine**. No symptom, no hunt. Logged, not fixed.

The `[[no-symptom-no-hunt]]` rule got its first live test and it **stopped work rather than started it**. That is
what it is for. A rule that only ever ratifies what you already wanted to do is not a rule.

### The suspect I refuted before it could cost anything
**`AIKickNBash` looks exactly like the culprit and is not.** It genuinely patches on mission start and `UnpatchAll`s
on mission end (`AIKickNBashMissionBehavior.cs:108`) — a textbook per-mission cycle. But it patches exactly **one**
method (`Agent.OnAIInputSet`). ~2 entries a battle. It cannot be 230. Same failure the Formation suspect nearly
caused: **a mechanism that matches the *shape* is not a root until the arithmetic matches the *magnitude*.** Doing
the multiplication took one grep, and it is written into `SESSION-STATE.md` so nobody re-suspects it.

### The comment that would have rebuilt the wrong belief every session
Our own fork carried: *"Harmony dedups re-applied patches, so re-running per mission is **free**."* True
behaviourally — no patch is ever applied twice — and **false on cost**, which is precisely why it survived: it is
the kind of wrong that reads as right. It has been replaced with the mechanism, the measurement, and an explicit
**"DO NOT fix this without a symptom"** plus the reason (no felt stall; and nobody knows why upstream re-patches
per mission, so hoisting it to `SubModule` is a behaviour change that would cost Mark a battle to validate, bought
with nothing). Same family as the self-dump P/Invoke that sat in a reference doc labelled *"Recommended"*:
**fixing code fixes it once; a doc that teaches the bug rebuilds it every session.**

### Next
Unchanged, and still gated on Mark, not on code: **did the weapon flapping stop — and were the flappers spearmen
toggling spear↔sidearm?** (sword-only troops or archers flapping ⇒ a second cause outside SpearPreferenceFork), and
**do heavy battles feel like slow motion?** (the dt-clamp question — same start-from-the-symptom discipline).

### One open lead, found by accident, deliberately NOT chased tonight
Correcting the wiki dropped me next to a section titled **"NEVER Patch `Agent.OnAIInputSet`"** — it is an
`[MBCallback]` the C++ engine calls with three `ref` params, and *merely installing* a postfix on it folds every
character into a spike (confirmed on PSW v2.0.0). **`AIKickNBash` installs exactly that postfix**, is active in the
load order, and applies it **via reflection** — which is why no grep for `[HarmonyPatch]` in four months ever
surfaced it. I only saw it because I was reading its patcher for an unrelated reason.

**It is a code-shape match, not an observed symptom** — Mark sees no folded characters, so it may simply not
reproduce this way. Written into `SESSION-STATE.md` as an open lead with the caveat attached, because the place it
could matter is the **unresolved 2026-07-12 hard freeze and the native AVEs**: a corrupted native thunk is exactly
the shape that produces a faulting address with no managed stack. The cheap test (disable AIKickNBash for a few
battles, see if the AVEs stop) costs nothing and is not being run tonight. **Do not upgrade this to a cause without
evidence** — that is the mistake this project has made repeatedly, and naming it as unverified is the point.

## 2026-07-21 (pt3, touched from the bannerlordmodding hub session): the wielding fix landed ELSEWHERE — pointer only

No PSW code changed. Recording where Stage 2's wielding half went, so nobody re-derives it here.

**It is `SpearPreferenceFork`, not RBMFork or PickupMeleeWeapons** (branch `feat/rear-rank-spear-wield`,
19 commits, 42 unit tests, built + deployed + hash-verified 2026-07-21). The handoff guessed RBMFork; the
guess was wrong and the reason matters: **the root cause was SpearPreferenceFork's own sidearm Schmitt
trigger being rank-blind.** It counts dismounted enemies within 2.0 m (3.5 m once latched) and sets
`AiWeaponFavorMultiplierMelee = (num-num2)*20`, which beats the spear's polearm 10 — so a second-rank man
~2 m from the enemy his front-rank neighbour is fighting trips "an enemy is on top of me" while never
being in contact. That model is the **last writer** of those multipliers, so this was never the
dead-on-arrival RBM-favour path. Fix: the radius is now rank-dependent (`RearRankSidearmDistance` 1.2 m,
`RearRankMinIndex` 1), with **no** hysteresis widening for rear ranks — 1.2+1.5=2.7 m would be wider than
a second-ranker stands from the enemy, so any rear-ranker that ever latched would have been stuck on its
sword for the whole battle, in exactly the test battle.

**What PSW is on the hook for:** SpearPreferenceFork's census records the mod's preference *decision*
(kept vs switched), **never the actual wield** — so it calibrates its own settings but cannot confirm the
fix worked. The outcome metric (polearm-wield %) only comes from PSW's census. **If one battle is to both
calibrate and validate, `DiagnosticLogging` must be armed here in the same battle.** Before reusing this
census, fix the two defects already recorded in SESSION-STATE (the `reach>=200` bucketing and the
`IN FRONT` denominator) — the second is the same wrong-denominator trap that then recurred inside
SpearPreferenceFork's new instrument and was caught only by the final review.
