# Workflow 02: 4K Super-Resolution & Facial Detail Recovery

<p align="center">
  <img src="../assets/comparar_final.png" alt="Topaz Video AI Face Recovery Benchmark" width="100%" />
</p>

## Benchmark Overview
When integrating generative AI clips (`720p`/`1080p`) with live-action camera plates or preparing giant-screen event deliverables, naive upscaling creates waxy skin or ringing artifacts.

## Multi-Pass Pipeline
1. **Pre-Clean & De-Artifacting:** Remove macroblocking and generative shimmer before upscaling.
2. **Model Selection & Blending:** Compare detail recovery (`Proteus` / `Artemis` / `Iris` face-aware passes) against raw source plates on A/B split frames.
3. **Micro-Grain Re-Introduction:** Add subtle unified 35mm grain in DaVinci Resolve / After Effects post-upscale so skin and foliage match native camera footage.
