# Session State — ProperShieldWalls

## Current Task (2026-08-15) — TWO CENSUS INSTRUMENT DEFECTS FIXED (Mark's pick). Nothing pending here.
Both recorded census defects are fixed under TDD (98 tests green, no warnings). The census is now trustworthy
for a future Stage 2 collision measurement — which is still the only unbuilt half of Mark's goal.

1. **Reach bucketing** — the degenerate `reach>=200` boolean is replaced by a per-bucket **reach distribution**
   (`<120/120-149/150-179/180-199/200+`). Deliberately NOT a re-picked threshold (that is the same sin with a new
   number); a distribution is answerable by summing for any future cutoff. Canonical order lives in ONE place,
   `LiveArcCensus.LengthBucketOrder`, so the thresholds cannot drift into a second copy (the trap this project hit).
2. **IN FRONT denominator** — was `% of rank>=1` (mixed ~3000 sword swings into the denominator → read ~3%); now
   `% of rank>=1 polearm thrusts` (the meaningful ~30%). A regression test reproduces the exact 3-vs-30 divergence.

Sprint 3 (Stage 1) remains COMPLETE and MERGED (`master@37c30a4`); the Stage 2 collision fix is still unbuilt.
Wielding fix DONE + validated in-game 2026-07-21 (lives in SpearPreferenceFork). Numbers: `notes.md` 07-21 pt1/pt2.

**Mark's play report closed the dt-clamp question** (2026-08-15): heavy/big battles play NORMALLY, no slow motion.
That standing gameplay question is answered — no fault — and its old DEFERRED/AWAITING sections are removed.

## Last Action (2026-08-15) — fixed both defects (TDD, red→green), 98 tests pass, DLL builds clean
Edited `LiveArcCensus.cs` (LengthBucket + new LengthBucketOrder) and `LiveArcAggregate.cs` (reach distribution
replaces `_rank1PlusReach200`; IN FRONT uses new `PctOfRankOnePlusPolearmThrust`). Tests rewritten first, watched
fail (CS0117 missing LengthBucketOrder), then green (98/98). Mod DLL built clean (0 warnings). Grep confirmed no
second copy of the `200`/reach logic. Committed + pushed `master@70a5b10` (7 files).

**DEPLOYED + POSITIONED 2026-08-15 (game closed).** `bl-deploy` put the DLL in
`Modules/ProperShieldWalls/bin/Win64_Shipping_Client/` (sha256-verified, `deployed.json` = `master@70a5b10`) — the
bin was EMPTY before, PSW had never actually been deployed. Inserted into the live SP load order at slot 38,
between `RealisticCombatSounds` and `PickupMeleeWeapons`, **`IsSelected=false` (disabled)** — the exact slot from
the 07-14 GoldStandard backup. LauncherData backup: `Configs/LauncherData.xml.bak_20260815_prePSWinsert`.
(PSW had fallen out of the load order entirely; the 08-13 backup lacked it too.)

## Deployed 2026-07-13
- **`SpearPreferenceFork@10f2e06`** — **VALIDATED IN-GAME 2026-07-17, flapping stopped. CLOSED.** Schmitt trigger
  on the sidearm decision: the enemy-search radius widens from `MaxDistanceToSwitchToSidearms` (2.0 m) to
  `+SidearmHysteresisGap` (1.5 m ⇒ 3.5 m exit) once a unit already prefers its sidearm, so staying is easier than
  entering and boundary noise cannot flip it. Latches the **`num > num2` boolean**, not the distance. Kept only as
  a record of what shipped; no action.
- **`MapEventNullFix@ff9e4ee` (v3.11.28)** (deployed + verified). `SpawnedItemEntityFix: Initialize() fired` was
  logging **unconditionally on the battle hot path** — 175,359 of 186,482 lines, **94% of a 28 MB day-log** — and
  `SubModule.Log` also does a `Debug.Print` and a UDP datagram per call. Now gated behind
  `EnableMissionTickDiagnostics`. The `TryRemove` is load-bearing and stays unconditional.

