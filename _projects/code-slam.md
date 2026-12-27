---
layout: research
title: "SB-SLAM: Fully Distributed Multi-Robot Visual-Inertial SLAM"
short_title: SB-SLAM
permalink: /projects/code-slam/
description: Fully distributed multi-robot visual-inertial SLAM with sequence-based loop closure and belief-sharing pose graph optimization.
img: /projects/code-slam/sb_slam_teaser.png
venue: Under review
importance: 1
---

## Overview

SB-SLAM is a fully distributed multi-robot visual-inertial SLAM system. Every robot runs its own
SLAM instance and exchanges only compact messages with the robots it can reach. No central server
is involved.

- **Sequence-based loop closure.** Robots share sequence descriptors from visual place recognition
  to find places they have both visited. Sequence-to-frame refinement then picks the most reliable
  image pair for geometric verification, so few verification messages are needed.
- **Belief-sharing optimization.** The team map is optimized with CBS+, a distributed pose graph
  optimizer built on [Contractive Belief Sharing]({{ '/projects/cbs/' | relative_url }}). Robots
  exchange beliefs only with their neighbours, as the pose graph keeps growing.

On real-world ground and aerial multi-robot datasets, SB-SLAM builds accurate, globally consistent
maps. On the Kimera-Multi Campus dataset it finds more inter-robot loop closures than the
baselines and uses substantially less communication.

## Interactive demo

A replay of six ground robots on the Campus dataset (about 6.3 km in total), recorded from an
SB-SLAM run in which every robot ran in its own container. The coloured lines are each robot's
estimate in the shared map, and the black lines are inter-robot loop closures, shown when they were
found. Drag to rotate the view and use the timeline to scrub through the run.

<div style="position: relative; aspect-ratio: 16 / 10; min-height: 420px; margin: 2rem 0 0.75rem; overflow: hidden; border-radius: 8px; border: 1px solid var(--site-outline);">
  <iframe src="https://app.rerun.io/version/0.47.0/index.html?url=https%3A%2F%2Fmikexyl.github.io%2Fprojects%2Fcode-slam%2Fsb_slam_campus.rrd" title="SB-SLAM Campus replay in the Rerun viewer" loading="lazy" style="position: absolute; inset: 0; width: 100%; height: 100%; border: 0;" allow="fullscreen" allowfullscreen></iframe>
</div>

<p style="font-size: 0.9rem; color: var(--site-muted);">The viewer loads a 3D map and camera images, which can take a few seconds.
<a href="https://app.rerun.io/version/0.47.0/index.html?url=https%3A%2F%2Fmikexyl.github.io%2Fprojects%2Fcode-slam%2Fsb_slam_campus.rrd">Open it in a full window</a>,
or <a href="{{ '/projects/code-slam/sb_slam_campus.rrd' | relative_url }}">download the recording</a> for the
<a href="https://rerun.io">Rerun</a> desktop viewer (version 0.47).</p>

<figure class="project-figure">
  <img src="{{ '/projects/code-slam/sb_slam_teaser.png' | relative_url }}" alt="SB-SLAM trajectories on five multi-robot datasets" width="1000" height="283">
  <figcaption style="margin-top: 0.5rem; font-size: 0.9rem; color: var(--site-muted);">SB-SLAM trajectories on five ground and aerial multi-robot datasets, with ground truth in grey and inter-robot loop closures in black.</figcaption>
</figure>
