---
name: ui-texture-localization
description: Universal production workflow for cleaning, inpainting, reconstructing, and localizing game UI textures (PNG/PSD/retro sprite formats) using Photoshop MCP, Python, and AI image tools. Covers sibling-truth plate reconstruction, biharmonic inpainting, C1 cosine ramps, row-wise linear scanline ramps, hybrid AI full-context inpaint + partial-band splice, translucent/quantized alpha preservation, pixel-exact cutout + outline restoration, optical ink-bbox centering, shared-canvas state masks, multi-layer stroke/shadow stacking, calligraphic art-text localization with style-ref + layer-split + supersampled unsquashed compositing, shared outline layers, and mandatory visual QA. Use whenever editing, de-texting, repairing, or localizing game UI sprites, buttons, dialogue bubbles, banners, cards, or panels.
---

# Game UI Texture Cleanup & Localization Workflow

Hard-won, benchmarked playbook for spotless game UI texture de-texting and localization across any engine or language—without AI smears, seams, alpha ghosts, squashed glyphs, or drifted coordinates.

---

## 1. Golden Rules

1. **Glossary First**: Always query the project's terminology glossary (e.g., ParaTranz/CSV/TM) before inventing terms. Match target punctuation conventions (ellipsis style, full-width vs half-width letters/digits matching originals).
2. **Never Trust Old/Smudged Plates**: Rebuild clean plates directly from untouched original source textures—never reuse smeared intermediate outputs.
3. **One Recipe Per Asset Family**: Never use one generic script to clean every texture. Group assets strictly by geometry and shading structure.
4. **Keep Editable Template PSDs (Not One Per Batch Item)**: For batchable UI sets (buttons, bubbles, headers), keep **1 reusable template PSD**. Keep individual PSDs only for complex unique artwork (e.g., title banners with avatars, multi-line system dialogs).
5. **No Blind AI Regeneration for Pixel UI**: For exact frames, borders, and grids, modify directly on top of the original layer with locked coordinates.
6. **Unique Preview Filenames**: Always increment filenames (`_v2`, `_v3`, …) when re-exporting comparison sheets so chat/UI caches never display stale images.
7. **Always Deliver One Combined Before/After Sheet**: Left = original, Right = localized (2×–5× zoom for small textures). Never ask the reviewer to open dozens of individual files.

---

## 2. Plate Reconstruction / Inpainting Hierarchy

Always pick the **highest-ranking** method that fits the asset:

| Priority | Method | Typical Error (Hole-Punch Benchmark) | When to Use |
|---|---|---|---|
| **1 (Best)** | **Sibling Truth** | **0.000** (bit-exact) | Identical frames/bars shared across sibling files. Copy untouched pixels from siblings with `shift=0`. |
| **2** | **Pure Biharmonic ($\nabla^4 u = 0$)** | `MAE ≈ 0.008`, `Mach ≈ -0.001` | Smooth flat or linear-gradient UI faces (`skimage.restoration.inpaint_biharmonic`). Eliminates Mach bands at hole boundaries. |
| **3** | **Trend + Biharmonic** | `MAE ≈ 0.216`, `Mach ≈ +0.037` | Smooth 2D gradients with mild lighting variation (subtract fitted plane/trend, run biharmonic, add trend back). |
| **4** | **C¹ Cosine Ramp / Row-Wise Linear Ramp** | Seamless, zero vertical seam | Horizontal-gradient bars, scanlines, or rounded pills where **left/right margins are untouched**. |
| **5 (Avoid)** | **Laplace ($\nabla^2 u = 0$)** | `MAE ≈ 1.348`, `Mach ≈ +0.662` | Leaves visible edge seams / Mach bands. Avoid unless no alternative exists. |

### Pill & Scanline Edge Traps
- **Rounded Pills**: When interpolating horizontally across a pill (`x_l..x_r`), **exclude top/bottom corner rows** where endpoints land on the outer border—otherwise the dark corner drags straight across the pill as a fake horizontal line.
- **Scanlines with Horizontal Brightness Drift**: Many retro scanline backgrounds are slightly darker on one side than the other. Use **row-wise linear interpolation** between left and right clean margins—never a flat row median!

---

## 3. Alpha & Translucency Rules

- **Preserve Quantized / Translucent Alpha Grids**: Legacy console formats (e.g., PS2 TM2 7-bit alpha `k ∈ [0..128]`) store translucent UI with specific alpha values. Painting solid `255` over a translucent dark pill or shifting the plate's alpha creates ugly black rectangles or dark ghost shadows in-game.
- **Copy Per-Row Original RGBA**: When cleaning a translucent UI bar/pill, sample **exact `(R, G, B, A)`** from untouched columns of the same row and **mask strictly by the original silhouette**.
- **Verify on Both Dark AND Light Backgrounds** at 3×–5× zoom before shipping any transparent PNG.