## PARKED (2026-07-13) — RBMAI re-emits its ENTIRE detour set every mission. Root NAMED, no symptom, NOT hunted.
This is the `HarmonySharedState.originals +230/battle` item the census logged and nobody chased. **It is NOT a
memory leak — do not file it as one.** It is a repeated **battle-LOAD-time CPU cost** (IL emit + JIT), with a small
write-only-dictionary side-effect that is not worth chasing on its own.

**GATED AND CLOSED: Mark was asked the predicted symptom — a stall at battle load that worsens across a launch —
and answered "no, loading feels fine" (2026-07-13). So it stays PARKED.** The mechanism below is recorded only so
nobody re-derives it; it is not a work item. **Do not reopen without a symptom** — this is the same shape as the
memory hunt that burned six sessions on a growing counter nobody could attach a symptom to.

**Mechanism, verified from both ends (this is why it is trustworthy):**
- `RBM.RBMAIPatchLogic : MissionLogic` — a MissionBehavior — calls `RBMAiPatcher.DoPatching()` from `EarlyStart()`,
  i.e. **once per mission** (`RBMFork/Source/RBM/RBM/RBMAIPatchLogic.cs:10`).
- `DoPatching()` does `harmony.UnpatchAll("com.rbmai")` and then re-patches **every type in the RBMAI assembly**.
- Decompiled `0Harmony.dll` **2.4.2** (the live one, `Modules/Bannerlord.Harmony/`): **both** `Patch` and `Unpatch`
  route through `PatchFunctions.UpdateWrapper`, which calls `MethodCreator.CreateReplacement()` **unconditionally —
  no caching**. Each call emits a brand-new replacement `DynamicMethod`.
- `HarmonySharedState.UpdatePatchInfo` then does `originals[replacement.Identifiable()] = original;` — and
  **`originals` is `Dictionary<MethodInfo, MethodBase>` keyed by the REPLACEMENT, with no `.Remove()` anywhere in
  the assembly.** Write-only ⇒ every superseded DynamicMethod is pinned for the life of the process.
- ⇒ **2 permanent entries per patched original, per battle.** Magnitude is consistent with the census's +230
  (RBMAI has 184 `[HarmonyPatch]` classes / 81 patch-method attributes — the distinct-originals count was **not**
  pinned, and pinning it is scope creep; the mechanism holds at 200 or 260).

**Refuted by arithmetic, do not re-suspect it:** `AIKickNBash` *does* patch on mission start and `UnpatchAll` on
mission end (`AIKickNBashMissionBehavior.cs:108`) — a real per-mission cycle — but it patches exactly **ONE** method
(`Agent.OnAIInputSet`, via reflection in `HarmonyPatcher.cs:48`). ~2 entries/battle. It cannot be the 230.
MapEventNullFix's own loop-patching diagnostics (`MissionBehaviorBreakdownPatch`, `HarmonyPatchAttributionPatch`)
de-dup via `_patched`/`_labelMap`/`_wrapped`, so they patch new methods only — they cannot grow it *every* battle.

**Done this session:** the false comment in our own fork is fixed (`RBMAiPatcher.cs:23-53`). It had claimed
*"Harmony dedups re-applied patches, so re-running per mission is free"* — true behaviourally, **false on cost**,
and it would have rebuilt that wrong belief every session.
**NOT done, deliberately:** `DoPatching`/`EarlyStart` is untouched, and should stay that way. It is unknown why
upstream re-patches per mission (likely to catch mission-assembly types that load late); hoisting it to `SubModule`
is a **behaviour change needing in-game validation** — an expensive battle from Mark — bought with no symptom.

## dt-clamp slow-motion — CLOSED as a negative result (2026-08-15). Do not reopen.
Asked and REFUTED: Mark confirms heavy/big battles play normally, no slow motion. The `MissionTickGuard` dt-clamp
firing ~62,000×/launch was expected by construction (clamps nearly every frame above 800 agents at the 50 fps cap)
and is NOT a felt fault. This was the standing "start from the symptom" gameplay question; the symptom does not
exist. (Source, if ever needed again: `MapEventNullFix/Patches/MissionTickGuardPatch.cs:31-33`, clamp sites `:236`/`:318`.)

