---
layout: project
title: Task and Motion Planning for Block Stacking
description: "Our course project: a task and motion planner that stacks blocks with a simulated Franka arm, using PDDL task planning. I wrote most of the code that turns planned actions into arm motion."
img: assets/img/projects/tamp_towers_still.jpg
permalink: /projects/tamp-two-towers/
# Media: all TAMP videos and the still come from recordings Shuaib committed in 068fbb8 (2026-08-30)
# to the public team repo (no LICENSE file). Sourav approved publishing them on 2026-11-28.
---

<div class="media-row">
    <div class="media wide">
        <video src="/assets/video/projects/tamp_towers.mp4" controls muted playsinline autoplay loop></video>
    </div>
</div>
<div class="caption">
    The two-tower goal in the Genesis simulator: the arm builds two three-block towers from scattered blocks. Full recording of Shuaib's August 2026 version, not sped up in editing.
</div>

For RBE 550 Motion Planning at WPI, four of us built a task and motion planner for a simulated Franka arm. My teammates were [Ajay Adit J](https://github.com/AjayAdit), [Mohamed Shuaib Nasurudeen](https://github.com/shuayyy) and [shibuwu](https://github.com/shibuwu).

## Method

### Symbolic abstraction

Each cycle, we turn block centres, read from the simulator state, into PDDL facts. A block is `ontable` when its centre is within 3 cm of its resting height. Block a is `on` b when their centres are within 15 mm in XY and 40 ± 5 mm apart vertically. The `holding` and `handempty` facts come from the pick routine's flag, not finger contact.

### Task planning

Pyperplan solves a fresh PDDL problem from those facts. The tower goals use A* over the classic `pickup`, `putdown`, `stack` and `unstack` domain. Its FF heuristic is not admissible, so plans need not be shortest.

The 9+ block goal uses a second domain, where each of the 18 blocks has one named position. A block is `at-position` only within 2 mm of a named position, and `stack-at` needs the support already in place. Plain `pickup`, `unstack` and `putdown` handle blocks that are off their named positions, which at the start is every block. Enforced hill-climbing with FF plans the yellow blocks first, then the green ones.

### Arm motion

Genesis inverse kinematics (IK) turns each hand target into joint targets, which we interpolate linearly for the PD controller. No sampling-based planner or collision checker runs. Instead, the hand crosses the table in straight 2 cm steps. Its height is meant to keep a held block at least 3 cm above every other block. The simulator compensates gravity on the arm but not the blocks.

### Pick and place

A pick stops 6 cm above its grasp height, opens, and descends over 1.5 s. The hand points straight down, tilting up to 35° only if IK fails there. The fingers close under position control and stall on the cube, so friction alone holds it. A 1.5 cm test lift marks the block as held only if it rose more than 8 mm.

For a place, the wrist turns 90° when only the turned orientation keeps the open fingers off a neighbouring block. Above the target, up to 20 feedback corrections move the hand. They stop early if the block comes within 1 mm in XY. The arm then lowers the block to its seat and, above 1.5 mm of error, lifts 3 cm and retries, up to three descents. If the third misses, the block is released 3 cm above its seat.

### Execution and recovery

We execute only the first planned action, then re-read the scene and replan. Planning stops on an empty plan, so success only means the goal holds within the abstraction's tolerances. The yellow blocks are not rechecked while the green ones are placed. After a failed test lift, the hand reads as empty, so the next cycle can replan the pick. A place error above 5 cm counts as a lost grasp, so the hand opens and the next cycle replans. Nothing checks the grasp during the carry. Planning also stops on a planner failure, a repeating first action or a cycle limit.

## Recordings

| Course goal            | Start                     | One recorded run shows                                         |
| ---------------------- | ------------------------- | -------------------------------------------------------------- |
| Two three-block towers | Scattered blocks          | Both towers built                                              |
| Two three-block towers | Pre-built six-block tower | Both towers built                                              |
| One five-block tower   | Scattered blocks          | Tower built                                                    |
| One five-block tower   | Pre-built six-block tower | Tower built                                                    |
| Tallest stable tower   | Scattered blocks          | Six blocks, then the tower fell as a seventh was held above it |
| Structure of 9+ blocks | Scattered blocks          | A 12-block yellow cross and a 6-block green square             |

<div class="media-row">
    <div class="media mid">
        <video src="/assets/video/projects/tamp_towers_2.mp4" controls muted playsinline preload="metadata"></video>
    </div>
</div>
<div class="caption">
    The 9+ block goal in simulation: a two-layer yellow cross, then a hollow green square.
</div>

Code: [github.com/AjayAdit/Two-towers-and-beyond](https://github.com/AjayAdit/Two-towers-and-beyond)