---

## 4. Pixel-Exact Cutouts & Missing Outline Restoration

When separating character icons/avatars or symbols that overlap text:
1. **Never straight-line chop**: isolate pixel-by-pixel using color/luminance distance + connected components + zoomed 8×–10× grids.
2. **Decouple Symbols (`☆`, `♪`, icons)**:
   - Prefer generating standard symbols (`☆`) as editable text glyphs.
   - If the target font lacks a glyph (e.g., `♪`), copy the **exact original glyph pixels** from a flat-background source texture, derive alpha from background distance, and tint RGB to match the localized text.
3. **Restore Missing 1px Outer Strokes on Cut Edges ONLY**:
   - Sample exact outline RGB from the untouched opposite side of the sprite.
   - Walk transparent pixels adjacent to opaque interior pixels **strictly inside the cut zone**; paint `1px` only where neighbors are not already close to the outline color (continuous 1px border, zero doubled 2px edges).
4. **Match Focus/Highlight Variant Exposure**:
   - Measure the actual pixel transform between normal and highlight/focus states (e.g., `RGB' ≈ a × RGB + b`, `alpha_diff = 0`). Apply the exact same lift to extracted icons inside the highlight layer group.

---

## 5. Typography, Optical Alignment & Photoshop Tricks

1. **Font Matching & Anti-Aliasing**:
   - Use crisp `SHARP` anti-aliasing for small/medium game UI text.
   - Match font tone to asset role (e.g., rounded sans for friendly titles/bubbles; bold display sans for UI buttons).
   - **Never horizontally squash** (`horizontalScale < 100%`) one title inconsistently with its siblings—adjust size/tracking evenly instead.
2. **Shared-Canvas Masks for Multi-State UI**:
   - Render text **once** into a shared alpha mask per label, then composite onto normal/lit/dim/hover variants. Guarantees **0px coordinate drift** between states.
3. **Optical Ink-Bbox Centering (NOT `textbbox`)**:
   - Punctuation (`！`, `·`) and CJK glyphs often carry asymmetric transparent padding inside font em-boxes.
   - Center using the **actual rendered ink bounding box** (`np.where(alpha > 15)`), aligned to the **real visual feature center** (e.g., bar cap center, oval interior, midpoint between original line 1 and line 2).
4. **Real Pixel Stroke-Kiss Positioning**:
   - Rectangular `bounds` overlap does **NOT** guarantee curved glyphs touch.
   - When aligning a small subtitle to touch a main title's outer stroke with **0 fill overlap**, export separate alpha masks and sweep `dx` pixel-by-pixel until `stroke ∩ stroke` overlaps gently and `fill ∩ fill == 0`.
5. **Layer Style Gotchas (Photoshop)**:
   - **Vertical Gradient Angle `90°`**: `0%` = **BOTTOM**, `100%` = **TOP**. Always double-check dark-to-light polarity against the original texture!
   - **Inner 1px Drop Shadow *Inside* a Thick Outer Stroke**: Stack **2 text layers**—bottom layer with thick `Stroke (Outside)` + subtle outer shadow; top layer with pure fill + `Drop Shadow (Normal, 100%, 135°, dist=1px, spread=100%, size=0px)`.
   - **ExtendScript `doc.paste()` Trap**: Pasting drops into the currently active layer group. Always explicitly move pasted root assets (e.g., avatars) to the intended parent/group so toggling state groups never hides them.
   - **Outer Glow Bleed**: On small pills, clip glow alpha strictly to the pill interior mask so it never bleeds over the outer border.
   - **Small Text Stroke Width**: Keep `stroke_w = 1px` for text heights `<= 28px` so strokes do not choke out inner color gradients.
6. **Measuring Real Inter-Character / Dot Gaps (`boundsNoEffects`)**:
   - Photoshop `lyr.bounds` mis-counts outer `FrFX` strokes and can turn an intended `4px` gap into a `10px` visible blank space.
   - When splitting around missing or overly wide punctuation (e.g., half-width middle dot missing from a CJK font), split into separate layers around the native dot (`·` `U+00B7`), position using **`lyr.boundsNoEffects`** + explicit stroke padding, then **verify actual rendered alpha column gaps** in Python (`np.where(alpha.max(axis=0) > 10)`).
7. **Matching Composite Screen Drop Shadows**:
   - Standalone title banners often gain an **extra soft outer drop shadow** when composited onto full title screens (e.g., bottom-right offset `dx=+3, dy=+3`, slight blur, ~45% dark opacity). Always zoom 3× on the original composite screen before shipping!

