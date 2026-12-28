---
permalink: /
excerpt: "About me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

<style>
/* Colours: light mode first, dark mode overrides below */
.page__content { --t-title:#003566; --t-sub:#5f6368; --t-line:#e8e8e8; --t-chip:#eef3f9; }
html[data-theme="dark"] .page__content { --t-title:#a9d2fb; --t-sub:#c9cdd1; --t-line:#5e5e5e; --t-chip:#5a5f66; }

.page__content h2 { margin-top:2.6em; }

/* Research interests */
.chips { display:flex; flex-wrap:wrap; gap:8px; }
.chips span { padding:4px 14px; border-radius:16px; background:var(--t-chip); color:var(--t-title); font-size:0.9em; font-weight:600; }

/* Publications */
.pub { display:flex; align-items:flex-start; gap:20px; margin-bottom:32px; }
.pub-thumb { width:300px; flex-shrink:0; margin-top:6px; }
.pub-thumb img { width:100%; border-radius:4px; }
.pub-body { flex:1; min-width:0; }
.pub-title { color:var(--t-title); font-weight:700; }

/* Awards, projects, presentations, teaching */
.entry { display:grid; grid-template-columns:150px 1fr; gap:2px 20px; align-items:baseline; padding:12px 0; border-bottom:1px solid var(--t-line); }
.entry.last { border-bottom:none; }
.entry-date { color:var(--t-sub); font-size:0.85em; }
.entry-title { font-weight:700; }
.entry-sub { color:var(--t-sub); font-size:0.9em; }

.note { color:var(--t-sub); font-size:0.85em; }
.links { margin-top:8px; }
.links a { display:inline-block; padding:3px 12px; margin:4px 6px 0 0; border-radius:5px; background:#3f6fa6; color:#fff; font-size:0.82em; font-weight:600; text-decoration:none; border:1px solid #3f6fa6; }
.links a:hover { background:#2f5684; border-color:#2f5684; }
.tag { display:inline-block; padding:1px 9px; border-radius:4px; background:#ffe2a8; color:#7a4900; font-size:0.78em; font-weight:700; letter-spacing:0.2px; white-space:nowrap; }
.tag.ongoing { background:#d3efda; color:#1c5b30; }

@media (max-width: 700px) {
  .pub { flex-direction:column; gap:12px; }
  .pub-thumb { width:100%; }
  .entry { grid-template-columns:1fr; }
}
</style>

I am a Ph.D. candidate in Mechanical Engineering at Dongguk University, Korea, advised by Professor [Soo-Chul Lim](http://irobot.dgu.edu/), where I also earned my M.S. degree.

My research builds **reinforcement learning** methods that transfer reliably from simulation to the real world, enabling robots to perform **dexterous and dynamic manipulation** tasks.

## Research Interests

<div class="chips">
  <span>Reinforcement Learning for Robotics</span>
  <span>Sim-to-Real Transfer</span>
  <span>Dexterous Manipulation</span>
</div>

## Publications

<div class="pub">
  <div class="pub-thumb">
    <img src="files/hand_adaptation.gif" alt="Cross-Object Hand Adaptation">
  </div>
  <div class="pub-body">
    <span class="pub-title">Cross-Object Hand Adaptation for Demonstration Augmentation in Dexterous Manipulation</span><br>
    Junhyeon Cho*, <b>Seongyong Kim*</b>, Soo-Chul Lim<br>
    <i>IEEE Robotics and Automation Letters, vol. 12, no. 2, pp. 1665–1672, February 2027</i>
    <div class="links">
      <a href="https://ieeexplore.ieee.org/document/11831637" target="_blank">Paper</a>
      <a href="https://jaycho01.github.io/hand-adaptation/" target="_blank">Project Page</a>
    </div>
    <span class="note">* Equal contribution</span>
  </div>
</div>

<div class="pub">
  <div class="pub-thumb">
    <img src="files/pixel2catch.gif" alt="Pixel2Catch">
  </div>
  <div class="pub-body">
    <span class="pub-title">Pixel2Catch: Multi-Agent Sim-to-Real Transfer for Agile Manipulation with a Single RGB Camera</span><br>
    <b>Seongyong Kim</b>, Junhyeon Cho, Kang-Won Lee, Soo-Chul Lim<br>
    <i>IEEE Robotics and Automation Letters, vol. 11, no. 8, pp. 9287–9294, August 2026</i>
    <div class="links">
      <a href="https://ieeexplore.ieee.org/document/11563623" target="_blank">Paper</a>
      <a href="https://seongdrgn.github.io/pixel2catch/" target="_blank">Project Page</a>
      <a href="https://www.youtube.com/watch?v=kV10T-2zh5w" target="_blank">Video</a>
      <a href="https://github.com/seongdrgn/pixel2catch-github" target="_blank">Code</a>
    </div>
  </div>
</div>

<div class="pub">
  <div class="pub-thumb">
    <img src="files/progressive_policy_learning.gif" alt="Progressive Policy Learning">
  </div>
  <div class="pub-body">
    <span class="pub-title">Progressive Policy Learning: A Hierarchical Framework for Dexterous Bimanual Manipulation</span><br>
    Kang-Won Lee, Jung-Woo Lee, <b>Seongyong Kim</b>, Soo-Chul Lim<br>
    <i>Mathematics 2025, 13(22), 3585</i>
    <div class="links">
      <a href="https://www.mdpi.com/2227-7390/13/22/3585" target="_blank">Paper</a>
      <a href="https://www.youtube.com/watch?v=PXLsaaZMp6w" target="_blank">Video</a>
    </div>
  </div>
</div>

<div class="pub">
  <div class="pub-thumb">
    <img src="files/video_prediction_result.gif" alt="Scene Prediction">
  </div>
  <div class="pub-body">
    <span class="pub-title">Prediction of Delay-Free Scene for Quadruped Robot Teleoperation: Integrating Delayed Data with User Commands</span><br>
    Seunghyeon Ha*, <b>Seongyong Kim*</b>, Soo-Chul Lim<br>
    <i>IEEE Robotics and Automation Letters, vol. 10, no. 3, pp. 2846–2853, March 2025</i><br>
    <i>IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS 2025)</i> <span class="tag">Oral &amp; Poster</span>
    <div class="links">
      <a href="https://ieeexplore.ieee.org/document/10857415" target="_blank">Paper</a>
      <a href="https://seongdrgn.github.io/scene-prediction-quadruped/" target="_blank">Project Page</a>
      <a href="https://www.youtube.com/watch?v=wL9UEJnq53s" target="_blank">Video</a>
      <a href="files/IROS2025_Poster.pdf" target="_blank">Poster</a>
    </div>
    <span class="note">* Equal contribution</span>
  </div>
</div>

<div class="pub">
  <div class="pub-thumb">
    <img src="files/array_tactile.gif" alt="Array Tactile">
  </div>
  <div class="pub-body">
    <span class="pub-title">Effects of Sensing Tactile Arrays, Shear Force, and Proprioception of Robot on Texture Recognition</span><br>
    Jung-Hwan Yang, <b>Seongyong Kim</b>, Soo-Chul Lim<br>
    <i>Sensors 23, no. 6: 3201</i>
    <div class="links">
      <a href="https://www.mdpi.com/1424-8220/23/6/3201" target="_blank">Paper</a>
      <a href="https://www.youtube.com/watch?v=l--EEY5fy4g" target="_blank">Video</a>
    </div>
  </div>
</div>

## Awards

<div class="entry last">
  <div class="entry-date">2025</div>
  <div>
    <span class="entry-title">Best Paper Award</span>
    <div class="entry-sub">2025 Summer Conference of BK21FOUR AIMS Center<br>“Prediction of Delay-Free Scene for Quadruped Robot Teleoperation: Integrating Delayed Data with User Commands”</div>
  </div>
</div>

## Projects

<!-- To add the funding agency and your role, put this line under the project's entry-title:
    <div class="entry-sub">Funding agency · Role</div>
-->

<div class="entry">
  <div class="entry-date">Jul 2025 – Present</div>
  <div>
    <span class="entry-title">Development of Intelligent Autonomous Manipulation Technology for Humanoids with Reduced Dependency on Real-World Data</span> <span class="tag ongoing">Ongoing</span>
  </div>
</div>

<div class="entry">
  <div class="entry-date">Mar 2025 – Present</div>
  <div>
    <span class="entry-title">Robot Motion Generation AI based on Multimodal Vision/Tactile Information Driven by Language Model</span> <span class="tag ongoing">Ongoing</span>
  </div>
</div>

<div class="entry">
  <div class="entry-date">Aug 2024 – Dec 2024</div>
  <div>
    <span class="entry-title">Collecting Large-scale Robot Manipulation Data in Physical Environment</span>
    <div class="links">
      <a href="https://github.com/seongdrgn/Large-Scale-Robotic-Manipulation-Data-Collection" target="_blank">GitHub</a>
      <a href="https://www.aihub.or.kr/aihubdata/data/view.do?currMenu=115&topMenu=100&dataSetSn=71825" target="_blank">Dataset</a>
    </div>
  </div>
</div>

<div class="entry last">
  <div class="entry-date">2021 – 2023</div>
  <div>
    <span class="entry-title">Development of a High-performance Multimodal Electronic Skin Sensor of Hybrid-type and A Scalable Module for Robot Manipulation</span>
  </div>
</div>

## Presentations

<div class="entry">
  <div class="entry-date">2025</div>
  <div>
    <span class="entry-title">Prediction of Delay-Free Scene for Quadruped Robot Teleoperation: Integrating Delayed Data with User Commands</span> <span class="tag">Oral &amp; Poster</span>
    <div class="entry-sub">IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS)</div>
    <div class="links">
      <a href="files/IROS2025_Poster.pdf" target="_blank">Poster</a>
    </div>
  </div>
</div>

<div class="entry last">
  <div class="entry-date">2025</div>
  <div>
    <span class="entry-title">Multi-agent Reinforcement Learning for Catching Thrown Object using Pixel-wise Features</span> <span class="tag">Oral</span>
    <div class="entry-sub">Workshop in Robot Learning (KROS)</div>
  </div>
</div>

## Teaching Experience

<div class="entry">
  <div class="entry-date">Spring 2024, 2025</div>
  <div>
    <span class="entry-title">Introduction to Intelligent Robotics (MEC4100)</span>
    <div class="entry-sub">Teaching Assistant, Dongguk University</div>
  </div>
</div>

<div class="entry last">
  <div class="entry-date">Fall 2022, 2024</div>
  <div>
    <span class="entry-title">Dynamics (MEC2012)</span>
    <div class="entry-sub">Teaching Assistant, Dongguk University</div>
  </div>
</div>
