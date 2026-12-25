---
name: ui-texture-localization
description: Directive-style production playbook for de-texting, reconstructing, and localizing game UI textures (PNG/PSD/retro sprites) using Python, Photoshop MCP, and AI image tools. Covers tool routing, inpainting hierarchy, 2D biharmonic vignette + border-delta reconstruction, RGBA/alpha preservation, Skia/SDF typography, Photoshop layer traps, hybrid AI partial-band splicing, and mandatory QA. Use for any game UI sprite, button, panel, card, banner, or dialogue-bubble localization task.
---

# UI Texture Localization

Token-efficient directive playbook. Follow rules strictly; skip unused sections.

## 1. Execution Pipeline

0. **Environment Check**: Before starting, confirm available tools with the user: **Python** (`skia`/`PIL`/`numpy`/`scipy`/`skimage`), **Photoshop / Photoshop MCP**, and (if AI inpaint or art-text is needed) **AI image generation** (built-in tool vs external tool/CLI).
1. **Audit & Confirm Ambiguities**: Inventory dimensions, alpha mode (opaque / translucent / quantized), and sibling/state pairs. **Record exact `(x0, y0, x1, y1)` bounding boxes + anchor (`left`/`center`) + italic slant (`skewX`) for every text element** (atlas UV safety). **Run alpha-valley projection on multi-char text atlases** to detect fixed-pitch single-char UV cells (never merge independent cells into word strings). **Preserve off-center text ink `(cx, cy)` inside pills/buttons** — blank side margins often reserve runtime controller-icon slots (`○`/`×`/`△`). **Inspect the alpha channel on a dark background** to catch hidden pure-white `RGB(255,255,255)` text/shadows invisible on white previews. Search **all** project glossary/TM/UI string files (not just the term table) before naming anything; match source punctuation width (full/half-width digits, ellipsis, dots). Infer each texture's UI role; **confirm ambiguous choices (font family/style, hidden white elements, wording/tone, alignment, line breaks) with the user before batch rendering**.
2. **Route**: Pick the single best available tool from §2; never overwrite source files.
3. **Reconstruct Plate**: Build empty backgrounds from **untouched originals only** (§3). Inspect empty plate at `3×–4×` before placing new text.
4. **Render / Composite**: Apply §4–§6. Keep 1 template PSD per batchable family; keep individual PSDs only for unique multi-layer art.
5. **QA & Deliver**: Run §8. Increment preview filenames on every export (`_v1`, `_v2`, …) to avoid stale UI caches.

## 2. Tool Routing

| Asset | Tool | Reason |
|---|---|---|
| Flat/gradient bars, pills, scanlines, grids, batch text, multi-state buttons | **Python (`skia`/`PIL` + `numpy` + `scipy`)** | Deterministic math, 4× supersampling, exact LUTs, SDF stroke/bold, 0px state drift. |
| Live multi-layer PSDs, layer effects (`FrFX`/`DrSh`/`GrFl`), editable templates | **Photoshop MCP (`photoshop_execute_script`)** | Preserves editable text, effects, smart objects, native exports. |
| Occluded character art/hair/wings, expressive brush/calligraphic art-text | **AI image gen + Python composite** | Synthesizes hidden art/lettering; always combine with partial-band splice or 4× unsquashed composite. |

## 3. Plate Reconstruction Hierarchy (use highest applicable)

| # | Method | Use When |
|---|---|---|
| 1 | **Sibling Truth** | Identical frame/bar exists in another file/state (`shift=0`). Copy untouched RGBA verbatim. |
| 2 | **Biharmonic (`inpaint_biharmonic`)** | Smooth flat/linear faces or 2D vignettes. Zero Mach bands. |
| 3 | **Trend + Biharmonic** | 2D lighting variation. Fit/subtract plane → biharmonic → add plane back. |
| 4 | **Row Linear / C¹ Cosine Ramp** | Horizontal-gradient bars or scanlines with clean left/right margins. Exclude top/bottom border rows. |
| 5 | **2D Biharmonic + Sibling Border Delta** | Glowing chamfered/rounded grid boxes where text halos touch 1px borders (steps below). |
| 6 | **Per-Row Texture Cloning** | Mottled/noisy horizontally beveled bars where biharmonic blurs grain and sharp center bevels. |
| 7 | **Fresh Glow/Pill Regeneration** | Text backed by a soft blurred dark pill or colored outer glow on transparency: **wipe the whole glow RGBA to `(0,0,0,0)`**, measure original glow `(RGB, sigma, spread, alpha)`, and regenerate it symmetrically from the new text mask. Never erase/patch inside a Gaussian glow. |
| 8 | **Full RGBA Wipe** | Translucent buttons/bars: reset all 4 `(R,G,B,A)` channels inside wipe mask. |
| ✗ | **Laplace inpainting** | Avoid — creates visible seam/Mach bands. |

