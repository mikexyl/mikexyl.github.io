---
layout: research
title: "Drones That Find Each Other by Distance"
short_title: Drones by distance
permalink: /projects/drones-find-each-other/
description: Three drones that measure only how far apart they are, and share beliefs to work out where everyone is.
img: /projects/drones-find-each-other/card.jpg
og_image: /projects/drones-find-each-other/room.jpg
venue: Work in progress
importance: 0.7
---

A drone can track its own motion with a camera and an IMU, but that doesn't tell it where the other drones are. Here, the only thing the drones measure about each other is distance, with small radio tags. Each drone keeps its own estimate, tells the others what it believes about its own poses, and uses what they tell it. From this they work out where everyone is. There is no central server.

## Three drones in one room

{% include rerun.liquid file="https://huggingface.co/datasets/mikexyl/drones-find-each-other/resolve/main/drones-find-each-other.rrd" poster="/projects/drones-find-each-other/room.jpg" size="58 MB" alt="Three drones on a grey 3D model of a room, joined by bright curves and by lines with their distances, next to their camera images and a chart of the error" %}

The drones start without knowing where the others are. In the second half of the flight, the median error in where they place each other is **21 cm**. If each drone flies alone and is placed exactly right once, at the start, it is **76 cm**. In the tab "Alone and together", you can compare them with drones that fly alone and are never placed.

<p class="recording-note">Coloured drones and paths are the live estimates, drawn larger than the real drones. White rings show where the drones really are. Bright curves are shared beliefs, and thin lines with numbers are the measured distances. The circles in the images show where the estimates put the other drones; the drones don't detect each other in the images. The flight was replayed after it was recorded, and messages arrive at once. It is one of the better of the six flights we ran, and on others the error stays larger. Motion capture is used for the white rings, the errors and the grey room, and to lay the estimates over the room; the drones never use it. The data is from the <a href="https://doi.org/10.25452/figshare.plus.28386041.v1">MILUV dataset</a> (Shalaby et al., 2025, <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>); we turned its images into a smaller video and into the grey room.</p>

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
