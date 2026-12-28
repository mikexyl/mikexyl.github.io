---
layout: research
title: "CoLiBS: Collaborative LiDAR SLAM by Belief Sharing"
short_title: CoLiBS
permalink: /projects/colibs/
description: Robots with LiDARs build one 3D map of several buildings together, without a central server.
img: /projects/colibs/card.jpg
og_image: /projects/colibs/poster.jpg
venue: Work in progress
importance: 0.5
---

With CoLiBS, a team of robots with LiDARs maps large places together. Each robot builds its own map, finds places that others have mapped too, and works out with them how all the maps fit together. There is no central server.

- **Maps in tiles.** Each robot cuts its map into overlapping 70 m tiles that stay where they are, whatever route the robot takes.
- **Little data to find a match.** Robots compare compact descriptors of their tiles. Only when two tiles look alike do they exchange a thinned point cloud to check the match.
- **Shared beliefs.** The robots correct their maps with [CBS]({{ '/projects/cbs/' | relative_url }}), our distributed pose graph solver. They share beliefs about their poses, not their measurements.

## Fourteen robots, in the air and on the ground

{% include rerun.liquid file="https://huggingface.co/datasets/mikexyl/colibs-graco/resolve/main/colibs_graco.rrd" poster="/projects/colibs/poster-graco.jpg" size="88 MB" alt="3D map of a university campus with buildings, trees and an amphitheatre, built by eight drones and six ground vehicles. Each robot's part has its own colour" %}

Eight drones and six ground vehicles map a university campus. None of them knows where the others are, so they start with 14 separate maps. Robots that recognise the same place join their maps, also when one saw it from the air and the other from the road. After 5 min 37 s, all 14 share one map.

Together the robots covered 6.9 km and sent each other 420 MB. The team's position error is 1.25 m. One ground vehicle (G1) adds most to it: it lost track of its motion in its first 20 seconds, where its path is up to 18 m off.

<p class="recording-note">Blue, green and violet: the drones, A1 to A8. Red, orange, yellow and pink: the ground vehicles, G1 to G6. White lines join places that two robots both recognised. Until robots share a map, their maps are drawn apart. Stray points are hidden. The error is the root mean square over all trajectories. The recordings are from the <a href="https://github.com/SYSU-RoboticsLab/GrAco">GRACO dataset</a> (<a href="https://doi.org/10.1109/LRA.2023.3234802">Zhu et al., 2023</a>), thinned and coloured for this replay. They were made on different days. Here all robots start at once and play at half speed, each in its own container, without a limit on the network. ROS 2's own messages for finding other robots, another 593 MB, aren't counted. The replay ends once the map has settled to within 10 cm. The solvers went on exchanging small corrections after that.</p>

## Three robots, two buildings

{% include rerun.liquid file="https://huggingface.co/datasets/mikexyl/colibs-neuroam/resolve/main/colibs_neuroam.rrd" poster="/projects/colibs/poster.jpg" size="74 MB" alt="3D map of two connected buildings, built by three robots. Each robot's part has its own colour: blue, pink and orange" %}

Two robots start together and share one map after two minutes. The third starts in another building. After more than 17 minutes on its own, it reaches the place where the others started, and its whole map moves into place.

In 26 minutes the robots covered 2.1 km and sent each other 10 MB in total. The team's position error is 6.1 m. Most of it has two causes:

- The first robot (blue) lost track of its motion in the basement.
- Floors 4 to 7 of the second building look alike. The third robot (orange) took them for the same place, so its map merges them into one level.

<p class="recording-note">Blue: P0, a Spot. Orange: P1, a Scout. Pink: P4, a Go2. White lines join places that two robots both recognised, green lines places that one robot recognised again. Until a robot joins the shared map, its own map is drawn beside it. Ceilings and stray points are hidden. The error is the root mean square over all three trajectories. The recordings are from the <a href="https://neufieldrobotics.github.io/NeuROAM/">NeuROAM dataset</a> (Gupta et al., 2026, <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>), thinned and coloured for this replay. They were played back with their original timing, each robot in its own container, without a limit on the network.</p>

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
