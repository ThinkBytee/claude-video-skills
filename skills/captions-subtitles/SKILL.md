---
name: captions-subtitles
description: Use when the user wants to transcribe video, generate or edit SRT/VTT/ASS subtitles, burn captions into a video, or create styled social-media captions (word-by-word, highlighted, karaoke-style).
---

# Captions & Subtitles

Create, fix, and burn in subtitles. Typical pipeline: **transcribe → clean up → style → burn in or attach**.

## 1. Transcribe

Use Whisper locally (no upload of the user's media):
```bash
pip install -U openai-whisper          # or: brew install whisper-cpp
whisper input.mp4 --model small --output_format srt --word_timestamps True
```
- Models: `tiny`/`base` fast drafts, `small`/`medium` good default, `large-v3` best accuracy.
- Pass `--language en` when known; it's faster and more accurate.
- `faster-whisper` or `whisper.cpp` are much faster on CPU / Apple Silicon.

Extract clean audio first if the file is large: `ffmpeg -i input.mp4 -vn -ac 1 -ar 16000 audio.wav`.

## 2. Clean up

Readability rules for subtitle cues:
- Max **2 lines**, ~**42 characters per line** (32 for vertical video).
- Duration **1–7 seconds** per cue; ≥ 2 frames gap between cues.
- Reading speed ≤ ~17 characters/second.
- Break lines at natural phrase boundaries, not mid-phrase.
- Fix names, jargon, and punctuation; remove filler words only if the user wants clean verbatim.

SRT format:
```
1
00:00:01,000 --> 00:00:03,500
First line of dialogue
second line

```
VTT uses `WEBVTT` header and `.` instead of `,` in timestamps. Convert: `ffmpeg -i subs.srt subs.vtt`.

## 3. Burn in or attach

**Soft subtitles** (toggleable, no re-encode):
```bash
ffmpeg -i in.mp4 -i subs.srt -c copy -c:s mov_text -metadata:s:s:0 language=eng out.mp4
```

**Burned in** with styling:
```bash
ffmpeg -i in.mp4 -vf "subtitles=subs.srt:force_style='FontName=Inter,FontSize=22,PrimaryColour=&H00FFFFFF,OutlineColour=&H00000000,BorderStyle=1,Outline=2,Shadow=0,MarginV=60,Alignment=2'" -c:a copy out.mp4
```
ASS colours are `&HAABBGGRR` (alpha, blue, green, red — reversed from hex RGB).
Alignment uses numpad layout: 2 = bottom center, 5 = middle center, 8 = top center.

## 4. Social-style captions (word-by-word / highlight)

For TikTok/Reels-style captions, generate an **ASS** file from word timestamps:
- Group 1–4 words per cue, centered (`Alignment=5`) around lower-middle of frame.
- Bold, large font (e.g. 70–90 px on 1080×1920), thick outline or box.
- Highlight the active word using karaoke tags (`{\k25}` per word, in centiseconds) or by emitting one cue per word with the current word colored: `{\c&H00FFFF&}word{\r}`.

Minimal ASS header:
```
[Script Info]
ScriptType: v4.00+
PlayResX: 1080
PlayResY: 1920

[V4+ Styles]
Format: Name, Fontname, Fontsize, PrimaryColour, SecondaryColour, OutlineColour, BackColour, Bold, Italic, Underline, StrikeOut, ScaleX, ScaleY, Spacing, Angle, BorderStyle, Outline, Shadow, Alignment, MarginL, MarginR, MarginV, Encoding
Style: Default,Montserrat,84,&H00FFFFFF,&H0000FFFF,&H00000000,&H64000000,-1,0,0,0,100,100,0,0,1,6,0,5,60,60,400,1

[Events]
Format: Layer, Start, End, Style, Name, MarginL, MarginR, MarginV, Effect, Text
Dialogue: 0,0:00:01.00,0:00:01.60,Default,,0,0,0,,{\k20}THIS {\k20}IS {\k20}COOL
```
Burn with `ffmpeg -i in.mp4 -vf "ass=captions.ass" -c:a copy out.mp4`.

Write a small Python script to convert Whisper's word-level JSON into ASS rather than hand-editing timing.

## Checks before delivering

- Play a few segments, or extract frames at cue times, to confirm position and legibility.
- Make sure captions sit inside the platform safe zone (avoid bottom ~20% and right edge on vertical video).
- Spot-check sync at the start, middle, and end.
