---
layout: project
title: Revolute
description: "ToastBot, our Revolute 2026 hackathon entry: flow-matching policies for the steps of making toast on a six-joint arm, learned from teleoperation."
img: assets/img/projects/revolute_thumb.jpg
permalink: /projects/revolute/
---

<div class="media-row">
    <div class="media wide">
        <img src="/assets/img/projects/revolute_thumb.jpg" alt="Toast task workspace" loading="eager">
    </div>
</div>
<div class="caption">
    Top-camera view of the bread holder, toaster and dish.
</div>

My team, Team Toasted, built ToastBot at the Revolute 2026 hackathon (August 1 and 2, 2026, FabLab Kendall). We split making toast on a Seeed B601 RS arm into three steps, one policy each: pick up the bread and place it in the toaster, turn the toaster on, and move the toasted bread onto a dish. We trained flow-matching policies from teleoperated demonstrations with [LeRobot](https://github.com/huggingface/lerobot).

## Design

With 40 to 50 demonstrations per task, data limited us more than compute. So we trained a separate policy for each step, and a finite-state machine switches between them automatically. We deployed the full chain on the real arm. A failure then points to one stage. We decided against a large vision-language-action model because it is impractical on the 8 GB Jetson Orin Nano the event planned for inference.

The arm executes 16 actions (533 ms), then re-plans. I sized the defaults to fit that window on the Orin Nano, using five [flow-matching integration steps]({{ '/projects/flow-matching-policies/' | relative_url }}). Our demonstrations are too few to fine-tune DINOv2-small, so it stays frozen.

## Recording

About a quarter of the placing frames show no motion. The same observation is then followed by motion in some episodes and stillness in others. That can make a policy freeze mid-task. So we trimmed idle frames from the placing and collecting data and trained a second policy on each.


Code: [github.com/souravselvaraj/Revolute](https://github.com/souravselvaraj/Revolute)
