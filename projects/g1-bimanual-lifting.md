---
layout: project
title: Bimanual Lifting with AMP and SuperMimic
description: A simulated Unitree G1 learns to lift a box, first with a residual AMP policy on a collaborator's stack, then with my SuperMimic reimplementation.
img: assets/img/projects/g1_lift_supermimic_still.jpg
permalink: /projects/g1-bimanual-lifting/
---

<div class="media-row">
    <div class="media wide">
        <video src="/assets/video/projects/g1_lift_supermimic.mp4" controls muted playsinline autoplay loop></video>
    </div>
</div>
<div class="caption">
    From my <a href="https://arxiv.org/abs/2610.28480">SuperMimic</a> reimplementation: a simulated G1 tracks a motion-capture lift and picks up a 1.5 kg box.
</div>

In two studies, a simulated Unitree G1 learns to lift a box in MuJoCo.

## Adversarial motion prior (AMP), May to July 2026

I did this study with Mohamed Shuaib Nasurudeen ([shuayyy](https://github.com/shuayyy)). The [AMP](https://arxiv.org/abs/2104.02180)-PPO stack, environment and frozen walking policy are his. A policy from the project lifted a box on the real G1.

Following [ResMimic](https://arxiv.org/abs/2510.05070) (Zhao et al., 2025), I built and trained a residual policy that adds to the frozen policy's actions. I also wrote the symmetry rewards and most posture rewards, and made the assistance curricula adapt to success rate.

In simulation, converged policies held the box within 3 cm of the target, but lunged or folded at the waist instead of squatting. Posture penalties during the reach only moved the failure. I traced it to the leg-residual scale: the knee target reached only about 0.4 rad, and the reference squat needs 1.9 to 2.2 rad.

So I raised that scale and dropped most of those penalties. When I stopped, the squat was still under test, and lift success had dropped after the change.

## SuperMimic, October 2026

I reimplemented [SuperMimic](https://arxiv.org/abs/2610.28480) (Liao et al., 2026), which trains a policy through a learned, differentiable world model. On mjlab's G1 tracking task, the robot tracks the AMP study's motion-capture lift and picks up a box. The paper has no objects, so the box and its rewards are my additions. My baseline re-creates the paper's PPO-Sim, PPO trained on the same environment.

| Learner             | Checkpoint (environment steps) | Randomized episodes | Lift success (clip finished, box within 10 cm of reference) |
| ------------------- | ------------------------------ | ------------------- | ----------------------------------------------------------- |
| SuperMimic, 2 seeds | 20 M                           | 64 per seed         | 97–98%                                                      |
| SuperMimic, 2 seeds | 31 M                           | 64 per seed         | 100%                                                        |
| SuperMimic, 2 seeds | 51 M                           | 64 per seed         | 89–100%                                                     |
| PPO-Sim, 2 seeds    | 491 M                          | 64 per seed         | 94–97%                                                      |
| PPO-Sim, 2 seeds    | 1.57 B                         | 64 per seed         | 97–98%                                                      |

Both learners started half their training episodes from uniformly sampled clip frames. SuperMimic was scored on clean observations and PPO-Sim on noisy ones, with no [matched re-evaluation](https://github.com/shuayyy/humanoid-amp-ppo/blob/34b7323/docs/supermimic/RESULTS.md) yet.
