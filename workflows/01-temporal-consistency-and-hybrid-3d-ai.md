# Workflow 01: Temporal Consistency & Hybrid 3D + AI Pipelines

## Problem
Raw text-to-video generations suffer from **character identity drift**, **background morphing**, **inconsistent lighting ratios**, and **unpredictable camera physics** when cut together into a multi-shot narrative.

## Production Solution
1. **Pre-Vis & Camera Lock (Blender / After Effects / 3ds Max):**
   - Block scene scale, camera focal length (e.g., `35mm` or `50mm`), and character blocking before touching generative models.
2. **Keyframe & Style Lock (Midjourney + ComfyUI):**
   - Generate or composite clean start/end reference frames with locked color palette and wardrobe descriptors.
3. **Controlled Image-to-Video (Runway / Kling / Veo 3.1):**
   - Drive motion from locked keyframes using explicit camera-vector verbs (*"slow 20cm dolly-in, locked horizon, 24fps filmic shutter"*).
   - Keep shot durations tight (`3s–5s` per generation) to minimize temporal decay.
4. **Compositing, Deflicker & Color Continuity (After Effects / DaVinci Resolve):**
   - Match black levels, film grain, and lens halation across AI and 3D plates so cuts feel unified.
