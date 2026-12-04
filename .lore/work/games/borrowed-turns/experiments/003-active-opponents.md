---
title: "Experiment 003: Active opponents"
date: 2026-12-03
status: completed
tags: [borrowed-turns, game-design, experiment, enemy-movement, capture, action-economy, stage-projection]
modules: [combat-model, stage]
---

# Experiment 003: Active opponents

On November 16–17, 2026, Ronald reported no sense of peril in the first active fight. Two revisions later, he found the 5×5 armed-Capture fight engaging as a puzzle but did not find the same encounter particularly repeatable. He accepted the subsequent 7×7 Stage layout separately. No enjoyment score, voluntary replay measure or run retention data was collected.

## From stationary traps to an active fight

The starting point was `37026b6`, after the accepted angled Stage and 2.7-second threat waves from the [shadow-paper experiment](002-shadow-paper.md), cleanup `144c1a9` and shipped puppet resources `8587639`. Ronald supplied the Curtain Call narrative but rejected treating its hook as a mechanical specification. Instead of building progression, he wanted one fight worth playing. Multiple fights across a location, with power gains along the way, remained a future run design, not a single-stage substitute.

Ronald asked for two mobile opponents: a chaser and one that keeps maximum usable range. Both would aim at the player, and victory would require defeating them rather than reaching an exit. He specified sliding standees, a midpoint start opposite the enemies' two corners, and that free adjacent capture must be blocked in **any** current enemy footprint, not only the footprint of the chosen source. The AI supplied the initial deterministic implementation: resolve existing attacks, move each surviving source a cardinal step in fixture order, then aim. Announcements do not track the player between turns, but source displacement translates them. Assessment still ran the same command pipeline as commit; slides replayed model movement events and deferred new warnings until the old action finished. The old escape encounter remained separately available.

At `9450bfe`, the wall-free 5×5 fight had 2 AP and 2 MP, 8 player HP and 5 HP per opponent. Both shoves dealt 1 damage at range 2. Capture still cancelled an announcement and stored a single-use release, subject to expiry and replacement backlash. Replacement could displace the player into another live threat; acquisition then failed without undoing the discharge. The comparison bundled changes to content, objective and acquisition, so no eventual difference could be assigned to enemy movement alone.

The first model RED was contaminated by a mandatory exit read in the no-exit fixture. After an absence guard, focused RED was 142 checks with 23 behavioral failures, then 142/0 after implementation. The full regression passed 446/0 after isolating two ordered damage events in a fixture that had assumed no fresh aim: backlash reduced HP from 20 to 18, and the newly aimed burst then reduced it to 16. Presentation RED also had to fix a test that attempted to recapture inside a refreshed threat; the repaired sequence used real steps to a safe flank. The combined headless pass reached ordered slides, warning deferral, mixed effects, combat victory and Replay; a final objective-hint correction passed the active UI focus at 248/0.

A 12,000-state search hit its cap after 37.4 seconds. It did not determine whether the fight was winnable. A first guided continuation also failed after misreading B's tie-break. A corrected public-API route won in 59 commands on turn 14 with all 8 HP and five captures/releases from each moving source. Assessment was nonmutating and matched every commitment. Ronald subsequently said the fight was playable but he was unsure the choices were interesting. It felt impossible to lose. His report does not establish his route, HP or completion.

## Shared AP and wider pressure

Ronald requested 3 shared AP instead of 2 AP plus 2 MP. The old route already used at most two moves and one release per turn, so the budget change alone was predicted to preserve it. Rather than inflate health, add surprise retargeting or invent a timer, the AI proposed interacting threats; Ronald chose to give B a three-wide shove and retain A's narrow shove. Capture remained free even at zero AP. Each wide lane clipped independently against walls and edges, and the chosen release endpoint limited both narrow and wide attacks. An unauthorized implementation difference had extended wide releases to full range; a near-endpoint regression went from 115 checks with two failures to 115/0 after correction, and the full model passed 504/0.

The AP-only control (B width 1) reproduced the old 59-command, no-damage route. The width-3 candidate at `d230a48` rejected command 11, a turn-3 capture of A from `[3,1]`. That denial was on B's **centre** lane: widening the attack also changed its usable firing positions. A separate turn-5 state demonstrated lateral pressure. At `[3,1]` with 1 AP and 7 HP, B's side lane blocked capture of A; ending there cost one HP, whereas moving to `[2,1]` preserved HP at the cost of that turn's capture/release. One guided route completed in 71 commands, turn 16, with 7 HP, both sources captured and released five times, and a feasible lone-B finish. It did not establish unavoidable damage, an optimal route or felt danger.

Full UI smoke initially reported four failures. Two corner tests had clicked opaque artwork instead of the floor; they were corrected to use the explicit Alt-floor path. The remaining two were real scrolling faults when restoring Plans in plain/paper views: 340 px of content retained a 291 px allocation. Two layout-refresh attempts failed and were reverted. When Ronald heard which views were affected, he authorized retiring plain/paper rather than fixing obsolete comparisons. Stage became the sole view; useful escape, selection and presentation checks moved to Stage. Its full smoke passed 483/0 and board integration 3787/0. Review also caught a diagonal release arrow on a correct wide region: the draw loop used the last lateral footprint cell rather than the commanded endpoint. The event/cue endpoint correction changed rendering from 542 checks with 24 failures to 542/0 without changing hit tiles.

