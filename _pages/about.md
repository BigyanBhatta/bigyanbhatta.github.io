---
layout: about
title: About
permalink: /
subtitle: Computer Vision Researcher · Kathmandu, Nepal

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false

selected_papers: false # listed below instead, so that projects can follow them
social: true # includes social icons at the bottom of the page

announcements:
  enabled: false # no news section

latest_posts:
  enabled: false
---

I study how vision–language models understand 3D space. At NAAMII's PUSHVIC Lab (2025–2026), working with [Dr. Danda Pani Paudel](https://vision.insait.ai/people/danda-paudel/) (INSAIT, ETH Zürich) and [Prof. François Rameau](https://frameau.xyz) (SUNY Korea), I co-designed tasks for SceneBench, a hierarchical benchmark of 3D scenes accepted at 3DV 2027. Since September 2026, I have been testing independently whether multi-view models use the views beyond the first.

<style>
  .post article h2 { clear: both; }
  .post article h2 a { color: inherit; }
  #projects { margin-bottom: 1.5rem; }

  /* Desktop: start the photo level with the name, not below it */
  @media (min-width: 576px) {
    .post .profile { margin-top: -6rem; }
  }
</style>

<h2><a href="{{ '/publications/' | relative_url }}">Selected publications</a></h2>

{% include selected_papers.liquid %}

<h2 id="projects"><a href="{{ '/projects/' | relative_url }}">Projects</a></h2>

{% include projects.md heading="###" %}
