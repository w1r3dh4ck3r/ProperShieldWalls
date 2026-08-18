# Session State — ProperShieldWalls

## Current Task (2026-08-18) — Mark ENABLED PSW + played; verified as far as logs allow. Awaiting his proof battle.
Verification-only session, no code touched (still `master@9287e57` / DLL `70a5b10`). Mark played a few battles and
asked whether the weapon-swing pass-through-allies feature works.

**LIVE STATE (supersedes the 08-15 "disabled" note):** PSW is now `<IsSelected>true</IsSelected>` in the live
`LauncherData.xml` — Mark enabled it. Deployed DLL = current master (hash-matched). Mod loaded + behaviours ran
across 4 launches on 08-17 (PerfScope). Zero PSW error lines. Settings register via `AttributeGlobalSettings`, so
code defaults apply: `Enabled`/`WindupTransparency`/`FriendlyBlockPassthrough` = **true**, `DiagnosticLogging` =
**false**. No `ModSettings/Global/ProperShieldWalls/` folder = MCM page never opened, not a fault.

**Verification boundary (durable):** with `DiagnosticLogging=false` PSW is a runtime **black box** — the
`[PSW] Patches: N OK` load summary, `LogErrorThrottled`, the census, and per-hit `friend=1 → BYPASS` lines all go to
`Debug.Print` (captured by nothing) or are gated on that flag. **PerfScope only instruments MissionBehaviours, NOT
the two combat Harmony patches** (`Mission.MeleeHitCallback` / `MissionCombatMechanicsHelper.GetDefendCollisionResults`),
so the actual pass-through cannot be confirmed from any log. Proven: loaded + configured on + error-free. NOT proven:
that the pass-through fired.

**Designed-behaviour reminder given to Mark:** an ally body in the live arc PAST the 25% wind-up still stops the
blade (unbuilt Stage 2; ~29.6% rear-rank thrusts blocked in packed ShieldWall) — designed, not a bug. Live halves:
wind-up transparency (first 25%) + friendly-shield crush-through.

## Last Action (2026-08-18) — read live LauncherData + MCM state + PerfScope; updated notes.md & this file
No build, no deploy, no code edit. Confirmed enabled-state + defaults + black-box boundary from disk. Wrote the
08-18 handoff to `notes.md` and reconciled this file (removed the stale "disabled / nothing to validate" claims).

## Prior deploy (2026-08-15) — DLL first-deployed + added to load order (was `IsSelected=false`, Mark since enabled)
`bl-deploy` put the DLL in `Modules/ProperShieldWalls/bin/Win64_Shipping_Client/` (sha256-verified,
`deployed.json` = `master@70a5b10`) — bin was EMPTY before, PSW had never actually been deployed. Two census
instrument defects (reach bucketing + IN FRONT denominator) were fixed under TDD that day (98 tests green,
`master@70a5b10`). dt-clamp slow-motion CLOSED as a negative result (Mark: big battles play normally).
LauncherData backup: `Configs/LauncherData.xml.bak_20260815_prePSWinsert`.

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

## Next Step — Mark tests tomorrow (2026-08-18+). Get hard proof the pass-through fires.
OPEN: Mark will play again. To convert the black box into a verified result, have him tick **Diagnostic Logging**
ON in MCM for Proper Shield Walls, fight ONE battle, then read the census + on-screen `[PSW] Patches: N OK` (proves
both patches applied) + per-hit `friend=1 prog=0.000 → BYPASS` lines (proves a friendly hit passed through). Arm via
the MCM tick; only edit the live config directly if the game is confirmed closed (broad `bannerlord|taleworlds`
match). Turn the flag back OFF afterwards. The fastest zero-cost discriminator is still Mark's own eyes: did swings
pass cleanly through allies, or clang/stop?

Beyond that, the only unbuilt half of Mark's goal is the Stage 2 collision fix.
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