Ronald called this build “better” but was still unsure and asked about limiting capture. Inspection showed that safe adjacency cost positioning, but timely free acquisition and release avoided backlash, and capture both cancelled danger and supplied the only offense. Kirby's ability eligibility and Blue Mage's witness-and-defeat requirement were precedents for different gates, not evidence that this power belonged late in the game. The AI discussed paid capture, eligibility windows, strain, recharge, separating cancellation from copying, and letting enemies retain another visible threat. These were proposals, not authorization. Scarcity without a basic attack risked waiting or a last-enemy deadlock.

## Ronald's armed Capture and Shine

Ronald supplied a different combined revision and explicitly authorized building it. At `744fca3`, arming Capture cost 1 AP without selecting a source. It survived misses and turns and took the next attack that actually hit **after** normal damage and effects, provided the player survived. Holding no longer expired or caused backlash. Shine cost 1 AP and was reusable; Ronald added that defeating its source cleared the held ability after the resolving action finished. Rearming while holding kept the old ability until a new hit qualified. Enemy attacks and warnings continued normally. No basic attack, healing, progression or alternate rule mode was added.

The comparison asked whether taking an intentional hit was a worthwhile commitment and whether keeping a useful source alive offered an alternative to immediate kill progress. It could instead make injury an entry fee, reward one repeating ability or force tedious reacquisition. The rules changed together, so the eventual human response did not isolate any one change. Focused model RED reached only eight rejected armings (16 checks, eight failures); GREEN reached all scenarios (185/0), and the migrated full model passed 415/0, including reset. Scene fixtures corrected a diagonal shove assumption and a standee/floor click mismatch without production targeting changes.

The actual 5×5 route won in 25 commands on turn 8 at 2 HP. It survived B's strike, used five wide Shines, lost B's held ability on B's death, then acquired A and used five more Shines to win. Every assessment was pure and matched the commit. Final independent headless checks included controller 294/0, two-source presenter 634/0, warnings 497/0, full smoke 674/0 and board integration 2468/0. Review retired a legacy gate that expected a rendered R2 summary and terminal PNG. A separate drawing regression found the escape board gave away the next held source before strike and transfer; reading the event-boundary held state instead of final storage took rendering from 977 checks with eight failures to 977/0. Technical checks did not substitute for live input or visual judgment.

Ronald's response, recorded at `da35a09`, was: “That felt good. It was engaging, but not really repeatable. Which I think is fine.” Rather than replay the solved room, he wanted new puzzles from the board, starts, features and opponent combinations. Movement, multiple attacks, displacement and cooperation were directions for discussion, not approved implementations. The combat checkpoint `mind-garage-jkv` closed; narrative and multi-fight progression remained deferred under `mind-garage-7am`.

## Expanding the Stage

Ronald suspected 5×5 constrained design and asked to see how much playable floor would fit without the edge coordinates. The AI compared 7×7 and 8×8 at unchanged standee scale, using clear interior patches, accessible actor feet and roughly 20 px far-cell depth at the minimum window as provisional criteria. At 1024×720 a controlled 7×7 grid went from 17.20 px minimum depth on the old floor to 20.88 px on the reclaimed floor; 8×8 gave 18.19 px on the new floor. At 1280×800 those depths were 19.87, 24.13 and 21.03 px respectively. The board integration passed 4376/0, testing all 49 cell interiors and extreme selections; full smoke 674/0, projection 1018/0, standee 297/0 and CLI 31/0 also passed after the change. The existing model result was reused, not rerun.

The 7×7 candidate `8275a48` enlarged the floor to roughly 674×262 board-local pixels at minimum size and 779×303 at normal size, with unchanged actor scale, art, projection algorithm, combat stats and pacing. It moved the starts to `[0,3]`, `[6,0]` and `[6,6]`; the 5×5 routes do not apply. No foreground obstruction was sampled at the checked interior points; 8×8 fell short of the provisional minimum-window threshold, not an established universal maximum. Ronald said the layout “works great” and asked for a list of opponents (`14ee86c`, closing `mind-garage-p4z`). That accepted the layout, not the encounter balance. The AI's shortlist and Ronald's selection moved the work to [Experiment 004: Switcher](004-switcher.md).

## Replay and source

On today's source, explicitly select Two pursuers. For a historical fight, use a separate worktree at the corresponding checkpoint and run from that worktree's root. At `9450bfe`, `d230a48`, `744fca3` and `8275a48` the active fight was also the default. Godot 4.7.2 on Linux was used; no seed, saves, unlocks or local scratch assets are needed.

```sh
godot --headless --editor --path games/borrowed-turns --import
godot --path games/borrowed-turns -- --encounter=two-pursuers
godot --headless --path games/borrowed-turns --script res://tests/run.gd
godot --headless --path games/borrowed-turns --script res://ui/board_comparison_smoke.gd
```

For the `744fca3` fight, prepare and confirm each Move (`M`), Capture (`C`) and Shine (`S`) below. End each turn except the last.

| Turn | Commands in order |
| --- | --- |
| 1 | M `[1,2]`, M `[2,2]`, C |
| 2 | End only; acquire B |
| 3 | S `[2,3]`, M `[2,2]`, S `[2,4]` |
| 4 | S `[3,3]`, M `[2,3]`, S `[4,3]` |
| 5 | S `[3,3]` defeats B, C; acquire A at End |
| 6 | S `[1,2]`, M `[1,3]`, S `[1,1]` |
| 7 | S `[1,1]`, M `[1,2]`, S `[1,0]` |
| 8 | S `[1,1]`; victory |

The original record contains the exact 59- and 71-command release routes, focused historical invocations and source manifests. Retrieve it from the pre-consolidation snapshot:

```sh
git show 0289570a6960fbbf9bcafbd23858fbf0b58163d7:.lore/work/games/borrowed-turns/experiments/003-active-opponents/record.md
```
