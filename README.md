# AI Video Production Workflows, Prompts & Multimodal QA

Production-tested SOPs, prompt engineering frameworks, and evaluation rubrics for **consistent generative AI video**, **4K super-resolution**, and **high-retention social pipelines**.

---

## End-to-End Hybrid Production Architecture

```mermaid
flowchart LR
    A[Creative Brief & Shot Bible<br/>Claude / Storyboard] --> B[3D Layout & Keyframes<br/>Blender · AE · Midjourney · ComfyUI]
    B --> C[Motion Synthesis<br/>Runway · Kling · Veo 3.1]
    C --> D[4K Recovery & Deflicker<br/>Topaz Video AI]
    D --> E[Voice & Sound Design<br/>ElevenLabs · -14 LUFS]
    E --> F[Final Compositing & Grade<br/>After Effects · Premiere · DaVinci]
```

---

## Contents

| Module | File | Focus |
|---|---|---|
| **Workflow 01** | [`01-temporal-consistency-and-hybrid-3d-ai.md`](./workflows/01-temporal-consistency-and-hybrid-3d-ai.md) | Eliminating identity drift, lighting flicker, and camera jumps across multi-shot AI narratives |
| **Workflow 02** | [`02-4k-super-resolution-and-face-recovery.md`](./workflows/02-4k-super-resolution-and-face-recovery.md) | Multi-pass Topaz Video AI upscaling & facial detail preservation benchmark |
| **Workflow 03** | [`03-high-retention-social-reels-and-local-asr.md`](./workflows/03-high-retention-social-reels-and-local-asr.md) | High-output short-form editing, local ASR captioning, and `-14 LUFS` mastering |
| **Prompt Pack** | [`cinematic-director-prompt-library.md`](./prompts/cinematic-director-prompt-library.md) | Structured camera, lens, lighting ratio, and motion-vector prompt templates |
| **QA Rubric** | [`multimodal-ai-video-evaluation-taxonomy.md`](./qa-rubrics/multimodal-ai-video-evaluation-taxonomy.md) | 100-point production & RLHF error taxonomy for video/image/audio evaluation |
