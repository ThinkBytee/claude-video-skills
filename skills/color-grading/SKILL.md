---
name: color-grading
description: Use when the user wants to color correct or color grade video — fix exposure or white balance, match shots, apply or create LUTs, convert log/HDR footage (S-Log, V-Log, C-Log, Apple Log, HLG) to Rec.709, or create looks like teal-and-orange, film, vintage, black-and-white. Works with FFmpeg, DaVinci Resolve, and Premiere/After Effects.
---

# Color Grading

Grade in two stages: **correction** (make it accurate and consistent) then **grade** (make it look a certain way). Never grade before correcting.

## Workflow

1. **Identify the footage**: camera, color profile (log or standard), bit depth, HDR or SDR.
   ```bash
   ffprobe -v error -select_streams v:0 -show_entries stream=codec_name,pix_fmt,color_space,color_transfer,color_primaries,bits_per_raw_sample -of default=nw=1 in.mp4
   ```
   - `color_transfer=arib-std-b67` → HLG; `smpte2084` → HDR10/PQ; `bt709` → standard SDR.
   - `pix_fmt` with `10le` → 10-bit; grade in 10-bit to avoid banding.
   - Flat, washed-out, low-contrast footage is usually **log** — ask the user which camera/profile if metadata doesn't say.
2. **Pull a reference frame** to judge changes on: `ffmpeg -ss 00:00:05 -i in.mp4 -frames:v 1 ref_before.png`
3. **Convert log → Rec.709** with the camera maker's official LUT (see below) before any creative work.
4. **Correct**: exposure, white balance, contrast, saturation.
5. **Grade**: apply the look.
6. **Preview** on stills first, compare side-by-side, then render the full clip.
7. **Check**: no clipped highlights/crushed blacks unless intended, natural skin tones.

## Correction with FFmpeg

| Fix | Filter |
|---|---|
| Brightness / contrast / saturation / gamma | `eq=brightness=0.03:contrast=1.1:saturation=1.15:gamma=1.0` |
| Warm up / cool down (white balance) | `colortemperature=temperature=5500` (6500 = no change; lower = warmer, higher = cooler) |
| Per-channel shadows/mids/highlights shift | `colorbalance=rs=0.05:gs=0:bs=-0.05:rh=-0.03:bh=0.03` |
| S-curve contrast | `curves=preset=increase_contrast` or `curves=all='0/0 0.25/0.20 0.75/0.82 1/1'` |
| Lift blacks (faded film look) | `curves=all='0/0.06 1/0.96'` |
| Auto levels (quick fix) | `normalize=blackpt=black:whitept=white:smoothing=20` |
| Vibrance (protects saturated colors) | `vibrance=intensity=0.2` |
| Desaturate one range (e.g. tame reds) | `huesaturation=hue=0:saturation=-0.3:colors=r` |
| Sharpen slightly | `unsharp=5:5:0.5` |

Combine with commas, apply in this order: **LUT/conversion → exposure/WB → contrast → saturation → look**.

```bash
ffmpeg -i in.mp4 -vf "eq=contrast=1.08:saturation=1.1,colortemperature=temperature=6000,curves=preset=increase_contrast" \
  -c:v libx264 -crf 18 -preset slow -pix_fmt yuv420p -c:a copy graded.mp4
```

For 10-bit sources, keep 10-bit through the chain and export with `-c:v libx265 -pix_fmt yuv420p10le -crf 18 -tag:v hvc1`.

## LUTs

Apply a `.cube` LUT:
```bash
ffmpeg -i in.mp4 -vf "lut3d=file=SLog3_to_709.cube:interp=tetrahedral" -c:v libx264 -crf 18 -c:a copy out.mp4
```

Mix a creative LUT at reduced strength (here 60%):
```bash
ffmpeg -i in.mp4 -filter_complex "[0:v]split[a][b];[b]lut3d=file=look.cube[l];[a][l]blend=all_mode=normal:all_opacity=0.6" -c:a copy out.mp4
```

Official log-to-Rec.709 LUTs — always download from the manufacturer, never from random sites:
- **Sony** S-Log3 / S-Gamut3.Cine — Sony "Technical LUTs"
- **Panasonic** V-Log — Panasonic "VariCam/LUMIX V-Log LUT"
- **Canon** C-Log2/C-Log3 — Canon "Lookup Table" downloads
- **Apple Log** (iPhone 15 Pro+) — Apple developer "Apple Log profile" LUT
- **DJI** D-Log / D-Log M — DJI product download pages
- **Blackmagic** Film — built into DaVinci Resolve (Color Space Transform)

