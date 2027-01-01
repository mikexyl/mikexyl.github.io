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

## Tracking alone or together

{% include comparison.liquid file="https://huggingface.co/datasets/mikexyl/belvio-media/resolve/main/alone-or-together-track.mp4" poster="/projects/belvio/alone-or-together-track.jpg" alt="Three robots on a running track from above, twice. Alone, the robots drift metres away from their true positions and the trees appear several times. With BelVIO they stay at their true positions and the trees appear once. At the end, the complete paths are compared with the true ones" %}

**One common map.** Three robots drive side by side around a running track. The LiDAR points of each robot are drawn where its own estimate puts them: in its colour, or white where two robots agree. Alone, each robot drifts its own way, until the same trees appear two or three times. With BelVIO they appear once. The video ends with the complete paths, all three fitted together to the true paths from RTK satellite positioning. Without the first 30 seconds, they are 5.1 m off alone and 2.1 m off with BelVIO.

{% include comparison.liquid file="https://huggingface.co/datasets/mikexyl/belvio-media/resolve/main/alone-or-together-failure.mp4" poster="/projects/belvio/alone-or-together-failure.jpg" alt="Three robots in a room from above, twice. The images of Robot 1 are black for 20 seconds, two times. Alone, Robot 1 stays far from its true position afterwards. With BelVIO it returns to it at once. At the end, its complete path is compared with the true one" %}

**Recovery after a camera failure.** We make the images of Robot 1 black for 20 seconds, two times. While it is blind, it has only its IMU and drifts metres away in both cases. When the images return, it sees landmarks that the others know, and with BelVIO its position is right again after about one second. Alone, it stays lost. With each of the three robots blind in turn, BelVIO brings it back within 5 seconds every time. After that, its median error is **13 cm** with BelVIO and **139 cm** alone. The video ends with the complete path of Robot 1 after the first failure, without the times when it is blind.

## What sharing improves

We ran two teams of three robots, five times each: people with cameras in a room, and wheeled robots on a running track. Each team was run in three ways. **Alone**, each robot only tracks itself. With **matches only**, the robots also exchange the landmarks they have in common and use them to work out their relative positions, but their own tracking stays as it is. With **BelVIO**, the beliefs of the others go into each robot's own tracking.

### Position relative to each other

<div>{% comment %} The theme makes the parent of a table scroll. {% endcomment %}
<table class="results">
  <thead><tr><th scope="col">Error between robots, median</th><th scope="col">Alone</th><th scope="col">Matches only</th><th scope="col">BelVIO</th></tr></thead>
  <tbody>
    <tr><th scope="row">Three cameras in a room</th><td>12.7 cm</td><td>4.4 cm</td><td>3.5 cm</td></tr>
    <tr><th scope="row">Three wheeled robots on a running track</th><td>4.5 m</td><td>0.75 m</td><td>0.55 m</td></tr>
  </tbody>
</table>
</div>

Most of the gain comes from the shared landmarks themselves. BelVIO lowers the error that is left by another 22% in the room and 26% on the track, and was better than matches only in all 10 runs.

### Each robot's own path

<div>
<table class="results">
  <thead><tr><th scope="col">Path error (ATE)</th><th scope="col">Alone</th><th scope="col">BelVIO</th><th scope="col">Change</th></tr></thead>
  <tbody>
    <tr><th scope="row">Three cameras in a room, mean</th><td>10.4 cm</td><td>7.7 cm</td><td>−26%</td></tr>
    <tr class="part"><th scope="row">Robot 1</th><td>10.9 cm</td><td>10.1 cm</td><td>−7%</td></tr>
    <tr class="part"><th scope="row">Robot 2</th><td>7.2 cm</td><td>4.7 cm</td><td>−35%</td></tr>
    <tr class="part"><th scope="row">Robot 3</th><td>13.3 cm</td><td>8.2 cm</td><td>−39%</td></tr>
    <tr><th scope="row">Three wheeled robots on a running track, mean</th><td>193 cm</td><td>177 cm</td><td>−8%</td></tr>
    <tr class="part"><th scope="row">Robot 1</th><td>97 cm</td><td>97 cm</td><td>0%</td></tr>
    <tr class="part"><th scope="row">Robot 2</th><td>337 cm</td><td>322 cm</td><td>−5%</td></tr>
    <tr class="part"><th scope="row">Robot 3</th><td>145 cm</td><td>112 cm</td><td>−23%</td></tr>
  </tbody>
</table>
</div>

Here each path is compared with the true one by itself, without the other robots. Sharing helps here too, but less: the error was lower in 27 of 30 cases. On the track, one robot gets most of the gain and another gets none. With matches only, the paths are the same as alone.

### New recordings: four drone flights

We developed BelVIO on the recordings above. To test it on new ones, we first fixed the program and all its settings, and then ran it on four flights of three drones in a room, five times each.

<div>
<table class="results">
  <thead><tr><th scope="col">Three drones in a room</th><th scope="col">Matches only</th><th scope="col">BelVIO</th><th scope="col">Change</th></tr></thead>
  <tbody>
    <tr><th scope="row" colspan="4">Error between drones, median</th></tr>
    <tr class="part"><th scope="row">Flight 1</th><td>8.7 cm</td><td>5.9 cm</td><td>−32%</td></tr>
    <tr class="part"><th scope="row">Flight 2</th><td>8.8 cm</td><td>7.7 cm</td><td>−13%</td></tr>
    <tr class="part"><th scope="row">Flight 3</th><td>24.7 cm</td><td>11.3 cm</td><td>−54%</td></tr>
    <tr class="part"><th scope="row">Flight 4</th><td>7.5 cm</td><td>4.3 cm</td><td>−42%</td></tr>
    <tr><th scope="row" colspan="4">Path error (ATE), mean of the drones</th></tr>
    <tr class="part"><th scope="row">Flight 1</th><td>7.4 cm</td><td>6.3 cm</td><td>−15%</td></tr>
    <tr class="part"><th scope="row">Flight 2</th><td>5.8 cm</td><td>5.2 cm</td><td>−11%</td></tr>
    <tr class="part"><th scope="row">Flight 3</th><td>21.4 cm</td><td>20.2 cm</td><td>−6%</td></tr>
    <tr class="part"><th scope="row">Flight 4</th><td>5.9 cm</td><td>5.9 cm</td><td>0%</td></tr>
  </tbody>
