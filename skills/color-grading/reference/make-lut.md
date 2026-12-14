# Making a .cube LUT from an FFmpeg grade

A LUT lets the user reuse a grade in Premiere, Resolve, After Effects, Final Cut, or phone apps.

## 1. Generate an identity Hald CLUT image

```bash
ffmpeg -f lavfi -i haldclutsrc=8 -frames:v 1 identity.png
```
(level 8 → 512×512 image = 64³ LUT)

## 2. Run the grade on that image

Use exactly the same filter chain as the video grade (only color filters — no blur, noise, vignette, or sharpening, because those aren't per-pixel color mappings):

```bash
ffmpeg -i identity.png -vf "eq=contrast=1.08:saturation=1.1,colorbalance=rs=-0.1:bs=0.12:rh=0.1:bh=-0.08" graded_hald.png
```

## 3. Use the Hald image directly in FFmpeg

```bash
ffmpeg -i in.mp4 -i graded_hald.png -filter_complex "[0:v][1:v]haldclut" -c:a copy out.mp4
```

## 4. Convert Hald PNG → .cube

Write a small Python script (Pillow) that reads `graded_hald.png` and writes a `.cube` file:

```python
# hald_to_cube.py  usage: python hald_to_cube.py graded_hald.png out.cube "My Look"
import sys
from PIL import Image

src, dst, title = sys.argv[1], sys.argv[2], sys.argv[3] if len(sys.argv) > 3 else "Look"
img = Image.open(src).convert("RGB")
w, _ = img.size
level = round(w ** (1 / 3))        # 512 -> 8
size = level * level               # 64 entries per axis
px = img.load()

with open(dst, "w") as f:
    f.write(f'TITLE "{title}"\nLUT_3D_SIZE {size}\n')
    # .cube order: red changes fastest, then green, then blue — same as Hald order
    for i in range(size ** 3):
        r, g, b = px[i % w, i // w]
        f.write(f"{r/255:.6f} {g/255:.6f} {b/255:.6f}\n")
print(f"Wrote {dst} ({size}^3)")
```

```bash
python3 hald_to_cube.py graded_hald.png MyLook.cube "My Look"
```

## 5. Verify

Apply the .cube to a test frame and compare with the FFmpeg-graded frame — they should look identical:
```bash
ffmpeg -i ref.png -vf "lut3d=file=MyLook.cube" check_lut.png
ffmpeg -i ref.png -vf "eq=...,colorbalance=..." check_direct.png
```

Note: LUTs made this way expect Rec.709 input. Tell the user to apply them **after** any log conversion.
