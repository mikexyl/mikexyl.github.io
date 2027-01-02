---
layout: about
title: about
permalink: /
description: Robotics, collaborative SLAM, and multi-robot systems.
subtitle: Robotics Engineer / Student / Researcher
profile:
  align: right
  image: profile.png
  image_circular: true
social: false
selected_papers: false
redirect_from:
  - /about/
  - /about.html
---

<div class="intro-links">
  <a class="action-link" href="{{ site.cv_url }}">CV <span aria-hidden="true">↗</span></a>
  <a class="action-link" href="https://github.com/{{ site.github_username }}">GitHub <span aria-hidden="true">↗</span></a>
  <a class="action-link" href="mailto:{{ site.email }}">Email <span aria-hidden="true">↗</span></a>
</div>

<section class="research-section" id="cosi" aria-labelledby="cosi-heading">
  <div class="section-heading">
    <div>
      <h2 id="cosi-heading">COSI: Collective Spatial Intelligence</h2>
    </div>
  </div>
  <p>One shared sense of place for every robot team. Drones, walking robots and wheeled robots with different sensors find each other and build one map, without GPS and without a central server.</p>
  <video class="intro-video" src="https://huggingface.co/datasets/mikexyl/cosi-video/resolve/main/cosi.mp4" poster="{{ '/assets/img/cosi.jpg' | relative_url }}" width="1920" height="1080" controls playsinline preload="none" aria-label="Introduction to COSI, 1 min 46 s, with captions and music. Four short slides: different robots, different sensors, robots that correct each other's position, and separate maps that lock together. Then two results on real recordings: fourteen robots join their maps of a campus, followed by a flight through the finished map, and three robots join their maps of two buildings"></video>
  <p class="intro-video-note">The maps are computed from real recordings in the public datasets <a href="https://github.com/SYSU-RoboticsLab/GrAco">GRACO</a> and <a href="https://neufieldrobotics.github.io/NeuROAM/">NeuROAM</a>. The slides and the robot models are illustrations, and the systems behind them are separate research prototypes. <a href="https://huggingface.co/datasets/mikexyl/cosi-video">Sources, licences and changes</a></p>
</section>

<section class="research-section" aria-labelledby="projects-heading">
  <div class="section-heading">
    <div>
      <h2 id="projects-heading">Projects</h2>
    </div>
    <a class="text-link" href="{{ '/publications/' | relative_url }}">Publications <span aria-hidden="true">↗</span></a>
  </div>
  {% include research_cards.liquid %}
</section>