## Next Step — nothing pending in THIS repo. The only unbuilt half of Mark's goal is the Stage 2 collision fix.
The census is now trustworthy (both defects fixed). If Mark wants rear-rank spearmen to thrust THROUGH the ally
directly in front (measured ~29.6% blocked in packed ShieldWall), that is the Stage 2 collision fix — new
forward-transparency logic in `Patches/WindupTransparencyPatch.cs` (the `live-arc` guard inside `Classify`). It
needs an in-game battle from Mark to validate, and the open unknown is whether the native capsule sweep, once
un-frozen by `ContinueChecking`, actually reaches the enemy behind. Do not start it unless Mark asks.

**On the memory leak: NOTHING. Do not reopen without a symptom.** It was MEASURED and closed — see the wiki page
`bannerlord-memory-leak-census`. Doubling retained Missions (3→6) cost **0.4 MB** of an 87 MB heap; native
plateaus (6.64 → 8.28 → 8.40 GB). Dead Missions *are* retained 1:1 with battles (a real unbounded-retention bug),
but the gigabytes were never there, and **nobody could ever name the user-visible symptom that started it.**
If a real symptom ever appears, the next roots are `[StrongHandle]` (native-interop GC handle) and the
`MissionSharedLibrary` **mixin statics** (a framework-wide pattern shared by RTSCamera / ACC / FormationFilter).

## Logging state — the modlist is CLEAN for a normal playthrough (audited 2026-07-13, all verified on disk)
- Every MapEventNullFix perf/diag flag, incl. `EnableMemoryTracker`, is **false** (confirmed in the log, not
  assumed: `MEMORY` lines stop at 18:58, config flipped 19:09).
- Newly off: **PSW `DiagnosticLogging`**, **ACC `Debug`** (it printed "X is performing killmove on Y" on-screen).
  `.bak_20260713_prenormal` copies sit beside both.
- **Still noisy, left alone:** `Retinues/debug.log` (~2 MB/day, third-party, unconditional despite its own
  `DebugMode: false`). Not worth a fork.
- **Method that found the storm:** *don't read the flags, read the log FILES.* Every flag was already false; the
  storm came from code no flag governed. `find -mtime -3 -iname "*.log"` found in seconds what a config audit
  never would. A config audit says what we *asked for*; the artifacts on disk say what is *happening*.

## Key facts (durable — the rest is in the wiki)
- **The LIVE RBM fork is `~/AI/projects/Modding/Bannerlord/mods/RBMFork`. `RealisticBattleAiPerf` is RETIRED** (its own `SUPERSEDED.md`);
  the game's `Modules/` has no `RBM` dir. A fix deployed there is a **silent no-op**.
- **`SpearPreferenceFork/src/` is GENERATED** from the stock DLL. Local fixes live in `scripts/local-fixes.patch`
  (6 hunks), which `normalize.sh` re-applies and **aborts without**. Edit `src/`, then REGENERATE the patch —
  a bare re-normalize would silently ship stock behaviour that still builds and still looks fine.
- **`strings -el` on a .NET DLL is a FALSE NEGATIVE for symbol names.** Metadata names (properties, methods) are
  **UTF-8** — use plain `strings -a`. Only string *literals* are UTF-16. This cost a wrong "absent" reading today.
- **`Debug.Print` output is captured by NOTHING on this machine** — a mod that logs only via `Debug.Print` is
  invisible. That is why the UDP sender's liveness could not be confirmed.
- **PerfView needs Admin**; output path is **POSITIONAL**; it **freezes the target** ⇒ snapshot at the **main
  menu**. Process is **`Bannerlord.BLSE.LauncherEx.exe`**. Snapshots kept at `C:\Users\w1r3d\Tools\*.gcdump`.
