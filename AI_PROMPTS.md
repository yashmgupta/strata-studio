# AI chat prompt library

Use **BRIEF** for a location-specific request or copy one of the prompts below. Manual copy/paste requires no API key.

## 1. Create a new scene

Copy into your AI chat and replace the concept. If desired attach `studio.html` so the chat can inspect the actual engine.

```
You are a geological 3D technical artist. Create a STRATA Studio 3 procedural
scene for [a tropical limestone cave with an underground river].
If browsing is available, use reliable sources; otherwise label claims
unverified. Do not invent citations or measured geometry. Return ONLY valid
JSON (no prose), following this example schema:
{
  "notes": "Known facts versus artistic estimates",
  "sources": [],
  "recipe": {
    "name": "Tropical river cave",
    "seed": 4201,
    "arch": "river",
    "res": "standard",
    "surface": {"base": 13.5, "amp": 5},
    "cave": {"trunkR": 3.1, "depth": 10, "branches": 2,
             "chambers": 2, "water": 0.85, "crystals": 0},
    "palette": {"rock": "#8b8274", "mineral": "#d8d4c4",
                "grass": "#3f5c33", "soil": "#6a5540"}
  },
  "strokes": []
}
Allowed arch: river, dry, ice, lava, sea, slot, cenote, shaft, maya, kailash.
Resolution: fast, standard, fine. Seed integer 0–999999.
Surface base 5–22, amp 0–8. Cave trunkR 0.9–4.5, depth 3–20,
branches 0–4, chambers 0–3, water 0–1, crystals 0 or 1.
Palette colours use #RRGGBB. Start with empty strokes if unsure.
For maya or kailash use the dedicated preset, no invented caves.
```

## 2. Modify a recipe

```
Here is my STRATA Studio 3 project JSON: [paste JSON].
Create a NEW AI plan (recipe + strokes) based on its recipe. Change the
palette to cool grey limestone and reduce water. Preserve seed and arch.
Keep strokes empty unless I describe an edit. Return only valid JSON with
notes, sources, recipe, strokes. Do not claim to preserve prior brush edits.
```

## 3. Cave-wall detail

```
Using this STRATA recipe [paste recipe], return a valid AI plan JSON with
recipe unchanged and a few conservative wall paint or smooth edits.
Example stroke: {"tool":"paint","distance":5,"angle":90,"radius":1.2,
"strength":0.5,"repeat":1,"tint":"#bca98e"}.
Distance follows the newly generated main cave passage. Angle: 0 ceiling,
90 right wall, 180 floor, 270 left wall. Start with small edits and do not
pretend to know exact wall geometry.
```

## 4. Ready-to-paste terrain plans

- [Maya Bay](prompts/maya-bay-plan.json)
- [Mount Kailash](prompts/mount-kailash-plan.json)
- [Limestone cavern](prompts/limestone-cavern-plan.json)

These are working plan examples, not measured models. Dedicated Maya Bay and Kailash generators have fixed broad silhouettes. Cave distance/angle strokes do not work for terrain-only presets. Optional `p: [x,y,z]` overrides path coordinates (local units, Y up), but may miss the surface. Prefer manual sculpting when exact positions are unknown.

## Schema reference

Top level: `recipe`, optional `notes`, `sources` (real HTTP(S) URLs), `strokes`. Name is `recipe.name`. Plan tools: raise, carve, smooth, flatten, paint, tunnel. Radius 0.3–6, strength 0–1, repeat 1–8, tint hex. Values clamp; zero strength uses the parser's default, so omit no-op strokes. Tunnel orientation depends on the camera. The `crystals` field is accepted for compatibility, not a guaranteed crystal-decoration generator.

Saved project stroke keys differ: `t`, `p`, `n`, `r`, `s`, optional `d`, `tint`. Use LOAD for projects and APPLY PLAN for plans. Applying a plan replaces the current scene; save PROJECT first. Verify all sources. Never send credentials in a chat prompt.
