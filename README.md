<div align="center">

# STRATA Studio 3

### Imagine Earth. Create in 3D.

**Free, open-source, AI-assisted 3D terrain and cave modeling — directly in your browser.**

[![Launch live demo](https://img.shields.io/badge/Launch-Live%20Demo-087f8c?style=for-the-badge)](https://yashmgupta.github.io/strata-studio/)
[![Open studio](https://img.shields.io/badge/Open-3D%20Studio-c58a43?style=for-the-badge)](https://yashmgupta.github.io/strata-studio/studio.html)
[![MIT License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/yashmgupta/strata-studio?style=flat-square)](https://github.com/yashmgupta/strata-studio/stargazers)

**[Live demo](https://yashmgupta.github.io/strata-studio/) · [User guide](https://yashmgupta.github.io/strata-studio/guide.html) · [AI prompts](AI_PROMPTS.md) · [Releases](https://github.com/yashmgupta/strata-studio/releases)**

[![Maya Bay — procedural coastal landscape in STRATA Studio](assets/maya-bay.png)](https://yashmgupta.github.io/strata-studio/examples/maya-bay.html)

*Created by Yash Munnalal Gupta. No installation, subscription or mandatory API key.*

</div>

## What is STRATA Studio?

STRATA Studio is a browser-based procedural 3D geological modeling application for creating and exploring caves, mountains, limestone cliffs and coastal landscapes. It combines volumetric sculpting, editable terrain generation and AI-assisted JSON scene plans with multi-format 3D exports.

Use it for creative landscape design, geology education, game environment prototyping, 3D art and experimental visualization. The core modeling workflow runs locally in the browser; optional external AI calls are not needed to create or export models.

## Interactive demos and free sample models

Click any preview to explore the model in 3D. Download a GLB for a compatible 3D application, or load the JSON project into STRATA to make your own version.

| Maya Bay, Thailand | Mount Kailash | Limestone cavern |
| :---: | :---: | :---: |
| [![Maya Bay](assets/maya-bay.png)](https://yashmgupta.github.io/strata-studio/examples/maya-bay.html) | [![Mount Kailash](assets/mount-kailash.png)](https://yashmgupta.github.io/strata-studio/examples/mount-kailash.html) | [![Limestone cavern](assets/limestone-cavern.png)](https://yashmgupta.github.io/strata-studio/examples/limestone-cavern.html) |
| Coastal karst, sandy shoreline and turquoise water | Snow-covered summit and layered rock | Volumetric underground passage network |
| [Live 3D demo](https://yashmgupta.github.io/strata-studio/examples/maya-bay.html) | [Live 3D demo](https://yashmgupta.github.io/strata-studio/examples/mount-kailash.html) | [Live 3D demo](https://yashmgupta.github.io/strata-studio/examples/limestone-cavern.html) |
| [GLB](https://yashmgupta.github.io/strata-studio/examples/maya-bay.glb) · [Project](examples/maya-bay.json) · [AI plan](prompts/maya-bay-plan.json) | [GLB](https://yashmgupta.github.io/strata-studio/examples/mount-kailash.glb) · [Project](examples/mount-kailash.json) · [AI plan](prompts/mount-kailash-plan.json) | [GLB](https://yashmgupta.github.io/strata-studio/examples/limestone-cavern.glb) · [Project](examples/limestone-cavern.json) · [AI plan](prompts/limestone-cavern-plan.json) |

These are artistic procedural reconstructions, not surveyed or satellite-derived replicas.

## Features

- **10 geological presets:** river caves, dry limestone, ice caves, lava tubes, sea caves, slot canyons, cenotes, alpine shafts, Maya Bay and Mount Kailash.
- **Volumetric sculpting:** raise, carve, smooth, flatten, paint and tunnel brushes; undo and redo.
- **Interactive exploration:** orbit, zoom, surface, inside and fly modes; relief maps, wireframe and adjustable cutaways.
- **Procedural controls:** seeds, resolution, palettes, passage parameters and water, where applicable.
- **AI-assisted workflow:** generate and exchange structured JSON plans with ChatGPT or other AI chats.
- **Project management:** editable JSON, file loading, autosave/recovery and shareable standalone HTML exports.
- **11 export options:** including GLB, OBJ, PLY, STL, DXF, SVG, CSV and PNG.
- **Local rendering:** WebGL and software-rendering fallback; no mandatory CDN dependency for the core engine.

## Quick start

1. [Launch STRATA Studio](https://yashmgupta.github.io/strata-studio/studio.html) in a modern desktop browser.
2. Choose a preset and click **CREATE PRESET**. Adjust generator settings if desired.
3. Drag to orbit and scroll to zoom. Use **FRAME** to reset the camera or **TOP** for an overhead view.
4. Enable **SCULPT ON**, choose a brush and edit the terrain. Right-drag or Shift-drag to rotate.
5. Save your editable scene using **PROJECT** and reopen it using **LOAD**.
6. Select **EXPORT** and choose the format you need.

Chrome or Edge on desktop is recommended. See the [complete user guide](https://yashmgupta.github.io/strata-studio/guide.html).

## Create with AI — no API key required

```mermaid
flowchart LR
    A[Describe an idea] --> B[AI chat]
    B --> C[JSON plan]
    C --> D[STRATA Studio]
    D --> E[Sculpt and export]
```

1. Enter your location or concept in STRATA and click **BRIEF**.
2. Paste the generated prompt into ChatGPT or another AI chat. You can also attach `studio.html` for engine context.
3. Copy the returned JSON into **AI PLAN (JSON)**.
4. Click **APPLY PLAN**, then refine and export the generated scene.

Save your existing project first: applying an AI plan replaces the current scene.

### Example prompt

```text
Act as a geological 3D technical artist for STRATA Studio 3.
Create a tropical limestone cave with an underground river.
Use the following STRATA JSON schema and return only valid JSON.
Distinguish verified facts from artistic estimates. Do not invent sources.
Use an existing supported archetype; leave strokes empty if uncertain.
```

Provide the AI with this example plan structure (or use the built-in **BRIEF** for the full schema):

```json
{
  "notes": "Artistic procedural limestone cave",
  "sources": [],
  "recipe": {
    "name": "Tropical river cave",
    "seed": 4201,
    "arch": "river",
    "res": "standard",
    "surface": {"base": 13.5, "amp": 5},
    "cave": {"trunkR": 3.1, "depth": 10, "branches": 2, "chambers": 2, "water": 0.85, "crystals": 0},
    "palette": {"rock": "#8b8274", "mineral": "#d8d4c4", "grass": "#3f5c33", "soil": "#6a5540"}
  },
  "strokes": []
}
```

More templates, allowed parameters and ready-to-use plans: **[AI prompt library](AI_PROMPTS.md)**.

The built-in research library is offline, not live web search. Optional API integration uses your own compatible endpoint and key, can incur charges and may be limited by browser CORS. Never commit credentials. Manual copy/paste is the recommended public-site workflow.

## Export formats

| Format | Best use |
| --- | --- |
| **GLB (.glb)** | Recommended for colored 3D assets: mesh, normals, vertex colors and basic materials. |
| OBJ | Mesh and normals; vertex colors depend on importer support. |
| PLY | Colored mesh with vertices, normals and triangle faces. |
| STL | Geometry-only 3D printing workflow; check and repair topology first. |
| DXF | CAD triangles and cave centerline where available. |
| SVG | Procedural relief, cave plan or longitudinal section. |
| CSV | Cave centerline or Maya Bay generator height grid, where available. |
| PNG | Rendered viewport screenshot. |
| JSON | Editable recipe, brush edits and scene settings. |
| HTML viewer | Interactive standalone scene for sharing. |
| HTML editor | Standalone editable scene. |

**Blender:** Choose File → Import → glTF 2.0, select your GLB, and use Material Preview to see the colors. The current exporter uses vertex colors, not UV-mapped image textures. GLB/OBJ/PLY include visible Maya Bay water; STL/DXF export terrain only.

## Run locally or self-host

No build step or package installation is required for the studio. Download or clone the repository and open `index.html` in a compatible browser, or serve it locally:

```bash
git clone https://github.com/yashmgupta/strata-studio.git
cd strata-studio
python -m http.server 8000
```

Open [http://localhost:8000/](http://localhost:8000/) in your browser. Python is only needed for this optional local server. Clipboard and browser storage behavior may vary when opening files directly.

To self-host with GitHub Pages, fork or upload the repository and select **Settings → Pages → Deploy from a branch → main → /(root)**. Keep the directory structure intact, including `.nojekyll`.

## Current limitations and future direction

- Procedural terrain uses local model units and artistic approximations, not surveyed DEM, LiDAR or GIS data.
- Image texture baking, UV mapping and advanced PBR texture maps are not implemented yet.
- Mesh validation is advisory; printable watertight geometry is not guaranteed.
- The editor is desktop-oriented; fine resolution may require more processing time.

Potential future work: UV/PBR texture baking, DEM imports, expanded landscape presets, shareable remix links and a community asset gallery. These are proposed improvements, not current features or delivery commitments. See [release notes](RELEASE_NOTES.md) for validation details.

## Contribute and share

Artists, developers, educators and geology enthusiasts are welcome to contribute. If you find STRATA useful:

- [Star the repository](https://github.com/yashmgupta/strata-studio) to support discovery.
- [Report bugs or suggest features](https://github.com/yashmgupta/strata-studio/issues). Include browser, preset, reproduction steps and a screenshot if possible.
- Fork the repository and submit a pull request with improvements or example scenes. Include sources and permissions for any third-party assets; never include API keys.
- Share your creations with a link to the [live studio](https://yashmgupta.github.io/strata-studio/).

## License and acknowledgment

**Copyright © 2026 Yash Munnalal Gupta.**

STRATA Studio is released under the [MIT License](LICENSE). Personal, educational and commercial use, modification and redistribution are permitted, provided the copyright and license notices are retained as required by the license. See [NOTICE.md](NOTICE.md) for acknowledgments and optional third-party dependencies.

Suggested credit when sharing your creations (appreciated, not an extra license requirement):

> Created using STRATA Studio by Yash Munnalal Gupta — https://yashmgupta.github.io/strata-studio/

---

<div align="center">

**Imagine Earth. Create in 3D.**

[Launch the live demo](https://yashmgupta.github.io/strata-studio/) · [Open the studio](https://yashmgupta.github.io/strata-studio/studio.html) · [Star on GitHub](https://github.com/yashmgupta/strata-studio)

</div>
