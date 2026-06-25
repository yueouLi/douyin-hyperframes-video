---
name: douyin-hyperframes-video
description: Build Douyin/Xiaohongshu-style short videos and reusable motion assets as HyperFrames HTML compositions. Use when Codex needs to turn a Chinese short-video script, educational explainer, branded social ad, subtitle-timed narration, or small Douyin-style motion effect into deterministic HyperFrames HTML and renderable MP4; especially for 9:16 effects, 16:9 knowledge videos, GSAP timelines, B-roll overlays, number-card transitions, and branded subtitle bars.
---

# Douyin HyperFrames Video

Use this skill to create short-form social video compositions in HyperFrames using the local Douyin effects/templates bundled here. Pair it with the `hyperframes`, `hyperframes-cli`, and `gsap` skills when authoring, previewing, linting, or rendering the composition.

## Resource Map

- `assets/effects/spinner/index.html`: 9:16 loading spinner, 720x1280, 5s, GSAP timeline.
- `assets/effects/typing/index.html`: 9:16 Chinese typing reveal, 720x1280, 5s.
- `assets/effects/sineball/index.html`: 9:16 bouncing ball along sine path, 720x1280, 6s.
- `assets/effects/sailboat/index.html`: 9:16 composition-guide/sailboat reveal, 720x1280, 6s.
- `assets/shilao-template/index.html`: 16:9 branded explainer template, 1920x1080, 50s, B-roll tracks, number cards, subtitle bars.
- `assets/shilao-template/subtitles.srt`: example timing/script for the branded explainer.
- `assets/shilao-template/assets/logo.jpg`: example brand logo asset.
- `references/shilao-design.md`: read when using or adapting the branded explainer style.

Do not copy prior render outputs, `.thumbnails`, `.DS_Store`, or `renders/` from source projects into new work. Generate fresh renders from the edited composition.

The bundled shilao template intentionally does not include `clip1.mp4`, `clip2.mp4`, or `clip3.mp4`; supply user footage with those names, update the `<video src>` paths, or remove the B-roll tracks. The templates load GSAP and Noto Sans SC from CDNs; if rendering in a restricted/offline environment, vendor those dependencies or adapt to local assets before final render.

## Choose The Starting Point

- For a full knowledge/explainer video: start from `assets/shilao-template/index.html` and read `references/shilao-design.md`.
- For a standalone motion asset or transition: start from one of `assets/effects/*/index.html`.
- For a new style using the same engineering pattern: borrow only the deterministic HyperFrames/GSAP structure, not the brand visuals.

## Full Video Workflow

1. Create a project folder for the user’s video.
2. Copy `assets/shilao-template/index.html`, `subtitles.srt`, and needed assets into it.
3. Replace copy in both the visible scene blocks and caption blocks. Keep `data-start`, `data-duration`, and `data-track-index` coherent.
4. Replace B-roll files (`clip1.mp4`, etc.) or remove B-roll tracks if no footage is provided.
5. Preserve or intentionally update the persistent brand overlay. If using the "时老师" look, follow `references/shilao-design.md`.
6. Register a paused GSAP timeline on `window.__timelines["root"]` and make animation deterministic under HyperFrames seeking.
7. Run HyperFrames lint/inspect/preview/render as appropriate. Verify screenshots or rendered frames when layout matters.

## Effect Workflow

1. Copy the chosen effect folder from `assets/effects/` into the target project.
2. Edit text, colors, duration, and dimensions in `index.html`.
3. Keep `data-composition-id`, `data-width`, `data-height`, `data-start`, and `data-duration` aligned with the timeline.
4. Keep all animations on a paused GSAP timeline registered as `window.__timelines[compositionId]`.
5. Render with `npx hyperframes render --output <file>.mp4` from the effect folder or project root.

## HyperFrames Guardrails

- Prefer explicit scene timing with `data-start` and `data-duration`.
- Avoid CSS animations that continue independently of HyperFrames seeking unless adapted for deterministic seeking.
- Let GSAP own transforms for animated elements; avoid conflicting static `transform` CSS on the same elements.
- Use fixed dimensions for video compositions: 720x1280 for vertical effects, 1920x1080 for the shilao-style explainer.
- Keep subtitles large and high contrast. For Chinese social-video captions, use bottom subtitle bars or strong text shadows.
- For brand videos, maintain safe margins and persistent logo/series metadata unless the user asks to remove them.

## Common Commands

```bash
npx hyperframes preview --port 3461
npx hyperframes inspect
npx hyperframes render --output output.mp4
```

If dependencies are missing or rendering needs browser/model downloads, follow `hyperframes-cli` troubleshooting and request approval for network/install steps when required.
