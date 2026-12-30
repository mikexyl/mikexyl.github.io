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

## Three robots side by side on a running track

{% include rerun.liquid file="/projects/belvio/collab-vio-track.rrd" poster="/projects/belvio/track.jpg" size="50 MB" alt="Three robots side by side on a running track, drawn on grey LiDAR points. Bright lines join the same landmarks on trees and buildings in their camera images" %}

Three wheeled robots drive one lap about 3 m apart. The ground is dark and uniform, so most landmarks that they share are on trees and buildings 30 to 130 m away. Such landmarks fix the direction between robots well, but the distance only weakly.

Median position error between the robots after the first 30 seconds: **6.6 m** alone, **0.5 m** with BelVIO. The camera of Robot 2 is probably calibrated 3 to 4% wrong, which explains most of the error that is left. The first link between Robots 1 and 2 is far off. The robots notice this from their next matches and replace it 5 seconds later.

<p class="recording-note">Bright curves join robots that see the same landmarks at that moment. Messages arrive 50 ms late. Room and office: errors are measured with motion capture, which covers only the first room. The recordings are from the <a href="https://cvg.cit.tum.de/data/datasets/visual-inertial-dataset">TUM VI dataset</a> (CC BY 4.0). They were made one after another and are replayed as one team. Track: sequence Playground_1 of the <a href="https://pengyu-team.github.io/S3E/">S3E dataset</a> (Feng et al., 2024; <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>), driven by three robots at the same time, from 20 seconds on. Errors and the grey points come from the LiDARs of the robots, which BelVIO does not use. The robots alone are placed once, where they fit the first 30 seconds best.</p>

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
