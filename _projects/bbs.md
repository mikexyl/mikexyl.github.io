---
layout: research
title: "BBS: Bounded Belief Sharing for Incremental Distributed Pose Estimation"
short_title: BBS
permalink: /projects/bbs/
description: Robots that estimate their poses together, live, while the data they exchange stays small however long they run.
img: /projects/bbs/card.jpg
og_image: /projects/bbs/room.jpg
venue: Under review
importance: 0.7
---

Robots that measure each other can estimate their poses better together than alone. But the longer they run, the more poses they have in common, and the more they have to send and compute. With Bounded Belief Sharing (BBS), each robot keeps its own estimate, updates it step by step, and exchanges beliefs about its poses with its neighbours. There is no central server. [CBS]({{ '/projects/cbs/' | relative_url }}), our earlier method, solves the whole problem at once. BBS builds on it and shares beliefs live, while the robots move.

- **Bounded messages.** Robots exchange beliefs only about a limited number of active poses, so messages don't grow with the length of the run.
- **The past still counts.** Older beliefs aren't thrown away. They are turned into simpler constraints that approximately keep their information, and each update stays fast.
- **No common starting frame.** Robots don't need to know where the others start. They work out how their reference frames fit together while they estimate their paths.

## Three drones that measure only distances

{% include rerun.liquid file="https://huggingface.co/datasets/mikexyl/bbs-miluv/resolve/main/bbs_miluv.rrd" poster="/projects/bbs/room.jpg" size="59 MB" alt="Three drones on a grey 3D model of a room, joined by bright curves and by lines with their distances, next to their camera images and a chart of the error" %}

Each drone tracks its own motion with a stereo camera and an IMU. The only thing the drones measure about each other is distance, with small radio tags, and none of them knows where the others start.

In the second half of the flight, the median error in where they place each other is **21 cm** with BBS. If each drone flies alone and is placed exactly right once, at the start, it is **76 cm**. Each drone sends about 41 kB per second, and this doesn't grow during the flight.

<p class="recording-note">Coloured drones and paths are the live estimates, drawn larger than the real drones. White rings show where the drones really are. Bright curves are shared beliefs, and thin lines with numbers are the measured distances. The circles in the images show where the estimates put the other drones; the drones don't detect each other in the images. In the tab "Alone and together", the drones that fly alone are never placed. The flight was replayed after it was recorded, and messages arrive at once. It is one of the better of the six flights we ran, and on others the error stays larger. Motion capture is used for the white rings, the errors and the grey room, and to lay the estimates over the room; the drones never use it. The data is from the <a href="https://doi.org/10.25452/figshare.plus.28386041.v1">MILUV dataset</a> (Shalaby et al., 2025, <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>); we turned its images into a smaller video and into the grey room.</p>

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
