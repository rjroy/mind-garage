---
title: "Experiment 005: Opponent library"
date: 2026-12-03
status: completed
tags: [borrowed-turns, game-design, experiment, opponent-composition, movement-policy, deterministic-replay, mechanical-parity]
modules: [encounter-content, combat-model, stage]
---

# Experiment 005: Opponent library

On November 17, 2026, after [Experiment 004: Switcher](004-switcher.md), Ronald requested a stock component library rather than adding opponents one at a time. He wanted it to cover the existing ability set and new movement ideas, while retaining the accepted 7×7 Stage, 3 AP and Capture/Shine rules. The AI selected the trial combinations. The record does not identify the model that originated those proposals. The baseline `6def00f` preserves the prior game, player brief and procedures. Independent headless testing used Godot `4.7.2.stable.arch_linux.ed1daf0bf` on Linux. There was no new telemetry, external data, art or progression.

## Six solo trials

The question was whether stock combinations would create different reasons to stand somewhere or take a hit. Before offering a trial, the plan required readable announcements, working startup and reset, no invalid states or regressions, and at least one actual-content win after successful Capture and useful Shine. Different-looking effects could still produce the same choices; difficulty, geometry and familiarity could account for a difference between bundles. These were six opponents using one mechanic, not six variants of Capture/Shine, and they did not isolate individual components.

The shipped definitions separate name, max HP, movement pattern and budget, ability list, decision policy and A/B presentation kit. Each encounter instance has its own ID, start and facing. Two instances can share a definition or kit without sharing held-ability ownership. Ability selection is fixed to the first payload or uses the first ability whose nominal footprint reaches the player at announcement, falling back to the first. Composing existing parts does not require new combat logic; new effects or movement policies still do. Stage still has two opponent slots and existing artwork, not a general crowd or traits framework.

| Trial ID | Movement and attack in the trial | Ability captured on the recorded win | Final player HP |
| --- | --- | --- | ---: |
| `flanker` | Seek a firing line; narrow shove or bolt | Bolt | 7 |
| `lantern-guard` | Patrol a route relative to its start; wide shove | Wide Shove | 9 |
| `circler` | Orbit the player clockwise; wide shove | Wide Shove | 9 |
| `deadeye` | Keep maximum usable range; short swap or long bolt, with the choice visible in the announcement | Bolt | 8 |
| `anchor` | Stand still; area burst | Burst | 8 |
| `puller` | Chase; damaging cardinal pull | Pull | 8 |

Two independent processes replayed 45 commands across the six actual registry fixtures and produced identical logs, exit 0. Each route survived capture, dealt Shine damage and won. Anchor and Puller admitted the same short sequence despite their different effects. The movement correction required a new Flanker route: two Shines in the old route missed and left 2 enemy HP. The replacement took the first hit before arming Capture to borrow Bolt. None of the routes required tuning the fixture or relaxing assertions.

Headless review found problems apart from route feasibility. The Board and Director disagreed on mixed placements, with opposite-slot kits facing outward; tests compared roster slots, accents and body/hand transforms. A two-ability enemy could close in despite already having a firing line because movement evaluated its last announcement; a regression separated movement opportunity and the next choice from the already committed attack. Director checks also separated the named source from its ability and a finishing cast from later source loss. These diagnoses came from agents, not Ronald's play.

In the ten-encounter working candidate over `6def00f`, startup exited 0 for all ten IDs with `--quit-after 5 -- --encounter=<id>`. Recorded headless passes included the full model (580 checks), swap-range focus (13), stocked opponents (137), stocked scenes (165), mixed Stage roles (65), two-pursuer presenter (913), shadow controller (374), rendering (2947), board integration (4414) and full UI smoke (936). Injected controls and transforms did not establish physical-input or visual acceptance. The original tested candidate was documented as uncommitted; `df36cd6` later checkpointed the stocked trials **and** the retirement of escape, not the exact ten-encounter configuration.

No human play of these trials, enjoyment report, desire to continue or voluntary replay was recorded. The suggested comparison was Circler versus Lantern Guard, which share Wide Shove but move differently. It would ask whether Ronald chose different positions, not treat requested play as voluntary replay. That comparison was not recorded as performed. Mechanical feasibility did not establish different choices, encounter balance or enjoyment, and no one-player result could separate order and learning from the bundled changes.

## What stayed the same in the controls

The original parity run compared four earlier encounters (Original `escape`, `two-pursuers`, `switcher` and `switcher-b`) against the frozen `6def00f` model. It performed 511 generation checks over 13 episodes and compared 476 rows with 1,562 replay checks per side. The compared fields matched, including damage, displacement, capture ownership, previews, terminal states and reset. Ronald subsequently retired Original rather than maintain it. Its five episodes and 155 rows remain evidence from the original comparison, not requirements for the live game.

The portable recipe now verifies three surviving controls: 380 generation checks, eight episodes, 321 rows and 1,058 replay checks per side. Two pursuers accounts for three episodes and 140 rows, Switcher for two and 48, and Switcher + B for three and 133. All include wins, losses, Capture and Shine; the pair includes both capture orders. Replay checks cover assessment purity, agreement with commit, exact preview, explained atomic rejection and exact reset.

The frozen baseline alone generates the deterministic action corpus; the candidate adapter uses the real registered fixtures. The comparator checks every projected row. The retained canonical corpus and replay fingerprints came from removing escape after verifying the original four-control corpus and replay fingerprints. No escape episode runs now. The projection includes board, rules, state, enemy mechanics, intentions and historical semantic events. It excludes new metadata, presentation-only kind, movement representation and exact rejection wording. Missing width counts as width 1; unknown new events remain visible. The finite replay does not cover all states, the new opponents, metadata contracts, presentation, input or enjoyment. Fingerprints preserve historical evidence, not a permanent unit-test expectation for future tuning.

## Replay and source

From the repository root, import the packaged textures after a fresh checkout, then launch a trial by ID or run the deterministic actual-content command sequences in [`stocked_routes_run.gd`](../../../../../games/borrowed-turns/tests/stocked_routes_run.gd). No seeds, saves, unlocks or local experiment assets are required.

```sh
godot --headless --editor --path games/borrowed-turns --import
godot --path games/borrowed-turns -- --encounter=circler
godot --headless --path games/borrowed-turns --script res://tests/stocked_routes_run.gd
TMPDIR=/tmp/opencode sh games/borrowed-turns/tests/historical-parity/run.sh
```

Parity requires `6def00f9027cfc481ac2840abc376fbb07dea146` in local Git, Godot 4.7.2 on `PATH`, Python 3, tar and sha256sum. The script archives the baseline and copies the candidate working tree, including untracked source and excluding `.godot`, to a new temporary directory. It prints that path and retains logs, outputs and the candidate manifest there. `TMPDIR` can be any existing writable parent or left unset for the system temporary directory. It does not modify the checkout. A failed check, Godot error, difference or fingerprint mismatch returns nonzero.

Retrieve the original record and parity README (including the original four-control hashes) from the pre-consolidation snapshot:

```sh
snapshot=0289570a6960fbbf9bcafbd23858fbf0b58163d7
prefix=.lore/work/games/borrowed-turns/experiments/005-opponent-library
git show "$snapshot:$prefix/record.md"
git show "$snapshot:$prefix/parity/README.md"
```
