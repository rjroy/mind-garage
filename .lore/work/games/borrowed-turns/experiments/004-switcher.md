---
title: "Experiment 004: Switcher"
date: 2026-12-03
status: completed
tags: [borrowed-turns, game-design, experiment, swap, locked-cell, enemy-intentions, preview-rendering]
modules: [combat-model, encounter-content, stage]
---

# Experiment 004: Switcher

On November 17, 2026, after [Experiment 003: Active opponents](003-active-opponents.md), Ronald wanted different positional puzzles rather than repeated play of one solved room. On the accepted 7×7 Stage (`8275a48`, acceptance recorded at `14ee86c`), both A and B still used shoves. The AI's [opponent shortlist](../design/borrowed-turns-opponents.md) recommended trying a damaging exchange first. A purely non-damaging exchange had been rejected: with no independent player attack and held abilities lost on source death, a utility-only last opponent could make defeat-all impossible. The shortlist was not an originality claim.

Ronald said “Great. Lets see it,” selecting Switcher alone and then paired with B (`3565320`). This authorized one opponent in two scenarios, not six builds or a six-version mechanic comparison. The AI's starting assumptions were one-step chase, 5 HP, range 2 and 1 damage. B's wide shove, the 3-AP Capture/Shine bargain, the Stage, standee scale and pacing stayed in place. Switcher used A's existing artwork provisionally, with a distinct name. The work used Godot `4.7.2.stable.arch_linux.ed1daf0bf` on Linux with no new artwork, media capture, telemetry or progression. The source record preserves the input hashes and identifies the orchestrator as GPT-6.1 Sol; implementation, independent testing and correctness review were separate.

## One locked cell, two moving actors

Switcher announces the player's cell only if it is on a clear cardinal line within range. It locks the cell, not its occupant. An empty but geometrically valid cell produces a one-cell mask and a miss; a different living actor moved there can be hit instead. A displaced source must still be able to reach the fixed cell. A hit exchanges both positions atomically, then deals damage at the victim's new location. Armed Capture acquires after the hit finishes if the player and source survive; another victim does not use up the arming. Shine targets an occupied enemy cell on a clear cardinal line in range and rejects invalid commands without changing state. It remains reusable until the source dies. A source-killing exchange completes before cleanup.

The working prediction was that exchange would make both positions consequential and give the player a reason to preserve the source. Paired with B, stolen Swap could change who occupied B's already announced area without hidden retargeting. The comparison also allowed for less useful outcomes: mandatory relocation, automatic repeated Shine, confusion over which cells were damaged or an unfinishable solo fight. Solo isolated acquisition, targeting and the finish; the pair exposed partner interactions. Ronald already knew the baseline. The sequential comparison did not control for learning.

The model published a target mask and a single swap event with both endpoints. The Stage used a filled target-only wash and hollow exchange pads without damage on the source pad or the intervening line. A shared 0.60-second cue moved both actors before damage or acquisition, preserving the existing 1.8-second Director loop and 2.7-second shove waves. B's actual region remained independently driven by model events.

## What the checks reached

The first targeted RED (95 checks, 16 failures) included dependent Shine tests that assumed the missing exchange had occurred, and an event-order assertion that could accept a missing index. Repaired independent RED was 81 checks with 16 behavioral failures, explicitly checking event presence and fixed, empty and displaced-source masks. The initial failure still blocked later Shine branches. GREEN reached those branches: focused model 111/0 and full model 526/0, including replacement occupants, later independent attacks, invalid Shine, repeated exchange and source loss.

The guided public-API replays won solo in 13 commands at turn 5 with 7 HP, and the pair in 30 commands at turn 9 with 5 HP. The pair acquired Swap, killed its source after five Shines, then acquired and used B's wide shove. Assessments were pure and matched each commit; the content was unchanged. A separate paired branch after acquiring A on turn 3 tested the interaction instead of killing A first. After moving to `[3,3]`, the player used Swap on B at `[3,5]`, taking B's place and leaving A alive as the held source. B's translated upward shove then hit A instead of the player. B issued a fresh warning afterward. This showed one positional use, not permanent safety or a superior strategy.

