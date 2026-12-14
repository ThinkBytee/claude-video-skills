---
name: ffmpeg-video-editing
description: Use when the user wants to cut, trim, join, resize, crop, speed up, convert, compress, or otherwise edit video/audio files from the command line. Covers FFmpeg recipes for common editing tasks, quality settings, and safe workflows.
---

# FFmpeg Video Editing

Edit video and audio with FFmpeg. Always inspect the input first, never overwrite the source, and prefer stream copy when no re-encode is needed.

## Workflow

1. **Check FFmpeg is installed**: `ffmpeg -version`. If missing, tell the user how to install it (`brew install ffmpeg` on macOS, `sudo apt install ffmpeg` on Debian/Ubuntu, `winget install ffmpeg` on Windows).
2. **Inspect the input** before editing:
   ```bash
   ffprobe -v error -show_entries format=duration:stream=codec_name,width,height,r_frame_rate,sample_rate -of default=nw=1 input.mp4
   ```
3. **Write to a new file** (e.g. `input_trimmed.mp4`). Never use the input path as the output.
4. **Verify the output** with `ffprobe` (duration, resolution, streams present).

## Core recipes

| Task | Command |
|---|---|
| Trim (fast, keyframe-accurate-ish) | `ffmpeg -ss 00:00:10 -to 00:00:25 -i in.mp4 -c copy out.mp4` |
| Trim (frame-accurate) | `ffmpeg -i in.mp4 -ss 00:00:10 -to 00:00:25 -c:v libx264 -crf 18 -preset medium -c:a aac out.mp4` |
| Convert to H.264 MP4 | `ffmpeg -i in.mov -c:v libx264 -crf 20 -preset medium -pix_fmt yuv420p -c:a aac -b:a 192k -movflags +faststart out.mp4` |
| Compress for web | `ffmpeg -i in.mp4 -c:v libx264 -crf 26 -preset slow -c:a aac -b:a 128k -movflags +faststart out.mp4` |
| Resize to 1080p (keep aspect) | `ffmpeg -i in.mp4 -vf "scale=-2:1080" -c:a copy out.mp4` |
| Crop to 9:16 (center) | `ffmpeg -i in.mp4 -vf "crop=ih*9/16:ih" -c:a copy out.mp4` |
| Change speed 2x | `ffmpeg -i in.mp4 -filter_complex "[0:v]setpts=0.5*PTS[v];[0:a]atempo=2.0[a]" -map "[v]" -map "[a]" out.mp4` |
| Extract audio | `ffmpeg -i in.mp4 -vn -c:a copy out.m4a` (or `-c:a libmp3lame -q:a 2 out.mp3`) |
| Replace audio | `ffmpeg -i video.mp4 -i music.mp3 -map 0:v -map 1:a -c:v copy -shortest out.mp4` |
| Mute | `ffmpeg -i in.mp4 -an -c:v copy out.mp4` |
| Fade in/out (1s) | `ffmpeg -i in.mp4 -vf "fade=t=in:st=0:d=1,fade=t=out:st=DUR-1:d=1" -af "afade=t=in:d=1,afade=t=out:st=DUR-1:d=1" out.mp4` (replace DUR with duration in seconds) |
| Loudness normalize | `ffmpeg -i in.mp4 -af loudnorm=I=-14:TP=-1.5:LRA=11 -c:v copy out.mp4` |
| Extract frame | `ffmpeg -ss 00:00:05 -i in.mp4 -frames:v 1 thumb.jpg` |
| Make GIF | `ffmpeg -i in.mp4 -vf "fps=15,scale=480:-1:flags=lanczos,split[a][b];[a]palettegen[p];[b][p]paletteuse" out.gif` |
| Image sequence → video | `ffmpeg -framerate 30 -i frame_%04d.png -c:v libx264 -pix_fmt yuv420p out.mp4` |
| Watermark / logo | `ffmpeg -i in.mp4 -i logo.png -filter_complex "overlay=W-w-20:H-h-20" -c:a copy out.mp4` |

## Joining clips

Same codec/resolution — use the concat demuxer (no re-encode):
```bash
printf "file '%s'\n" clip1.mp4 clip2.mp4 clip3.mp4 > list.txt
ffmpeg -f concat -safe 0 -i list.txt -c copy joined.mp4
```

Different formats — normalize with the concat filter:
```bash
ffmpeg -i a.mp4 -i b.mov -filter_complex \
  "[0:v]scale=1920:1080,setsar=1,fps=30[v0];[1:v]scale=1920:1080,setsar=1,fps=30[v1];[v0][0:a][v1][1:a]concat=n=2:v=1:a=1[v][a]" \
  -map "[v]" -map "[a]" -c:v libx264 -crf 18 -c:a aac joined.mp4
```

Crossfade between two clips (1s, first clip is 10s long):
```bash
ffmpeg -i a.mp4 -i b.mp4 -filter_complex \
  "[0:v][1:v]xfade=transition=fade:duration=1:offset=9[v];[0:a][1:a]acrossfade=d=1[a]" \
  -map "[v]" -map "[a]" out.mp4
```

## Quality guidance

- **CRF** (x264): 18 ≈ visually lossless, 20–23 good default, 26–28 small web files. Lower = better/larger.
- **Preset**: slower = smaller file at same quality. `medium` default, `slow` for final exports, `veryfast` for previews.
- Always add `-pix_fmt yuv420p` for broad player compatibility and `-movflags +faststart` for web playback.
- Use `-c copy` whenever you only cut/remux; it's instant and lossless.
- For HEVC: `-c:v libx265 -crf 24 -tag:v hvc1` (the tag is needed for Apple players).
- On Apple Silicon, `-c:v h264_videotoolbox -b:v 8M` is much faster for drafts.

## Pitfalls

- `-ss` before `-i` seeks fast but with `-c copy` cuts snap to keyframes; re-encode for exact cuts.
- Odd dimensions break yuv420p — use `scale=-2:H` (not `-1`) to keep width even.
- `atempo` accepts 0.5–2.0 per instance; chain it for larger changes (`atempo=2.0,atempo=2.0`).
- Quote filter graphs; escape `:` and `'` inside `drawtext` text.
- For long jobs, run in the background and report progress via `-progress pipe:1` or `-stats`.
