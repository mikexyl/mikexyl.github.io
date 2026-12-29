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

Position error between robots: **16.5 cm** when each robot tracks alone, **4.1 cm** with BelVIO.

## Five robots on an office floor

{% include rerun.liquid file="/projects/belvio/collab-vio-corridors.rrd" poster="/projects/belvio/corridors.jpg" size="84 MB" alt="Five robots on the 3D map of an office floor. Two of them see the same poster, and bright lines join its points in their camera images" %}

Position error between robots when they return to the first room, after more than four minutes: **114 cm** alone, **3.3 cm** with BelVIO. After the run, [CBS]({{ '/projects/cbs/' | relative_url }}), our distributed pose graph solver, corrects the map.

## Two robots 40 m apart on a campus

{% include rerun.liquid file="/projects/belvio/collab-vio-campus.rrd" poster="/projects/belvio/campus.jpg" size="19 MB" alt="Two robots 36 m apart on a grey map of a campus. Both see the same building entrance, and bright lines join its points in their camera images" %}

The robot behind magnifies its image to recognize what the robot in front sees up to three times larger. Both then see the same landmarks from very different distances, which measures how far away these are. For landmarks 30 to 45 m away, the median depth error is **2.8%** with the views of one robot and **0.8%** with the views of both.

Median position error between the robots in the last 38 seconds: **2.3 m** alone, **0.38 m** with BelVIO. Earlier, the robots have little in common, only landmarks about 70 m away. The error is then larger with BelVIO (1.7 m) than for robots that track alone from a known start (1.0 m).

<p class="recording-note">Bright curves join robots that see the same landmarks at that moment. Messages arrive 50 ms late. Room and office: errors are measured with motion capture, which covers only the first room. The recordings are from the <a href="https://cvg.cit.tum.de/data/datasets/visual-inertial-dataset">TUM VI dataset</a> (CC BY 4.0). They were made one after another and are replayed as one team. Campus: the two robots moved at the same time. Errors and the grey map come from LiDAR, which the robots do not use while they move; their stereo cameras were calibrated with it once before. The recordings are from the <a href="https://neufieldrobotics.github.io/NeuROAM/">NeuROAM dataset</a> (Gupta et al., 2026, <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>), with cropped images.</p>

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
