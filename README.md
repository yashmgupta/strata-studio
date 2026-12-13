# STRATA Studio 3 — Terrain & Caverns

**Yash Munnalal Gupta · MIT License · Free to use**

A browser-based procedural 3D geological sculpting studio. Create caves, mountains and coastal landscapes, sculpt volumetric rock, and exchange AI-generated JSON plans. No installation, build step or required API key.

![Maya Bay sample](assets/maya-bay.png)

## Quick start

1. Open [index.html](index.html) for the gallery, or [studio.html](studio.html) directly in a modern desktop browser (Chrome or Edge recommended).
2. Choose a preset and click **CREATE PRESET**. Adjust Generator Settings or resolution.
3. Drag to orbit; scroll to zoom. **FRAME** resets view; **TOP** shows the relief from above.
4. Turn **SCULPT ON**, choose a brush and drag on the model. Right-drag or Shift-drag rotates. Undo and redo are available for brush edits.
5. Use **PROJECT** to save editable JSON, **LOAD** to reopen it, and **EXPORT** to download other formats. Save before replacing the scene.

For local HTTP hosting, run `python -m http.server 8000` in this directory and open `http://localhost:8000/`. Direct HTML opening also works with the local renderer; clipboard and storage behavior vary by browser. The gallery is responsive, but the editor is desktop-oriented.

## Example library

| Scene | Interactive viewer | Editable project | 3D asset | AI plan |
|---|---|---|---|---|
| Maya Bay | [View](examples/maya-bay.html) | [JSON](examples/maya-bay.json) | [GLB](examples/maya-bay.glb) | [Plan](prompts/maya-bay-plan.json) |
| Mount Kailash | [View](examples/mount-kailash.html) | [JSON](examples/mount-kailash.json) | [GLB](examples/mount-kailash.glb) | [Plan](prompts/mount-kailash-plan.json) |
| Limestone cavern | [View](examples/limestone-cavern.html) | [JSON](examples/limestone-cavern.json) | [GLB](examples/limestone-cavern.glb) | [Plan](prompts/limestone-cavern-plan.json) |

Download a project and load it in the editor to modify it. GitHub repository file previews do not run the HTML app; use the published GitHub Pages site or a local browser.

## AI chat — no API key needed

Enter a location or concept, click **BRIEF**, and paste the copied prompt into ChatGPT or another AI chat. Copy the returned JSON into **AI PLAN (JSON)** and click **APPLY PLAN**. This replaces the current scene. See [AI_PROMPTS.md](AI_PROMPTS.md) for templates and schema and [guide.html](guide.html) for the user guide.

Offline research is a built-in reference library, not live search. Optional direct AI calls require a compatible chat-completions endpoint, model and your own key. They send the prompt and key directly to that endpoint, may incur charges, may fail due to CORS, and do not automatically browse. Prefer manual copy/paste on a public site. Never commit credentials or publish private project data.

## Export formats

| Format | Use / limitation |
|---|---|
| GLB | Recommended for Blender and compatible engines: mesh, normals, vertex RGB and basic material. No UVs or image textures. |
| OBJ | Mesh, normals and vertex colour extension (importer-dependent); no MTL or image textures. |
| PLY | Coloured vertices, normals and faces. |
| STL | Geometry only; inspect and repair topology before printing. |
| DXF | CAD triangles and cave centerline when available. |
| SVG | Procedural relief or cave plan/longitudinal section; not measured survey. |
| CSV | Cave centerline or Maya Bay generator height grid, not surveyed data. Kailash has no cave centerline. |
| PNG | Rendered viewport screenshot. |
| JSON | Editable recipe, stroke log, camera and scene settings. |
| HTML viewer | Standalone interactive read-only scene. |
| HTML editor | Standalone editable scene. |

GLB/OBJ/PLY include visible Maya Bay water; STL/DXF export terrain only. Cutaway is a viewing tool, not a destructive edit. Mesh Check is advisory. Scene dimensions are local model units; bay and mountain models are scaled artistic studies, not DEM/lidar/survey reconstructions. In Blender choose File → Import → glTF 2.0 and Material Preview to see vertex colours.

## License and acknowledgment

Copyright (c) 2026 Yash Munnalal Gupta. [MIT License](LICENSE). Free for personal, educational and commercial use, modification and redistribution with the copyright and license notice retained. Suggested credit: **Created using STRATA Studio by Yash Munnalal Gupta.** See [NOTICE.md](NOTICE.md) for acknowledgments and optional third-party dependencies.
