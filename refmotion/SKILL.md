---
name: refmotion
description: RefMotion pipeline — turn a reference video's style into a new motion-graphics video with your own script, AI voice, SRT timing, and clearly audible SFX. Use when the user gives a reference video and wants a new video in that style, or says "RefMotion".
---

# RefMotion

Reference + Motion: extract a reference video's style, then produce a brand-new
motion-graphics video in that style with your own content.

## Inputs (4)

1. **Skill mention** — name the installed skills (no zip re-send needed):
   `reverse-video`, `video-shotcraft`, `remotion-best-practices`,
   `remotion-markup`, `remotion-captions`, `motion-art-direction`,
   `animation-principles`, `beat-sync-editing`
2. **Audio** — narration as the master clock (e.g. Gemini TTS)
3. **SRT** — exact text + timing; scenes lock to cue boundaries
4. **Reference video** — animation movement, transitions, pace, caption style

Optional: logo/product images, aspect ratio, brand colours.

## Setup check (run first, every new machine)

Before building, check what exists and install what is missing
(ask the user before large installs; report sizes):
- `node -v` / `npm -v` — missing? Install Node LTS (Homebrew `brew install node`
  on Mac, official installer on Windows). Without Node, fall back to
  headless-Chrome HTML frame rendering.
- `ffmpeg -version` — missing? `brew install ffmpeg` / winget.
- Motion skills in the agent's skills folder — missing? Clone:
  remotion-dev/skills, Vincentwei1021/video-shotcraft,
  iart-ai/motion-design-skills (copy each skill folder in, exclude .git).
- SFX pack (Wyzowl CC0) and BGM — missing? Download free-licence packs;
  never synthesize SFX.
- Noto Sans Myanmar font — check system fonts; download from Google Fonts if absent.
Report: found / installed / still missing, with versions.

## Pipeline

1. **Extract** — from the reference: audio (ffmpeg), scene timings → SRT.
   Exclude TikTok outro/watermark (usually last ~3s + chime + silence).
2. **Script** — write to the target duration (~150 Burmese words ≈ 50s).
3. **Voice** — Gemini 3.8 Flash TTS, voice "Leda" (Google AI Studio).
   Build the SRT from narration pauses (silence detection), not evenly spaced.
4. **Teardown** — `reverse-video` frame-by-frame: palette hex, fonts,
   card style, easing curves, cursor choreography, transition types.
5. **Build** — Remotion (Node) composition, frame-driven animation only
   (`useCurrentFrame`/`interpolate`/`spring`, zero CSS transitions).
   Deterministic seeded PRNG for charts. Burmese text: Noto Sans Myanmar.
   Render at 1920×1080 (1024×576 looks blurry full-screen).
6. **SFX** — real free-licence SFX only (Wyzowl CC0 pack), never synthesized.
   Typing sounds in 2–3 hero moments only, not everywhere.
   Row/card pop-ups: staggered pop + tick, checkmark ding, pitch rising per row.
7. **Verify** — ffprobe duration/res/fps, loudness -14 LUFS, true peak ≤ -1.5 dBTP,
   stills of every scene, Burmese tofu check, SRT sync, narration line-by-line
   (no truncation — trim only leading/trailing silence).

## SFX levels (learned the hard way)

Narration masters hot; Wyzowl files are quiet. Calibrate per group against
raw peaks or SFX disappear on laptop speakers:
- Typing: ~-17 to -19 dB under voice (clearly audible)
- Pops/ticks: +10 dB above naive offsets; dings/chimes hotter
- Sidechain-duck SFX bus under narration; limiter + 2-pass loudnorm to -14 LUFS

## Rules

- One heavy job at a time on fanless/low-RAM machines (voice → render sequential).
- Illustrative numbers in visuals must be labelled/replaced before publishing.
- BGM: real free-licence tracks, ducked under narration; check attribution
  (e.g. Kevin MacLeod CC BY 4.0 needs credit).
- Do not copy the reference's branding, watermark, or outro.