### Minimal Python Primitives

```python
import numpy as np
from scipy.ndimage import binary_erosion, distance_transform_edt

def row_ramp(arr, x0, x1, y0, y1, margin=6, cosine=False):
    out = arr.copy()
    u = np.linspace(0.0, 1.0, x1 - x0)
    w = (0.5 * (1.0 - np.cos(np.pi * u)) if cosine else u)[:, None]
    for y in range(y0, y1):
        l = np.median(out[y, x0 - margin:x0, :3], axis=0)
        r = np.median(out[y, x1:x1 + margin, :3], axis=0)
        out[y, x0:x1, :3] = np.clip(np.round(l * (1 - w) + r * w), 0, 255).astype(np.uint8)
    return out

def extract_row_lut(rgba, erode_iter=2):
    inner = binary_erosion(rgba[:, :, 3] > 220, iterations=erode_iter)
    ys = np.where(inner)[0]
    lut = []
    for y in range(ys.min(), ys.max() + 1):
        px = rgba[y, inner[y], :3]
        if not len(px):
            lut.append(lut[-1] if lut else np.array([255, 255, 255])); continue
        lum = 0.299 * px[:, 0] + 0.587 * px[:, 1] + 0.114 * px[:, 2]
        lo, hi = np.percentile(lum, [45, 95])
        sel = px[(lum >= lo) & (lum <= hi)]
        lut.append(np.median(sel if len(sel) else px, axis=0))
    return np.array(lut, dtype=np.float32)

def sdf_dilate(mask_u8, radius_px):
    if radius_px <= 0: return mask_u8
    fg = mask_u8 > 127
    sdf = distance_transform_edt(fg) - distance_transform_edt(~fg)
    return (np.clip((sdf + radius_px + 0.75) / 1.5, 0.0, 1.0) * 255.0).astype(np.uint8)
```

**2D Biharmonic + Sibling Border Delta** (for glowing chamfered grid tables):
1. Mask text + wide halo (`R > bg_max` or `A > bg_alpha`, dilate 6–8 px) **and** bright 1px border lines.
2. Solve smooth `bg_vignette(x,y)` via `skimage.restoration.inpaint_biharmonic`.
3. Extract `border_delta = sibling_box - bg_vignette` from one clean sibling column/row.
4. Re-stamp corners/bevels over `bg_vignette` strictly inside the halo mask; keep untouched outer pixels byte-exact.
5. For broken 1px diagonal chamfers or rounded corners, zoom to **16× with pixel coordinate grid**, fit exact line equations (e.g., `x+y=c`), and rebuild pixel-by-pixel.

## 4. Alpha, Cutout & Geometry Rules

- **Preserve translucent/quantized alpha**: Copy exact per-row `(R,G,B,A)` from clean columns on the same row; never paint solid `A=255` over translucent plates. Keep output as smooth 32-bit RGBA for crisp CJK edges unless the target engine/packer strictly requires indexed-palette quantization.
- **Dithered / periodic rows**: Match dither period/phase from **both** left and right clean margins so no 1px phase seam forms.
- **Verify transparent outputs on both dark and light backgrounds** at `3×–5×`.
- **Cutouts**: Isolate overlapping icons pixel-by-pixel (color/luminance distance + connected components + `8×–10×` grid). Never straight-line chop.
- **Missing 1px outer stroke on cut edges**: Sample exact stroke RGB from untouched opposite edge. Paint 1px on transparent pixels adjacent to opaque interior **only inside cut zone** if no neighbor already matches stroke RGB.
- **Missing font symbols**: Copy exact glyph pixels from flat-bg original, derive alpha from bg distance, tint RGB to match new text.
- **Focus/highlight state icons**: Measure exact transform (`RGB' ≈ a*RGB + b`, `ΔA = 0`) between normal and active states; apply identical lift to extracted icon.

