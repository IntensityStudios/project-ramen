# Project RAMEN — Photorealistic 3D Tonkotsu Ramen

**Live Interactive 3D Viewer (PC & Mobile):** https://intensitystudios.github.io/project-ramen/

[![Project RAMEN — Cycles Hero Render](./cycles_hero.jpg)](https://intensitystudios.github.io/project-ramen/)

An ultra-photorealistic Japanese Hakata tonkotsu ramen bowl modeled, textured, and shaded procedurally in **Blender 5.2.4 LTS**, rendered in **Cycles** (`AgX - Punchy`, OpenImageDenoise), and exported as a PBR **glTF 2.0 (`.glb`)** asset for real-time inspection in **Three.js WebGL**.

---

## Interactive Viewer Features
Open **https://intensitystudios.github.io/project-ramen/** on desktop or mobile to:
- **Orbit, Zoom & Pan** — Mouse drag / scroll / right-drag on PC, or 1-finger orbit & 2-finger pinch-zoom on mobile.
- **Camera Presets** — `Hero 3/4`, `Macro Detail`, `Top Plating`, `Ceramic Rim`, plus `Reset` (`R`).
- **Studio Lighting Rigs** — Switch between `Editorial Dark`, `Warm Izakaya`, and `Bright Studio`.
- **Cycles Comparison (`C`)** — Toggle directly to the path-traced Cycles Hero (`2560 × 1440`) and Close-Up Macro (`1920 × 1280`) renders.
- **Topology & Specs** — Inspect the live wireframe mesh and real-time WebGL telemetry.

---

## Close-Up Detail Render (Blender Cycles)

![Project RAMEN — Cycles Close-Up Macro](./cycles_closeup.jpg)

---

## Technical Highlights
- **Authoring:** Blender 5.2.4 LTS (headless Python procedural modeling + 35 custom PBR maps).
- **Ingredients Modeled:** Handcrafted dark Kuro-raku ceramic bowl, emulsified tonkotsu broth, 189 individually curved alkaline noodles, 3 sculpted rolled braised chashu pork slices, halved soy-marinated *ajitama* soft-boiled egg with jammy yolk, toasted nori sheets, 104 hollow chopped scallions (*negi*), julienned *kikurage*, 195 refractive golden aroma oil droplets, micro-bubbles, and toasted sesame seeds.
- **WebGL Export (`tonkotsu_ramen.glb`):** 18 meshes, 128,044 triangles, 15 PBR materials, 37 embedded WebP textures, Cycles-baked bowl AO (ORM), warm crevice noodle vertex AO, clearcoat glazes, and custom studio softbox PMREM lighting.

---

*Created by **Intensity Studios** — [Launch Interactive 3D Viewer](https://intensitystudios.github.io/project-ramen/)*
