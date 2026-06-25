# 时老师® 升学品牌 — Video Design System

## Palette

| Token      | Value                     | Usage                     |
|------------|---------------------------|---------------------------|
| bg         | #0d0d0d                   | Video background          |
| fg         | #ffffff                   | Primary text              |
| accent     | #f5c518                   | Brand yellow — numbers, tags, highlights |
| muted      | rgba(255,255,255,0.68)    | Body / secondary text     |
| grid       | rgba(245,197,24,0.10)     | Background grid lines     |
| sub-bar    | rgba(13,13,13,0.85)       | Subtitle bar background   |

## Typography

| Role            | Family                         | Weight | Size    |
|-----------------|--------------------------------|--------|---------|
| Headline        | Noto Sans SC, PingFang SC      | 900    | 64–72px |
| Body            | Noto Sans SC, PingFang SC      | 400    | 24–28px |
| Tag / label     | Noto Sans SC, PingFang SC      | 700    | 15–17px |
| Subtitle bar    | Noto Sans SC, PingFang SC      | 700    | 28–30px |
| Series title    | Noto Sans SC, PingFang SC      | 300    | 19px    |
| Number card     | Impact, Arial Black            | 900    | 300–340px |

## Brand Frame (persistent overlay)

- **Top-left**: 时老师 logo image — 70×70px, border-radius 6px
- **Top-center**: Series title "升学指南" — weight 300, letter-spacing 0.15em
- **Top-center** (below title): 60px yellow accent line, opacity 0.35
- **Top-right**: "注：视频部分素材仅供参考" — 11px, opacity 0.45

## Grid

- Background: #0d0d0d
- Grid cell: 46×46px
- Grid color: rgba(245, 197, 24, 0.10)

## Video Specs

- Resolution: 1920×1080 (16:9)
- Frame rate: 30fps

## Scene Structure

1. **Content scene** — grid bg + brand overlay + yellow tag + headline + body + subtitle bar
2. **Number transition card** — grid bg (track 0 shows through) + centered big yellow number + brand overlay on top

## Do NOT

- Use white/light backgrounds
- Use purple, cyan, or blue as accent
- Add text shadows (number card glow is the only exception)
- Remove the brand overlay at any point
- Use serif fonts for content text
