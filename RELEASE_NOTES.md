# STRATA Studio 3 — public package

Based on the Maya Bay edition, with ten presets and eleven existing export options. This release adds a static gallery, three sample projects/viewers/GLBs, documentation, AI prompt templates, copyright notices, and an MIT license. The built-in BRIEF now documents both terrain-only presets and the actual plan schema, and optional API submission prompts for confirmation.

## Validation

- Headless Chromium (software rendering): editor startup, three JSON project loads, three interactive viewers, GLB export, Maya Bay AI plan application. No page JavaScript errors observed.
- GLB headers, file lengths, COLOR_0 attributes and copyright metadata inspected for all three sample assets.
- Relative gallery/document links checked against package paths.
- Direct file navigation is restricted in the test environment, so HTML was loaded into Chromium for the renderer tests. Actual GitHub Pages deployment, optional external AI requests, WebGL hardware rendering, and importing the exported models into external 3D software were not tested for this release.

## Known limitations

No measured geographic datasets, UV or image texture baking, or guaranteed watertight printable topology. Desktop editor recommended. Offline research is not live web search.
