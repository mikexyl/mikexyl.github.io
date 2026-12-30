---
layout: research
title: "BelVIO: Collaborative Visual-Inertial Odometry by Belief Sharing"
short_title: BelVIO
permalink: /projects/belvio/
description: Robots that share what they believe about their poses, live, to track together without a server.
img: /projects/belvio/card.jpg
og_image: /projects/belvio/corridors.jpg
venue: Work in progress
importance: 0
---

Robots that track themselves with a camera and an IMU slowly drift apart. With BelVIO, robots that see the same landmarks correct each other while they move. Each robot runs its own visual-inertial odometry, sends the others its Gaussian belief about their recent poses, and uses the beliefs it receives in its own tracking. There is no central server.

## Three robots in one room

{% include rerun.liquid file="/projects/belvio/collab-vio-demo.rrd" poster="/projects/belvio/room.jpg" size="68 MB" alt="Three robots in a 3D model of a room, joined by bright curves where they see the same landmarks, next to their camera images" %}

Position error between robots: **16.4 cm** when each robot tracks alone, **4.3 cm** with BelVIO.

## Five robots on an office floor

{% include rerun.liquid file="/projects/belvio/collab-vio-corridors.rrd" poster="/projects/belvio/corridors.jpg" size="84 MB" alt="Five robots on the 3D map of an office floor. Two of them see the same poster, and bright lines join its points in their camera images" %}

Position error between robots when they return to the first room, after more than four minutes: **114 cm** alone, **3.5 cm** with BelVIO. After the run, [CBS]({{ '/projects/cbs/' | relative_url }}), our distributed pose graph solver, corrects the map.

## Three robots side by side in a simulated street

{% include rerun.liquid file="/projects/belvio/collab-vio-street.rrd" poster="/projects/belvio/street.jpg" size="54 MB" alt="Three robots side by side on a grey map of a street. Bright lines join the same landmarks on trees and buildings in their camera images" %}

A camera that moves forward learns little about how far away the things ahead are. A robot 5 m beside it sees them from another direction, like the second eye of a very wide stereo camera. For landmarks 40 to 80 m away, the median depth error is **7.2%** with one stereo image pair, **2.4%** with all views of one robot, and **1.2%** together with the robot beside it. The tab "Far landmarks" shows this from above.

Median position error between the robots after the first 30 seconds: **80 cm** alone, **7 cm** with BelVIO. At the crossing, after about one minute, BelVIO twice wrongly takes the relative position of two robots for lost and estimates it again. The error then rises to 30 to 50 cm for about three seconds in total.

<p class="recording-note">Bright curves join robots that see the same landmarks at that moment. Messages arrive 50 ms late. Room and office: errors are measured with motion capture, which covers only the first room. The recordings are from the <a href="https://cvg.cit.tum.de/data/datasets/visual-inertial-dataset">TUM VI dataset</a> (CC BY 4.0). They were made one after another and are replayed as one team. Street: made with the simulator <a href="https://carla.org/">CARLA</a> (Dosovitskiy et al., 2017; assets <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>). Nothing else moves, and there is no motion blur. The stereo cameras are slightly miscalibrated, as real ones are, and each robot corrects this from its own images while it moves. Errors and the grey map come from the simulator, and the robots never use them.</p>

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