## 5. Typography, Alignment & Photoshop Directives

- **Batch text rendering**: Prefer `skia` at `4×` supersampling + YAML dict (`filename: text`) for uniform baseline and reproducible edits. Note: `skia.Surface.toarray()` on Windows returns **premultiplied `BGRA`** — extract alpha or convert/unpremultiply before reading RGB. Use `arr[a>0, :3] = target_rgb` **only** for isolated text-only PNGs; composite onto translucent plates via straight-alpha Porter-Duff `OVER`.
- **Target-script font vetting, slant & consistency**: **Never pick Serif vs Sans from a small thumbnail** — zoom `4×` on glyph terminals (triangular flicks / thick-vertical thin-horizontal contrast → Serif/Mincho; flat uniform terminals → Sans/Gothic) and render a quick side-by-side font-pick strip **per text element** (a single PNG can mix Sans instructions with Serif buttons!). Measure oblique slant via row-centroid linear regression (`slope = dx/dy`) and apply matching `font.setSkewX(-tan(deg))` / `fauxItalic`. Verify glyph coverage (no tofu `□`), and **never mix inconsistent font families or tracking across sibling items** in the same atlas/menu. Confirm font choice with the user before rendering.
- **Multi-state labels**: Render text **once** into a shared alpha mask, then composite onto normal/hover/dim variants (0px drift).
- **Optical centering**: Center by **ink bbox** (`np.where(alpha > 15)`), NOT font `textbbox` or em-box. Align to real visual feature centers.
- **Per-glyph tracking scratch box**: Allocate `box >= 2.2 * font_size + 60` and `assert` zero ink touches box borders.
- **Sequential badges (e.g., Stage 1–4)**: Fix digit slot width to widest digit (e.g., `4`) and center narrower digits inside it so flanking characters never shift.
- **Multi-stop / metallic text style stack (match all 4 layers)**: Never approximate glossy/metallic text with a flat 2-stop gradient. Measure and rebuild from original glyphs:
  1. **Fill**: per-row LUT (`extract_row_lut`) capturing specular mid-bands, dark dips, and polarity (+ SDF 3D bevel highlight/shade if original is embossed).
  2. **Inner rim** (if present): exact 1px bright edge inside outer stroke.
  3. **Outer stroke**: exact sampled RGB + measured pixel width.
  4. **Outer glow / drop shadow**: exact `(dx, dy)`, blur `sigma`, RGB, and peak `alpha` — generated fresh from the new text alpha mask (never patched from wiped originals).
- **Composite drop shadows**: Check original full-screen composites at `3×`; standalone banners often carry an extra soft shadow (`dx, dy, blur, opacity`) applied at composition time.
- **Stroke-kiss alignment**: When aligning a subtitle to touch a main title's stroke without fill overlap, export separate alpha masks and sweep `dx` until `stroke ∩ stroke > 0` and `fill ∩ fill == 0`.
- **Photoshop MCP specifics**:
  - Vertical gradient `90°`: `0%` = **bottom**, `100%` = **top**. Verify polarity against original.
  - Inner shadow *inside* thick outer stroke: stack 2 layers (bottom: thick outside `Stroke` + outer shadow; top: fill + `Drop Shadow`, Normal, `100%`, `135°`, `dist=1px`, `spread=100%`, `size=0`).
  - After `doc.paste()`, explicitly move the pasted layer into its target group (paste drops into whichever group is active).
  - Measure inter-character / punctuation gaps with `lyr.boundsNoEffects` (not `lyr.bounds`, which includes `FrFX` stroke), then verify actual rendered alpha column gaps in Python.
  - Keep `stroke_w = 1px` when text height `<= 28px`. Clip glow alpha to pill interior mask.
  - Use `SHARP` anti-aliasing for small/medium UI text.