---

## 6. AI Inpainting & Art-Text Cards

Use AI image generation **only** where deterministic pixel math cannot recover hidden artwork or emulate hand-brushed calligraphic lettering:

### A. Hybrid Full-Context Inpaint + Partial-Band Splice (Sliced Multi-Part Screens)
For large screens split across multiple texture strips (e.g., `256+256+128` forming `640×480`) where an old logo covers background character art over scanlines:
1. **Stitch the full canvas first** so the AI sees complete character silhouettes, tint, and scanlines.
2. **Send full context to AI** (matching aspect ratio) asking it to remove ONLY the old logo + mini icon and reconstruct the hidden artwork/scanlines—**do NOT ask it to render new text**.
3. **Partial-Band Splice (critical!)**: **Never** overwrite the entire screen with the AI output! Splice **only the edited region/band** back onto the **100% lossless original frame**. Footers, UI icons, brand logos, borders, and untouched portraits stay byte-faithful.
4. **Composite finalized localized banner**: trim transparent padding → optically center → scale to original visual weight → add matched outer drop shadow → slice back into original strip dimensions preserving original alpha verbatim.

### B. Calligraphic Art-Text Cards & Multi-Color Variants
1. **Lock Style with a Second Reference (`--ref #2`)**: Pass both `--ref <original_card>` AND `--ref <approved_style_reference>` so every card in a set shares identical brush weight, stroke terminals, and ink tone.
2. **Explicit Anchor & Size Control**:
   - State the **anchor corner** (e.g., top-left) so shorter words (2 chars) don't auto-center lower than longer words (3–4 chars).
   - Specify **uniform character height & equal tight vertical spacing**.
   - Check secondary text baked inside illustrations (e.g., labels on boxes/wrappers).
3. **Split Layers & Unsquashed 4× Compositing**:
   - Use AI layer extraction (clean background + transparent text PNG) when repositioning or rescaling text.
   - **Never** composite in a portrait ratio (e.g., `3:4`) and squash directly into a square texture (e.g., `96×100`)—that vertically compresses glyphs by ~25%. Instead: crop tightly to the inner card (removing any AI outer margin without clipping artwork), resize background to `4×` supersampled target, scale transparent text **uniformly** at its natural `1:1` aspect ratio, place at the target corner, then downsample (`LANCZOS`).
4. **Card Packing Hygiene**:
   - Pre-fill pack canvas with the card's exact background color (never `(0,0,0,0)`—avoids 1px dark rims).
   - Apply **only the original outer rounded `alpha`** (never paste thick original RGB borders—causes double edges).
   - **Never** scrub dark edge pixels along `x=0..3` (nibbles left-side letter strokes into stray dots).
   - For multi-color recoloring, mask strictly by **source hue + saturation floor** so neutral/cream backgrounds never tint.
5. **Shared Transparent Outline Layer**:
   - If AI drops a thin hand-drawn outline around a soft object, extract the outer silhouette contour locally at high resolution (distance from background color → fill holes → dilate/erode ring → exclude text halo), save **1 reusable RGBA outline PNG**, and composite it identically onto all color variants.

### C. Rate-Limit & WAF Pacing
- Pace sequential CLI/API image calls gently (e.g., ~20–30s sleep, small batches of ~3–5).
- Stop immediately on WAF / bot-check rejections (e.g., HTTP 403 unusual activity) or quota errors (HTTP 429 / 503)—never retry in a tight loop; wait out cooldown or switch to an alternate available generator.

---

## 7. Mandatory Pre-Delivery QA Checklist

Before declaring any batch done:
- [ ] **Output dimensions** match source textures 100% (0 size mismatches).
- [ ] **3×–5× zoom check** on repaired plates (no residual ghost text, no vertical/horizontal seams, no double card edges, no nibbled strokes).
- [ ] **Dark + light background check** on transparent textures (preserved alpha, no black boxes).
- [ ] **Color, outline & gradient direction check** side-by-side against originals (polarity, stroke RGB, drop shadow on composite screens).
- [ ] **Optical centering & aspect ratio check** against real UI centers; verify **no non-uniform vertical squashing** from aspect mismatches.
- [ ] **Real alpha gap check** on split punctuation and custom/copied symbols.
- [ ] **Full-frame stitched preview** for multi-strip screens (stitch directly back from exported final PNGs—verify 0 seams and show the complete frame, not only a cropped strip).
- [ ] **Single combined comparison image** saved under a **new unique filename** (`_vN.png`). Omit duplicate recolor variants when comparing whole card families so the overview stays easy to scan.
