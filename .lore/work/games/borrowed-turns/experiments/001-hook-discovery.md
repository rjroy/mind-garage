---
title: "Experiment 001: Borrowed Turns hook discovery"
date: 2026-12-03
status: completed
tags: [game-design, hook-discovery, capture-mechanic, backlash, player-feedback, godot]
modules: [borrowed-turns]
related: [.lore/work/shared/audience/player-brief.md, .lore/work/shared/method/ai-game-design-experiment.md, .lore/work/shared/research/game-hooks-and-player-promises.md]
---

# Experiment 001: Borrowed Turns hook discovery

## From player promise to an escape encounter

Ronald was the only intended player. He wanted short, complete runs in which choices reshape play and completion opens a genuinely enticing way to approach the next run. An unlock did not have to increase power. His fighter/monk example illustrated that standard and was explicitly not a proposal to implement. He approved recording the brief and discovery procedure and using them to propose directions, not designing a full game.

The orchestrator (`openai/gpt-6.1-sol`) proposed three different experiences on November 15:

| Concept | Proposed hook and smallest probe |
| --- | --- |
| **Chain Workshop** | Link combat triggers and effects, then play inside the event chain you built. An echo could store an event for release on a chosen action. Swap one link in a small arena and see whether it changes movement, rather than turning play into spectatorship or administration. |
| **Borrowed Turns** | Capture a visible enemy plan, then spend it from a new origin or toward a new target. A relay might later create a second origin. Use one board, two threats and one slot to see whether redirecting an existing threat creates a choice beyond picking the strongest attack. |
| **Rule Expedition** | Carry a room's rule into later rooms, replacing others when slots fill. A regional inverter might later reverse one carried rule. Test two authored rooms and two rules before introducing procedural generation or risking unreadable or unwinnable combinations. |

