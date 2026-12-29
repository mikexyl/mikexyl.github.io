---
layout: research
title: "CBSim: Collaborative Monocular Mapping by Belief Sharing"
short_title: CBSim
permalink: /projects/cbsim/
description: Robots with one camera each fit their maps together, at the right scale, without a central server.
img: /projects/cbsim/card.jpg
og_image: /projects/cbsim/map.jpg
venue: Under review
importance: 0.8
---

A robot with a single camera can map a place, but it can't tell how large the place is. So when several such robots work together, each one's map has its own starting point and its own scale. With CBSim, the robots work out together how their maps fit, scale included. There is no central server.

- **Scale included.** Robots agree on position, orientation and scale at the same time. This also corrects scale that drifts along a robot's own path.
- **Shared beliefs.** Each robot solves only its own part of the problem and exchanges beliefs with the others, as in [CBS]({{ '/projects/cbs/' | relative_url }}), our distributed pose graph solver. No robot needs the whole problem.

## Fourteen iPhone videos, one map

{% include rerun.liquid file="https://huggingface.co/datasets/mikexyl/cbsim-iphone/resolve/main/cbsim_iphone14.rrd" poster="/projects/cbsim/map.jpg" size="49 MB" alt="3D map of an office floor with its corridors, the paths and gardens around the building, and the coloured paths of 14 robots" %}

Fourteen iPhone videos show an office floor and the paths around the building. Each video plays the part of one robot, and none of them knows where the others are, so they start with 14 separate maps. When two robots recognise the same place, their maps join. After about 20 minutes, all 14 share one map.

<p class="recording-note">Coloured lines are the robots' paths. Yellow lines join places that two robots have just recognised. Until a robot joins the shared map, its own map is drawn apart, at a size that fits. The paths, and how the maps fit together, are what CBSim had estimated at that moment. The coloured points were added afterwards, for display only: depth from <a href="https://arxiv.org/abs/2511.10647">Depth Anything 3</a> (Lin et al., 2025), fitted to the robots' own sparse maps. The videos were recorded beforehand and played together on one computer, slower than they were recorded; the replay shows this at 22 times its speed. There is no ground truth for this place, so we give no error. Ceilings are cut away. People are removed from the map and blurred in the videos.</p>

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
