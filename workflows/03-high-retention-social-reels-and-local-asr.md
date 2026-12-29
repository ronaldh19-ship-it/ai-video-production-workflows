# Workflow 03: High-Retention Social Reels & Local ASR Pipeline

Used in daily social production (including high-reach Instagram accounts `@kilometro_internacional`, `@kilometro_internacional2.0`, and `@flytravelgoo`).

## 5-Stage Pipeline
1. **Hook Engineering (0.0s–2.5s):** Immediate visual contrast, motion interrupt, or bold on-screen thesis.
2. **Dead-Air Removal & Pacing:** Automated silence detection (`FFmpeg silencedetect`) + tight J/L cuts every `2.0s–3.5s`.
3. **Local ASR Subtitling:** Fast word-level transcription with manual QA pass for brand names and idioms.
4. **Motion & AI B-Roll Inserts:** Keyframed callouts, zooms, or targeted Runway/Kling B-roll layers.
5. **Delivery Mastering:** Export `1080x1920` H.264 with EBU R128 loudness normalized to **`-14 LUFS`** (`-1.5 dBTP`).