The AI compared official descriptions of [Noita](https://noitagame.com/), [Into the Breach](https://store.steampowered.com/app/590380/Into_the_Breach/) and [Baba Is You](https://hempuli.com/baba/). These showed overlaps in composed interactions, telegraphed attacks and manipulable rules. The search quota limited the scan, and the Into the Breach developer site returned 403. Capturing and later spending a telegraph was a proposed distinction, not a novelty finding. The AI recommended Borrowed Turns for its bounded, inspectable choices; none of the concept probes had yet run.

Ronald selected **“Steal the enemy's plan, then make it do something they never intended.”** He supplied the story seed of an ordinary person hunted after acquiring an artifact, ruled out a card game, and agreed to the AI's escape-by-improvisation encounter: turn-based, small visible grid, simultaneous enemy threats, and escape instead of mandatory extermination. He wanted meaningful capture limits and unlocks that change what play permits. He then authorized a bounded build with provisional implementation details left to the agents. Godot was required; Blender was available but unused. Tool checks recorded Godot `4.7.2.stable.arch_linux.ed1daf0bf` and Blender `5.2.2 LTS`.

## Capture bargains and revision 02

The first build put all six bargains on the same deterministic 7×7 room: two stationary pursuers with bolt and shove, 4 starting HP, and an exit that opened on turn 4. All variants were independently selectable. Each stole a single announced occurrence, used one storage slot, and allowed release only on a later turn. The common reference had one ordinary action per turn, after which surviving uncanceled enemies resolved. Each variant tested a different proposed reason to think twice about taking or using the action:

| Variant | Executed bargain and proposed choice |
| --- | --- |
| V1 · Spend a Turn | Capture or discard spends the action; no expiry. Is canceling a hit worth giving up movement, or releasing worth freeing the slot? |
| V2 · Close Approach | Capture requires adjacency, optionally with an atomic one-cell approach. Is the route to a desired action worth the exposure? |
| V3 · Brief Possession | The action is lost harmlessly after the second subsequent ordinary action; release is legal on that action. Choose immediate utility or risk losing a stronger action. |
| V4 · Keep the Source Alive | The slot is lost if its source dies before release. Keeping a pursuer alive may preserve a useful tool. |
| V5 · Store the Consequence | One free capture per turn while empty. Discard or expiry deals 1 direct damage, without displacement; the ordinary action on capture turn already counts toward expiry. An immediate rescue creates a future obligation. |
| V6 · Show Your Hand | Commit a target cell at capture; release later from the player's position to that same cell if still legal. Maneuver to fulfill the commitment or discard it. |

The native Godot interface used a restrained floor-plan board, patterned enemy threats and a contrasting borrowed route. Selection and confirmation were separate; previews showed the authoritative model's ordered effects and did not advance the game. Restart restored the fixture and selected rules. The AI added an optional shared Invert preview (shove becomes pull) to sample a possible capability, not an earned unlock or a choice Ronald had made. No telemetry, persistence, RNG, finished art or progression path was built.

At the first scaffold, a focused model runner failed three behavioral assertions (assessment, exact preview, and movement advancement), without setup errors. At the playable build, model/headless UI/rendered UI checks passed 83/151/171 respectively, and every direct variant launch with Invert passed. Correctness and visual review then independently found `BT-COR-001`: Push/Pull updated the board and command, but ordered Preview text was stale. The regression failed twice in 181 checks, once per direction. The UI-only correction passed 181 headless and 201 rendered checks. The team deferred optional consolidation of preview refresh (`BT-REF-001`) and excluded Godot cache files from Git. The legal escape diagnostic passed with and without capture in every variant. An earlier V5 route assumed a canceled shove still happened; that failure was in the diagnostic, not the game.

Ronald challenged the diversity of the six bargains. He distinguished common costs and ranges from different ways to use a mechanic, and questioned what the fixed-target constraint gave the player in return. The AI agreed that it had mostly explored restrictions. This was Ronald's design diagnosis, not a measured finding that any variant was unfun. He asked for visible checkpoints and supplied the next design: independent interleavable movement/action budgets, free capture, release costing one action with the captured ability's range, and an obligation to release or endure ability-specific backlash on replacement or expiry. No discard. The AI proposed a two-capture cap; Ronald rejected it in favor of letting backlash be the restriction. His 2 AP/4 MP example demonstrated interleaving, not initial tuning. He separately authorized implementation (“begin that,” `mind-garage-2kp`).

Revision 02 replaced the six-rule engine rather than adding another selector. The agents provisionally set 2 AP, 1 MP and Manhattan capture reach 1, with no per-turn cap and no automatic turn ending. Only one current occurrence per source can be taken; an eligible source can announce again next turn. Release can happen immediately. A turn-T capture can be released through T+1; ending T+1 discharges it before enemies act. Line backlash hits the player and follows the stored source direction; burst backlash centers the actual area on the player. Replacement first discharges the old ability, then rechecks survival and the selected source. A surviving player whose source died or moved out of reach gets `capture_failed` and an empty slot, not a rollback. The interface exposed budgets, explicit End Turn, ordered discharge/acquisition effects and a deadline visible outside scrolling details.

The budget regression first failed three of five assertions without setup errors. Independent GREEN exercised the 2 AP/4 MP example, repeated capture at zero budgets, inherited range, deadlines, lethal and partial replacement, reset, complete intentions and preview/commit agreement. It passed 282 model, 176 headless UI and 204 rendered UI checks, both startup modes, and review of 14 dimension-checked views. The fixture allowed a no-capture escape on turn 12 at 3 HP, and an escape at 1 HP after capturing burst C, replacing it with A to discharge the burst, then releasing A. Horizontal ties and both dominant axes of burst displacement passed a separate diagnostic. The routes establish reachability and deliberate backlash, not whether that bargain is necessary or enjoyable.

## Removing Invert and closing technical prerequisites

Ronald's art notes (`4727f30`) were intent, not specifications. He confirmed that an enemy gets its action-shadow back if it can announce again, left placement open to experimentation, and explicitly removed Invert from the core mechanic after the AI carried it forward. The focused removal (`mind-garage-wdx`, `66f90e8`) deleted pull behavior, controls, command and configuration fields; ordinary shove still pushes. The retired option exits 2. Behavioral RED was model 23 checks/4 failures and UI 21/3, before adapting test setup to the new two-argument `configure`. GREEN was model 271/0 and headless UI 153/0; normal startup exited 0.

Two rendered runs exited 0 without the completion summary and terminal capture. Neither counted as a pass. A temporary diagnostic wrapper, authorized separately, disabled automatic window-close acceptance for that run and added notifications and a watchdog. It finished under X11 with 179/0 and the expected 1280×800 terminal PNG; neither close notification nor watchdog fired. The cause of the earlier interruptions remained unknown, and the game did not change its normal window-close behavior.

Ronald asked to finish these loose ends before starting visuals. At `29cd5ef` (`mind-garage-84b`), a Python completion gate rejected early exit, invalid summaries and missing or stale terminal captures rather than trusting exit status alone. Six controlled subprocess tests first reported nine assertion failures against the scaffold, then passed against the gate; a real gated run passed 179/0 with a fresh PNG. At `ba3ab7a` (`mind-garage-2nx`), the already-passing displacement diagnostic became a controlled regression using the new API. It passed 14 focused checks and all 285 model checks without changing production behavior or manufacturing a failure for previously correct behavior. This checkpoint was the plain baseline for the [shadow-paper experiment](002-shadow-paper.md). The short-run and earned-capability discussion was kept separate from that visual gate.

No structured human comparison of these builds was run. No variant was excluded by automated screening, and the proposed human comparison thresholds remained provisional. There were no enjoyment scores, desire-to-continue, voluntary-replay or unlock-payoff results, and no basis to rank the six variations. Independent diagnostics and reviews verified bounded behavior; injected input and fixed-size SubViewports did not verify physical mouse/keyboard, native resize or HiDPI. The record of the method includes the AI's original hook and implementation, but also Ronald's selection, premise, objections and replacement rules. Replaying fixtures does not reset his familiarity. Repeating discovery means choosing and recording an input snapshot and invoking the procedure afresh; the same inputs do not guarantee the same proposals.

## Revision 02 replay

The pre-consolidation Git commit retains the original record, decision and interface briefs, rules, replay notes, runnable diagnostics and nine hash-identified discovery inputs (including the original procedures and template). From the repository root, recover them into a separate directory without relying on old paths in the working tree:

```bash
history=$(mktemp -d /tmp/opencode/bt001-history.XXXXXX)
old=.lore/work/games/borrowed-turns/experiments/001-hook-discovery
git archive 0289570a6960fbbf9bcafbd23858fbf0b58163d7 -- "$old" | tar -x -C "$history"
evidence="$history/$old/evidence"
```

For each game version, extract `games/borrowed-turns` from the indicated commit into its own fresh directory, then run the commands there. For example, for R2:

```bash
replay=$(mktemp -d /tmp/opencode/bt001-r2.XXXXXX)
git archive 009311b -- games/borrowed-turns | tar -x -C "$replay"
cd "$replay"
godot --path games/borrowed-turns
# Optional historical preview only:
godot --path games/borrowed-turns -- --invert
```

| Game source | Historical launch or check |
| --- | --- |
| `fd8e91d` · first playable | `godot --path games/borrowed-turns -- --variant=V6 --invert`; choose any of V1–V6 or omit flags for the default. Run its content diagnostic with `godot --headless --path games/borrowed-turns --script "$evidence/borrowed-turns-content-diagnostic.gd"`. |
| `009311b` · revision 02 before removal | Run the same headless `--script` command with `"$evidence/revision-02/borrowed-turns-r2-independent-content.gd"` or `"$evidence/revision-02/borrowed-turns-r2-independent-axis.gd"`. Both expect the historical three-argument API. |
| `66f90e8` · no Invert | `godot --headless --path games/borrowed-turns --quit-after 3`. To repeat the guarded graphical diagnostic, use `godot --path games/borrowed-turns --script "$evidence/no-invert/borrowed-turns-no-invert-window-diagnostic.gd" -- --capture-dir=<fresh-directory>`. |
| `29cd5ef` · completion gate | `python3 -m unittest discover -s games/borrowed-turns/tests -p 'test_rendered_smoke_gate.py' -v`; graphical integration: `python3 games/borrowed-turns/tools/rendered_smoke_gate.py --capture-dir <fresh-nonexistent-directory> --timeout 90`. |
| `ba3ab7a` · permanent displacement test | `godot --headless --path games/borrowed-turns --script res://tests/run.gd -- --focus=burst-axis`. |

The historical model and headless UI suites use `godot --headless --path games/borrowed-turns --script` with `res://tests/run.gd` and `res://ui/smoke.gd`, respectively. For the first two builds, graphical smoke runs the same UI script without `--headless` and with `-- --capture-dir=<fresh-directory>`. The first-playable and R2 package checks matched 20 and 22 game files respectively to their source commits; R2 also identified four provenance documents. Their former deterministic archives had SHA-256 `83278bd8a4b0bb5a989818c9e63d858d67aae8da63cfc29d707b8896617d17ab` and `41bf019d551f2df6d5df17fc24476e7248fb3394905b630a137d56efbdf8c604` respectively. The source checkpoints, not those local archives or their logs, are the replay inputs. RED counts refer to earlier code or scaffolds, not the restored corrected versions.
