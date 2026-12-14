---
name: motion-graphics-remotion
description: Use when the user wants to create motion graphics, animated titles, lower thirds, explainer animations, data-driven or templated videos in code. Builds videos with Remotion (React) and renders them to MP4.
---

# Motion Graphics with Remotion

Remotion renders React components frame by frame into video. Every visual is a function of the current frame, so animations are deterministic and easy to template.

## Setup

```bash
npx create-video@latest my-video   # choose "Blank" or "Hello World"
cd my-video && npm run dev          # opens Remotion Studio for live preview
```

Requires Node 18+. Render with:
```bash
npx remotion render <CompositionId> out/video.mp4
npx remotion render <CompositionId> out/video.mp4 --props='{"title":"Hello"}'
npx remotion still <CompositionId> out/frame.png --frame=30
```

## Core concepts

```tsx
import {AbsoluteFill, useCurrentFrame, useVideoConfig, interpolate, spring, Sequence, Easing} from 'remotion';

export const Title: React.FC<{text: string}> = ({text}) => {
  const frame = useCurrentFrame();
  const {fps} = useVideoConfig();

  const scale = spring({frame, fps, config: {damping: 12, stiffness: 120}});
  const opacity = interpolate(frame, [0, 15], [0, 1], {extrapolateRight: 'clamp'});
  const y = interpolate(frame, [0, 20], [40, 0], {
    easing: Easing.out(Easing.cubic),
    extrapolateRight: 'clamp',
  });

  return (
    <AbsoluteFill style={{justifyContent: 'center', alignItems: 'center', background: '#0b0b10'}}>
      <h1 style={{color: 'white', fontSize: 120, opacity, transform: `translateY(${y}px) scale(${scale})`}}>
        {text}
      </h1>
    </AbsoluteFill>
  );
};
```

Register it in `src/Root.tsx`:
```tsx
<Composition id="Title" component={Title} durationInFrames={150} fps={30}
  width={1920} height={1080} defaultProps={{text: 'Hello'}} />
```

- `interpolate(frame, inputRange, outputRange, opts)` — map frames to values. Always clamp unless you want overshoot.
- `spring({frame, fps, config})` — natural physics motion, 0→1.
- `<Sequence from={30} durationInFrames={60}>` — time-offset children (their `useCurrentFrame()` starts at 0).
- `<Series>` — play sequences back-to-back.
- `<Video src={staticFile('clip.mp4')} />`, `<Audio />`, `<Img />` — media layers (put assets in `public/`).
- `@remotion/transitions` — `TransitionSeries` with `fade()`, `slide()`, `wipe()`.

## Common motion-graphics patterns

- **Lower third**: bar slides in with `spring`, text fades in 5 frames later, both reverse 20 frames before the end using `interpolate(frame, [dur-20, dur], [1, 0])`.
- **Staggered text**: split into words/letters; each item's animation uses `frame - i * 3`.
- **Kinetic typography**: animate `scale`, `letterSpacing`, `rotate` per word synced to audio timestamps.
- **Counters / data viz**: `Math.round(interpolate(frame, [0, 60], [0, value]))`; drive charts from JSON props.
- **Logo reveal**: SVG `strokeDashoffset` interpolated from path length to 0, then fill fades in.
- **Templated batches**: pass different `--props` per render, or use `@remotion/renderer`'s `renderMedia()` in a Node script for many variants.

## Format presets

| Use | Size | fps |
|---|---|---|
| YouTube / landscape | 1920×1080 | 30 or 60 |
| Reels / TikTok / Shorts | 1080×1920 | 30 |
| Square feed | 1080×1080 | 30 |
| 4K | 3840×2160 | 30 |

## Guidelines

- Keep all animation driven by `frame` — no `setTimeout`, CSS transitions, or `Math.random()` without a seed (use `random('seed')` from remotion).
- Load fonts with `@remotion/google-fonts` so renders match the preview.
- Use easing; linear motion looks mechanical. Ease-out for entrances, ease-in for exits.
- Hold important text on screen ≥ 1.5s per line so it can be read.
- Keep safe margins (~5–10%) so platform UI doesn't cover text on vertical video.
- Render a still at key frames to verify layout before a full render.
- Remotion has its own license: free for individuals and small companies; check remotion.dev/license for larger teams.
