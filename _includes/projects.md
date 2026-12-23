<style>
  /* Every project after the first starts with a line and some air */
  .project-demo ~ h2, .project-demo ~ h3 { margin-top: 3.5rem; padding-top: 3rem; border-top: 1px solid var(--global-divider-color); }
  .project-subtitle { color: var(--global-text-color-light); }
  .project-demo { margin: 1.25rem 0; }
  .project-demo video { display: block; width: 100%; height: auto; border-radius: 4px; }
  .project-demo figcaption { margin-top: 0.5rem; font-size: 0.875rem; color: var(--global-text-color-light); }
</style>

{{ include.heading | default: '##' }} 1. HolonSplat

<p class="project-subtitle">Hierarchical language fields for 3D Gaussian Splatting · 2026 – present</p>

<figure class="project-demo">
  <video autoplay loop muted playsinline width="1280" height="720" poster="{{ '/assets/video/holonsplat.jpg' | relative_url }}" aria-label="HolonSplat demo: text searches in a 3D apartment highlight the dining chairs, the wine cabinet, the dining area, an armchair, the TV area and the whole room">
    <source src="{{ '/assets/video/holonsplat.mp4' | relative_url }}" type="video/mp4">
  </video>
  <figcaption>Scene from the <a href="https://huggingface.co/datasets/spatialverse/InteriorGS">InteriorGS</a> dataset.</figcaption>
</figure>

A chair is complete in itself, yet part of a dining set, which is part of a room. Arthur Koestler called such things *holons*: wholes and parts at once. HolonSplat searches a 3D scene the same way: ask for a chair, the dining area or the whole room.

Each Gaussian is linked to its place in the scene's SceneBench hierarchy of objects, groups, zones and rooms. A query is compared with the text descriptions at the chosen level, so no per-scene training is needed.

{{ include.heading | default: '##' }} 2. EditScene

<p class="project-subtitle">Object-level editing of 3D Gaussian Splatting scenes · 2026 · <a href="https://github.com/BigyanBhatta/EditScene">Code</a></p>

<figure class="project-demo">
  <video autoplay loop muted playsinline width="1280" height="720" poster="{{ '/assets/video/editscene.jpg' | relative_url }}" aria-label="EditScene demo: an armchair is copied, turned and moved in an apartment, then a cafe stool is painted and enlarged and its neighbour removed">
    <source src="{{ '/assets/video/editscene.mp4' | relative_url }}" type="video/mp4">
  </video>
  <figcaption>Scenes from the <a href="https://huggingface.co/datasets/spatialverse/InteriorGS">InteriorGS</a> dataset.</figcaption>
</figure>

Pick an object in a 3D scene, then copy, turn, move, repaint, resize or remove it. Whatever rests on it comes along, and the floor it leaves behind is filled in.

Edits act directly on the Gaussians, with no training and no generative model. Where two objects touch, position, colour and orientation decide which Gaussians belong to which.