- **The 2026-07-12 hard freeze is STILL UNRESOLVED and is a SEPARATE bug** — not recurred in ~23 battles, still
  **no dump**. At the next freeze: note per-core CPU (pinned core = spin, ~0% = deadlock), then Task Manager →
  right-click `Bannerlord.BLSE.LauncherEx.exe` → *Create dump file*, **THEN** kill. **Never automate this
  in-process** — a self-dump froze the game once already.
- **Square census** (PSW) — never captured, and no longer free: `DiagnosticLogging` is now **OFF**. Re-enable it
  in MCM deliberately if it is ever wanted.

## OPEN LEAD (2026-07-13, noted NOT investigated) — AIKickNBash patches the one method the wiki says never to patch
`wiki/harmony-patching.md` has a whole section: **NEVER Harmony-patch `Agent.OnAIInputSet`** — it is an
`[MBCallback]` the C++ engine calls across the interop boundary with three `ref` params, and merely *installing* a
postfix on it folds every character into a spike (confirmed on PSW v2.0.0, game v1.4.7; the patch body never has to
run). **`AIKickNBash` installs exactly that postfix**, and it is `<IsSelected>true</IsSelected>`. It is applied **via
reflection** (`AIKickNBash/HarmonyPatcher.cs:48`, from `AIKickNBashMissionBehavior.TryActivate()`), which is why no
grep for `[HarmonyPatch]` ever surfaced it.

**This is a code-shape match, NOT an observed symptom — do not act on it as fact.** Mark reports no folded
characters, so either it does not reproduce for a reflection-applied postfix or the wiki's trigger is narrower than
stated. **Where it might actually matter:** the **unresolved 2026-07-12 hard freeze + the native AVEs** — a corrupted
native thunk is exactly the shape that yields a faulting address with no managed stack. Check it there first, and
**verify before believing it in either direction.** Cheapest test by far: have Mark disable AIKickNBash for a few
battles and see if the AVEs stop. Costs nothing to set up.

## Files to touch next
**The wielding fix is DONE and VALIDATED IN-GAME 2026-07-21.** It lives in
`~/AI/projects/Modding/Bannerlord/mods/SpearPreferenceFork` (branch `feat/rear-rank-spear-wield`, shipped + deployed). It did not
land in RBMFork or PickupMeleeWeapons: the root cause was `SpearPreferenceFork`'s OWN sidearm Schmitt
trigger being rank-blind, so a second-rank man ~2 m from the enemy his neighbour is fighting tripped the
"enemy on top of me, draw the sidearm" rule. That model is the LAST WRITER of the favour multipliers, so
this was never the dead-on-arrival RBM-favour path.

**The validation used THIS repo's census in the same battle** (15:20:35): PSW recorded rank≥1 polearm
wield **3.2% → 39.5%**, swing share 88.2% → 52.6%, absolute polearm thrusts 108 → 408 (3.8×). Mark:
*"I like the way the battle is going visually."* SpearPreferenceFork defaults kept, no code change. Full
write-up: `~/AI/projects/Modding/Bannerlord/tooling/bannerlordmodding/notes.md` (2026-07-21 pt3).

**Census instrument debt: FIXED 2026-08-15** (reach distribution + IN FRONT denominator; 98 tests green). The
census is trustworthy for a Stage 2 reuse. Nothing left to fix here.

**Dead on arrival, do not propose it:** RBM favour multipliers. `SpearPreferenceFork` resets melee/polearm
favours to `1f` for every human, killing RBM's own multipliers game-wide, and Mark ruled that by design
([[project_spearpreference_clobbers_rbm_favors]]). The lever that DOES work on same-class weapons is
melee **damage** ([[project_troops_prefer_spears_diagnosis]]).

If Stage 2's collision half is ever built, the file here is `Patches/WindupTransparencyPatch.cs` (the
`live-arc` guard inside `Classify`) — and the open unknown is whether the native capsule sweep, once
un-frozen by `ContinueChecking`, actually reaches the enemy behind. Only an in-game test settles that.
Re-Read any file before editing — compaction wipes the harness's read-state.

<!-- session-state-sync: last written by session 98385755 at 2026-08-15 12:04:23 -0300 -->