To **create** a LUT from an FFmpeg grade, see [reference/make-lut.md](reference/make-lut.md).

## HDR → SDR

```bash
ffmpeg -i hdr.mov -vf "zscale=t=linear:npl=100,format=gbrpf32le,zscale=p=bt709,tonemap=hable:desat=0,zscale=t=bt709:m=bt709:r=tv,format=yuv420p" \
  -c:v libx264 -crf 18 -c:a copy sdr.mp4
```
Requires FFmpeg built with `zimg` (Homebrew's build has it). Try `tonemap=mobius` for less contrast.

## Looks (recipes)

| Look | FFmpeg filter chain |
|---|---|
| Teal & orange | `colorbalance=rs=-0.1:bs=0.12:rh=0.1:bh=-0.08,eq=saturation=1.15` |
| Warm golden hour | `colortemperature=temperature=4500,colorbalance=rm=0.04:bm=-0.04,eq=saturation=1.1` |
| Cool / moody | `colortemperature=temperature=8000,eq=saturation=0.8:contrast=1.1,curves=all='0/0.03 1/0.95'` |
| Faded film | `curves=all='0/0.08 0.5/0.5 1/0.92',eq=saturation=0.85,noise=alls=6:allf=t` |
| Bleach bypass | `eq=saturation=0.45:contrast=1.3` |
| Vintage / sepia | `colorchannelmixer=.393:.769:.189:0:.349:.686:.168:0:.272:.534:.131` |
| Black & white (contrasty) | `hue=s=0,curves=preset=strong_contrast` |
| Vignette | add `,vignette=PI/5` to any chain |

Treat these as starting points: show a before/after still and tune strength to the footage.

## Shot matching

To make clips look consistent:
1. Extract a still from each clip at comparable content.
2. Compare average levels per channel:
   ```bash
   ffmpeg -i clip.mp4 -vf "signalstats,metadata=print:key=lavfi.signalstats.YAVG:key=lavfi.signalstats.UAVG:key=lavfi.signalstats.VAVG" -frames:v 1 -f null - 2>&1 | grep signalstats
   ```
   YAVG = brightness, UAVG/VAVG ≈ 128 means neutral; above 128 in U = blue cast, in V = red cast.
3. Adjust each clip with `eq` and `colorbalance` until values roughly match the hero shot, then confirm visually.

## Scopes (check your work)

```bash
ffmpeg -i graded.mp4 -vf "split[a][b];[b]waveform=filter=lowpass:mode=column:graticule=green:flags=numbers,scale=iw:ih/2[w];[a][w]vstack" -frames:v 1 scope.png
```
Also useful: `vectorscope=mode=color3` (skin tones should sit on the line between red and yellow), `histogram`.

- Keep luma roughly between 0–100 IRE (16–235 in 8-bit video range).
- Skin tones should fall around 55–75 IRE on bright subjects.

## DaVinci Resolve / Premiere / After Effects

When the user works in an NLE, give node/panel instructions instead of FFmpeg:

- **Resolve** node tree (serial): `1 CST (log → Rec.709) → 2 Exposure/WB (Primaries wheels) → 3 Contrast (Curves) → 4 Saturation → 5 Look/LUT → 6 Vignette/Windows`. Use parallel nodes for skin qualifiers. Resolve scripting via `DaVinciResolveScript` (Python) can apply LUTs and grades in bulk (`timelineItem.SetLUT(nodeIndex, path)`).
- **Premiere Pro**: Lumetri Color → Basic Correction (Input LUT for log, WB, tone) → Creative (Look, Faded Film, Vibrance) → Curves (Hue vs Sat) → Color Wheels → HSL Secondary → Vignette.
- **After Effects**: Lumetri Color effect same as Premiere; or `Apply Color LUT` effect + Curves + Hue/Saturation on an adjustment layer.

## Pitfalls

- Don't apply a creative LUT directly on log footage — convert to Rec.709 first.
- Grading 8-bit footage hard causes banding; keep adjustments gentle or add light grain (`noise=alls=4:allf=t`).
- `eq` on yuv applies in video range; avoid pushing contrast so far that highlights clip.
- Keep the original file; write graded output to a new name.
- Monitor/display differences matter: tell the user final checks are best on a calibrated display.