</table>
</div>

**Between the drones**, BelVIO is better on all four flights. **For each drone's own path**, the gain is small: 8 of 12 drones improve, by about 1 cm in the median, and this is not statistically significant (p = 0.06). In flight 4 the drones mostly look at different things. Only two of them find common landmarks, shortly before the end.

## Three robots in one room

{% include rerun.liquid file="https://huggingface.co/datasets/mikexyl/belvio-media/resolve/main/collab-vio-demo.rrd" poster="/projects/belvio/room.jpg" size="68 MB" alt="Three robots in a 3D model of a room, joined by bright curves where they see the same landmarks, next to their camera images" %}

Position error between robots: **16.4 cm** when each robot tracks alone, **4.3 cm** with BelVIO.

## Five robots on an office floor

{% include rerun.liquid file="https://huggingface.co/datasets/mikexyl/belvio-media/resolve/main/collab-vio-corridors.rrd" poster="/projects/belvio/corridors.jpg" size="84 MB" alt="Five robots on the 3D map of an office floor. Two of them see the same poster, and bright lines join its points in their camera images" %}

Position error between robots when they return to the first room, after more than four minutes: **114 cm** alone, **3.5 cm** with BelVIO. After the run, [CBS]({{ '/projects/cbs/' | relative_url }}), our distributed pose graph solver, corrects the map.

## Three robots side by side on a running track

{% include rerun.liquid file="https://huggingface.co/datasets/mikexyl/belvio-media/resolve/main/collab-vio-track.rrd" poster="/projects/belvio/track.jpg" size="50 MB" alt="Three robots side by side on a running track, drawn on grey LiDAR points. Bright lines join the same landmarks on trees and buildings in their camera images" %}

Three wheeled robots drive one lap about 3 m apart. The ground is dark and uniform, so most landmarks that they share are on trees and buildings 30 to 130 m away. Such landmarks fix the direction between robots well, but the distance only weakly.

Median position error between the robots after the first 30 seconds: **6.6 m** alone, **0.5 m** with BelVIO. The camera of Robot 2 is probably calibrated 3 to 4% wrong, which explains most of the error that is left.

The robots do not know where they start. Each tracks alone until its matches with another robot agree well enough on where they are to each other. Here all three are linked after 12 seconds. The error between them is 1.3 m at that moment and 0.6 m after 30 seconds.

<p class="recording-note">Tables: the five runs of a team or flight start 0.2 seconds apart, and the numbers are medians over them. Errors between robots are taken at the moments when all versions have linked the two robots. The robots alone are placed once, by their true paths over the first 30 seconds of motion. For its own path, each robot gets one fit of position and heading over the whole run. Room and drones are measured with motion capture, the track with LiDAR and without height. Room and track were run before the settings were fixed. The drones are the flights random3_1, random3_2, zigzag_1 and movingTriangle_0b of the <a href="https://doi.org/10.25452/figshare.plus.28386041.v1">MILUV dataset</a> (Shalaby et al., 2025, <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>), with the noise of their IMUs measured in flight. Some of the settings were chosen with two other flights of this dataset.</p>

<p class="recording-note">Recordings: they show single runs, partly of earlier versions, so their numbers differ a little from the tables. Bright curves join robots that see the same landmarks at that moment. Messages arrive 50 ms late. The track is shown with the newest version of BelVIO, the room and the office with earlier ones. Room and office: errors are measured with motion capture, which covers only the first room. The recordings are from the <a href="https://cvg.cit.tum.de/data/datasets/visual-inertial-dataset">TUM VI dataset</a> (CC BY 4.0). They were made one after another and are replayed as one team. Track: sequence Playground_1 of the <a href="https://pengyu-team.github.io/S3E/">S3E dataset</a> (Feng et al., 2024; <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>), driven by three robots at the same time, from 20 seconds on. Errors and the grey points come from the LiDARs of the robots, which BelVIO does not use. The robots alone are placed once, where they fit the first 30 seconds best. Camera failure: the same room recordings, with images that we made black. Every path is fitted once to motion capture over the first 19 seconds. The two errors are the mean over three runs, one for each blind robot, of the median error while it has images again.</p>

<script>
  // The videos play while they are visible, unless the reader prefers no motion.
  if (!matchMedia("(prefers-reduced-motion: reduce)").matches) {
    const visible = new IntersectionObserver((entries) => entries.forEach(({ target, isIntersecting }) => {
      if (isIntersecting) target.play().catch(() => {});
      else target.pause();
    }), { threshold: 0.4 });
    document.querySelectorAll(".comparison").forEach((video) => visible.observe(video));
  }
  document.querySelectorAll(".recording-start").forEach((button) => button.addEventListener("click", () => {
    const frame = document.createElement("iframe");
    frame.src = button.dataset.viewer + encodeURIComponent(new URL(button.dataset.file, location.href).href);
    frame.title = button.dataset.title;
    frame.allow = "fullscreen; clipboard-write";
    button.replaceWith(frame);
    frame.focus();
  }));
</script>
