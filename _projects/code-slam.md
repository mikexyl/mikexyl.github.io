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

{% include rerun.liquid file="https://huggingface.co/datasets/mikexyl/sb-slam-campus/resolve/main/sb_slam_campus.rrd" poster="/projects/code-slam/campus-paths.jpg" size="17 MB" alt="Paths of six robots on a university campus as SB-SLAM estimated them, each in its own colour, with the robots' current camera views" %}

Six ground robots map the Campus dataset together, about 6.3 km in 19 minutes. At first every robot
maps on its own. Then two groups of three form, each connected by places its robots have both seen.
After eleven minutes one robot recognises places from the other group, and the two groups join into
one map.

In this run the team's position error is 6.4 m. The robots found 419 matches with each other and
sent 151 MB in total. The run also used wheel odometry; the Campus result in the figure below
(9.68 m) is from a run without it.

<p class="recording-note">Coloured lines are the robots' estimated paths, with each robot's current camera view. SB-SLAM ran on camera, IMU and wheel odometry. White lines join places that two robots both recognised. Until a robot shares a map with hathor (orange), its path is drawn apart, so the second group appears as three separate paths. Grey lines at the end are the ground truth. The error is the root mean square over all six trajectories. The robots were recorded on different days and replayed together at the original speed, each in its own container, without a limit on the network. The recordings are from <a href="https://github.com/MIT-SPARK/Kimera-Multi-Data">Kimera-Multi-Data</a> (Tian et al., 2023, MIT licence), with smaller camera images for this replay.</p>

<figure class="project-figure">
  <img src="{{ '/projects/code-slam/sb_slam_teaser.png' | relative_url }}" alt="SB-SLAM trajectories on five multi-robot datasets" width="1000" height="283">
  <figcaption style="margin-top: 0.5rem; font-size: 0.9rem; color: var(--site-muted);">SB-SLAM trajectories on five ground and aerial multi-robot datasets, with ground truth in grey and inter-robot loop closures in black.</figcaption>
</figure>

<script>
  document.querySelectorAll(".recording-start").forEach((button) => button.addEventListener("click", () => {
    const frame = document.createElement("iframe");
    frame.src = button.dataset.viewer + encodeURIComponent(new URL(button.dataset.file, location.href).href);
    frame.title = button.dataset.title;
    frame.allow = "fullscreen; clipboard-write";
    button.replaceWith(frame);
    frame.focus();
  }));
</script>