## 6. AI Inpainting & Art-Text Directives

- **Full-context inpaint + partial-band splice**:
  1. Stitch split strips into one full canvas so AI sees full geometry/scanlines.
  2. Prompt AI strictly to remove old text/logo and restore background — **never ask AI to render UI text on the background**.
  3. Splice **only the edited band/region** back onto the **lossless original frame**. Never overwrite the whole screen.
  4. Composite new text/banner, add matched shadow, slice back keeping original alpha verbatim.
- **Art-text cards**:
  - Pass `--ref <original>` **and** `--ref <approved_style_ref>` to lock brush weight/terminals across a set.
  - Explicitly state anchor corner (e.g., top-left), uniform character height, and tight spacing.
  - Check secondary text baked inside illustrations (labels/packaging).
  - Split layers (clean bg + transparent text) for repositioning/rescaling.
  - Pre-fill pack canvas with card bg color (never `(0,0,0,0)`). Apply **only** original outer rounded alpha (not original thick RGB border).
  - Recolor variants strictly by source hue + saturation floor so neutral backgrounds never tint.
  - If AI drops thin outlines on soft objects, extract 1 shared high-res RGBA outline ring and composite onto all variants.
- **Rate limits / anti-bot**: Pace calls (~20–30s, batches of 3–5). Stop immediately on HTTP `403` bot-check or `429`/`503` quota errors; never retry in a tight loop.

## 7. NEVER (Hard Prohibitions)

- **NEVER** overwrite original source PNGs/PSDs.
- **NEVER** reuse smeared/intermediate plates; always rebuild from untouched originals.
- **NEVER** blindly overwrite one platform's UI screen with another platform's PSD — diff element counts, grid coordinates (`0px` shift), and alpha borders first.
- **NEVER** paste one platform's outer alpha onto a shifted PSD (creates dark border bars).
- **NEVER** use rectangular/flat-row fills over rounded corners, bevels, or horizontal vignettes.
- **NEVER** wipe RGB only on translucent buttons/panels (leaves opaque alpha ghost).
- **NEVER** horizontally squash text (`scaleX < 100%`) or render into a mismatched aspect ratio (e.g., `3:4` → square) without uniform `1:1` scaling at `4×`.
- **NEVER** scrub dark edge columns (`x=0..3`) on cards (nibbles left strokes into dots).
- **NEVER** guess project terms, colors, or font styles without checking glossary + originals.
- **NEVER** trust AI output at face value without `3×–5×` inspection.
- **NEVER** ship a batch using stale cached preview filenames.

## 8. Mandatory QA Gate

- [ ] Dimensions match originals 100% (`0` mismatches); no clipped glyphs.
- [ ] **Mandatory 3-panel UV BBox & 50% opacity overlay**: Every preview export must show `Original | Localized | 50% Overlay + Red=Orig BBox (or per-char UV grid) / Green=New Ink` — confirm localized text stays strictly inside its original box (0 overflow/collision, icon slots preserved) and **non-text pixels outside wipe boxes are byte-identical (`diff == 0`)**.
- [ ] `3×–5×` zoom on repaired plates (`16×` grid for repaired 1px lines/chamfers): 0 ghost text, 0 seams, 0 double borders, 0 nibbled edges, 0 jagged/smeared glow pills.
- [ ] **Zoomed 6-point visual check** against originals: **color/gradient LUT polarity, stroke width/RGB, outer glow/drop shadow (`dx,dy,sigma,alpha`), font family/size/italic slant (`skewX`), letter spacing (tracking), and coordinates (alignment/position)**.
- [ ] Transparent textures checked on **both** dark and light backgrounds.
- [ ] Optical centering & aspect ratio verified; avoid awkward orphan/mid-phrase line wraps when the canvas fits natural lines; multi-state labels have `0px` drift; split punctuation alpha gaps verified.
- [ ] Multi-strip screens re-stitched from exported final strips and shown **full-frame** (not cropped).
- [ ] Single combined before/after sheet (Left = original, Right = localized) saved with new `_vN.png` name. Omit duplicate recolor variants in family overviews.
