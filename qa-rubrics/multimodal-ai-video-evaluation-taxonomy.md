# Multimodal AI Video Evaluation & Error Taxonomy (100-Point Rubric)

Framework for evaluating **Text-to-Video, Image-to-Video, and Multimodal AI deliverables** in production QA and RLHF/model-evaluation workflows.

| Category | Weight | What It Measures | Common Failure Modes |
|---|---|---|---|
| **1. Temporal Stability** | 25 pts | Frame-to-frame coherence of textures, edges, and backgrounds | Flickering, texture swimming, background hallucination |
| **2. Identity & Anatomy** | 25 pts | Consistency of faces, hands, limbs, and brand logos | Morphing facial features, extra fingers, distorted typography |
| **3. Physics & Motion** | 20 pts | Gravity, momentum, fluid/cloth dynamics, contact shadows | Floating feet, weightless objects, unnatural acceleration |
| **4. Prompt & Optics Fidelity** | 15 pts | Adherence to camera move, lens, lighting, and subject actions | Ignored camera direction, wrong lighting mood |
| **5. Audio-Visual Sync** | 15 pts | Lip-sync, SFX timing, loudness compliance (`-14 LUFS`) | Desynced speech, clipping, abrupt audio cuts |

## Severity Triage
- **Blocker (Reject / Re-generate):** Identity break, severe anatomical glitch, unreadable hero brand text, or audio desync > 120ms.
- **Fixable in Post (Accept with Compositing):** Minor flicker (fixable via deflicker/blend), slight color drift (fixable in DaVinci Resolve), or edge artifacts (cleanable via AE roto/mask).
