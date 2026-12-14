---
name: video-edit-planning
description: Use when the user wants help planning or structuring a video edit — rough cuts, edit decision lists (EDL), shot lists, pacing, b-roll plans, repurposing long videos into short clips, or platform export specs for YouTube, TikTok, Reels, Shorts, LinkedIn.
---

# Video Edit Planning

Turn raw footage and a goal into a concrete edit plan, then hand off to `ffmpeg-video-editing`, `captions-subtitles`, or `motion-graphics-remotion` to execute.

## 1. Clarify the brief

Pin down: platform(s), target length, audience, tone, hook, call to action, available footage/assets, brand fonts/colors, and deadline. If a transcript exists (or can be made with Whisper), work from it — it's the fastest way to find the story.

## 2. Structure

Short-form (15–60s):
1. **Hook (0–3s)** — the most surprising line/visual first. No logos or intros.
2. **Context (3–10s)** — why it matters.
3. **Payoff** — the main value, broken into fast beats.
4. **CTA / loop** — end in a way that invites a rewatch or follow.

Long-form (YouTube):
1. Cold open / hook (≤ 30s), 2. Promise of what's coming, 3. Chapters with re-hooks every 60–90s, 4. Payoff, 5. End screen (last 5–20s).

## 3. Edit decision list

Produce a table the user (or ffmpeg) can follow:

| # | Source | In | Out | Content | Overlay / B-roll | Notes |
|---|---|---|---|---|---|---|
| 1 | interview.mp4 | 00:04:12.0 | 00:04:15.2 | "Nobody tells you…" | Title text | Hook |

For repurposing, find 3–5 self-contained moments (strong opinion, story, number, how-to) of 20–60s each from the transcript, and give timestamps.

## 4. Pacing rules of thumb

- Cut on action or on the breath; remove dead air, "um"s, and repeated takes.
- Short-form: visual change every 2–4s (cut, zoom punch-in, b-roll, text).
- Use J-cuts / L-cuts (audio leads or trails video) for smoother dialogue edits.
- Music: duck to ~-20 to -25 dB under speech; cut on beats for montages.
- Target loudness: **-14 LUFS** for YouTube/social streaming, -16 LUFS for podcasts, true peak ≤ -1 dBTP.

## 5. Export specs

| Platform | Aspect | Resolution | Max length (typical) | Notes |
|---|---|---|---|---|
| YouTube | 16:9 | 1920×1080 or 3840×2160 | — | H.264, high bitrate; add chapters |
| YouTube Shorts | 9:16 | 1080×1920 | 3 min | Keep text out of bottom 20% |
| TikTok | 9:16 | 1080×1920 | 10 min | Safe zone: avoid right ~15% and bottom ~20% |
| Instagram Reels | 9:16 | 1080×1920 | 3 min | Cover frame 1080×1920 (center 1080×1350 shows on grid) |
| Instagram feed | 4:5 | 1080×1350 | — | |
| LinkedIn | 1:1 or 4:5 | 1080×1080 / 1080×1350 | 10 min | Burn captions — most watch muted |
| X / Twitter | 16:9 or 1:1 | 1920×1080 / 1080×1080 | 2:20 (non-premium) | |

Platform limits change; tell the user to double-check current limits for anything critical.

## Output

Deliver: the brief summary, the structure, the EDL table, the list of overlays/graphics needed, and the export settings — then offer to execute each step.