Initial presentation RED lacked the mask attack stage, paired movement and chooser entries; the missing cue masked interpolation and picking checks. The combined pass reached those paths: controller 374/0, rendering 2968/0, pure presenter 828/0, warnings 506/0, focused Switcher scene 306/0, board integration 4376/0 and full smoke 937/0. Startup also passed for solo, pair, A+B and the then-supported escape encounter. These were headless checks of model and presentation behavior, not physical-input or live visual acceptance.

Fresh review found SW-C01 despite the passing projection helpers. The actual Canvas preview drew only ray and area events. It omitted a Swap mask on its own and used the wrong footprint row for B's ray when a mask preceded it. An inherited draw regression reached Swap-only, mask-then-ray and authentic empty-mask-then-ray cases (2999 checks, six failures). Adding masks to the existing draw dispatch and index loop brought rendering to 2999/0; full smoke (937/0) and integration (4376/0) still passed. No model or targeting change was needed.

## Handoff and response

Ronald first asked how abilities, movement, combat and visuals were separated. The read-only review found data-selected movement and abilities and separate artwork, but duplicated encounter definitions, one assigned ability per source, kind-derived naming and presentation assumptions about A and B. Ronald asked to defer restructuring, checkpoint the candidate and provide play instructions. Later, he reported: “It's fine. I think there's some polish to be made, but I don't know if nows the time.” He accepted it as sufficient to proceed, not as authorization to polish. No score, completion count, desire to continue or voluntary replay was recorded.

Ronald found adding opponents one by one laborious and requested a configurable library. He wanted to agree base stats, abilities, movement, names and standee/puppet references before implementation. That redirected work to `mind-garage-g9s` and [Experiment 005: Opponent library](005-opponent-library.md). The Switcher work (`mind-garage-ds5`) committed at `d73c3ba`; its feedback and component-library direction are recorded at `6def00f`. Multi-fight progression remained deferred under `mind-garage-7am`.

## Replay and source

From the root of a fresh checkout, import the shipped textures first. Normal entry is solo Switcher; the pair is independently selectable. Restart or Replay restores the same fixture, no seed, save, unlock or scratch assets required. Use `d73c3ba` in a separate worktree for the original implementations and checkpoints below. Current source no longer offers escape.

```sh
godot --headless --editor --path games/borrowed-turns --import
godot --path games/borrowed-turns -- --encounter=switcher
godot --path games/borrowed-turns -- --encounter=switcher-b
godot --headless --path games/borrowed-turns --script res://tests/run.gd -- --focus=switcher
godot --headless --path games/borrowed-turns --script res://tests/shadow_rendering_run.gd
```

At `d73c3ba`, play the recorded routes with confirmed Move (`M`), Capture (`C`) and Shine (`S`) actions. End after each row unless it is the winning turn.

| Turn | Solo | Switcher + B |
| --- | --- | --- |
| 1 | M `[1,3]`, M `[2,3]`, C | M `[1,3]`, M `[2,3]`, C |
| 2 | M `[3,3]` | M `[2,2]`, M `[2,1]`, M `[2,0]` |
| 3 | End only; acquire A | End only; acquire A |
| 4 | S `[3,3]`, S `[4,3]`, S `[3,3]` | S `[3,0]`, S `[4,0]`, S `[3,0]` |
| 5 | S `[4,3]`, S `[3,3]`; victory | S `[4,0]`, S `[3,0]` defeats A, C |
| 6 | | M `[3,1]`, M `[3,2]`, M `[3,3]`; acquire B at End |
| 7 | | S `[3,4]`, M `[3,3]`, S `[3,5]` |
| 8 | | S `[3,5]`, M `[3,4]`, S `[3,6]` |
| 9 | | S `[3,5]`; victory |

The original record includes the complete partner branch, input hashes, test invocations and evidence boundaries:

```sh
git show 0289570a6960fbbf9bcafbd23858fbf0b58163d7:.lore/work/games/borrowed-turns/experiments/004-switcher/record.md
```
