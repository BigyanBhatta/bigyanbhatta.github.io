---
layout: page
title: projects
permalink: /projects/
nav: true
nav_order: 3
---

<style>
  .project-subtitle { color: var(--global-text-color-light); }
  .project-demo { margin: 1.25rem 0; }
  .project-demo video { display: block; width: 100%; height: auto; border-radius: 4px; }
  .project-demo figcaption { margin-top: 0.5rem; font-size: 0.875rem; color: var(--global-text-color-light); }
</style>

## HolonSplat

<p class="project-subtitle">Hierarchical language fields for 3D Gaussian Splatting · 2026 – present</p>

<figure class="project-demo">
  <video autoplay loop muted playsinline width="1280" height="720" poster="{{ '/assets/video/holonsplat.jpg' | relative_url }}" aria-label="HolonSplat demo: text searches highlight a room, a dining area, a bed and chairs in a 3D apartment">
    <source src="{{ '/assets/video/holonsplat.mp4' | relative_url }}" type="video/mp4">
  </video>
  <figcaption>Four text searches in one apartment, from a whole room down to single chairs. Scene from the <a href="https://huggingface.co/datasets/spatialverse/InteriorGS">InteriorGS</a> dataset.</figcaption>
</figure>

HolonSplat searches a 3D scene by text at any level of detail: a single object, a group of objects, a functional area or a whole room. It ties each Gaussian to a node of the scene's annotated SceneBench hierarchy and keeps exact text features for every node, so no per-scene training is needed. On SceneBench referring expressions, it is about 1.8 times as accurate as my earlier version, which compressed those features with a per-scene autoencoder. An interactive viewer highlights the matches in 3D.

The name comes from *holon*, a word Arthur Koestler coined in 1967 from the Greek *holos* (whole) and the ending *-on* (a part, as in proton). A holon is a whole and a part at once. A chair is complete in itself, yet it belongs to a dining set, the set to a dining area, and the area to a room. Which one we see depends on how closely we look, so HolonSplat lets a search look at any level.
