# Building Kopolart

This document describes how the 1.0 release was produced. The build is intentionally dependency-light: **fontTools** does the interpolation, instancing, and table work directly.

## Requirements

- Python 3.10 or newer
- `fonttools` (4.50+)
- `brotli` (WOFF2)
- `skia-pathops` (overlap removal)
- `uharfbuzz` (shaping checks)
- `pillow` (proofs)
- `numpy` (weight engine)

```bash
python -m pip install -r requirements.txt
```

No fontmake, ufo2ft, or cu2qu is required. The sources are TrueType, the interpolation is TrueType, and the OTF set is converted at the end.

## Pipeline

```
upstream Averia Serif Libre (TTF)
        │
        ├─ normalize metrics to 1000 UPM
        ├─ add symbols, case forms, superiors
        ├─ round the f terminal
        ├─ rebuild cmap / maxp / hmtx / OS-2 / name
        │
        ├─ weight engine → 5 masters per style
        │     Thin 100 · Light 300 · Regular 400 · Bold 700 · Black 900
        │
        ├─ designspace + varLib → variable TTF
        ├─ instancer → 9 static TTF
        ├─ feaLib → features, kerning, STAT
        └─ T2CharStringPen + FontBuilder → 9 static OTF
```

### 1. Normalize

Upstream units are scaled to **1000 UPM**. The cap height is normalized to **720**, the x-height lands at **500**, and the vertical metrics use a 1000/1000 line gap with typo and hhea values aligned. This makes the family predictable next to common text faces.

### 2. Weight engine

`apply_weight(font, s)` displaces every outline point along its local normal by a factor derived from the stroke thickness at that point. Unlike a simple horizontal scale, it keeps counters open, preserves the contrast axis, and does not distort the serifs. The five masters are generated from the same normalized base, so point order and contour count stay identical.

### 3. f terminal

Averia's lowercase **f** ends in a flat vertical shear at the top of the hook. At 12–20 px that reads as a clipped glyph. `fix_f_terminal()` finds the downward run of points on the outer edge of the terminal, removes the interior of the run, and inserts one off-curve point pushed outward, producing a rounded cap. The operation is applied to the base before the masters are generated, so the contour stays compatible across every weight and both variable fonts.

### 4. Variable fonts

`varLib` builds a `wght`-only variable font from the five masters. The default is 400. The STAT table records the weight axis and the linked italic style, and the name table uses the RIBBI-safe naming convention:

- `Kopolart` / `Kopolart Italic` (typographic family and subfamily)
- `Kopolart Thin`, `Kopolart Black Italic`, etc. (instances)
- PostScript names: `Kopolart-Thin`, `Kopolart-BlackItalic`

### 5. Statics

`fontTools.varLib.instancer` pins `wght` at each of the nine values. Each static gets its own `name`, `OS/2`, `STAT`, and `post` tables, and the correct `fsSelection` / `macStyle` bits (Bold, Italic, Regular).

### 6. OTF

The TTF outlines are converted to CFF with `T2CharStringPen` and rebuilt through `FontBuilder`. The CFF table tag is `"CFF "` (with a trailing space), and the OTF naming matches the TTF set so the two formats can coexist in a font menu.

### 7. Web

`package.py` writes WOFF2 for all 18 statics and both variable fonts, builds the release ZIP, and copies the metadata and specimen. WOFF2 uses Brotli quality 11.

## Reproducing

```bash
python build_family.py
python build_italic.py
python make_otf.py
python package.py
```

The scripts expect:

```
sources/upstream/AveriaSerifLibre-*.ttf
sources/features.fea
build/{core,design,glyphs,features}.py
```

The full working copy contains those directories. The public repository ships the compiled fonts, the license, and this document; the designspace files and masters are in the release archive's `sources/` tree when built from the working copy.

## QA checklist

- [x] 603 glyphs in every style, identical glyph order
- [x] 446 cmap entries; no missing Latin-1 or Latin Extended-A
- [x] `hmtx` advances positive and sidebearings sane at every weight
- [x] Variable fonts interpolate without contour or point-count mismatches
- [x] `f` terminal rounded in Roman and Italic, all weights
- [x] `OS/2` version 4, `sCapHeight` 720, `sxHeight` 500
- [x] `fsSelection` and `macStyle` correct for Regular, Bold, Italic
- [x] `STAT` present in statics and variable fonts
- [x] WOFF2 decodes and shapes in uharfbuzz
- [x] OFL 1.1 with the upstream notice and no reserved-name use

Automated checks were run with fontTools and uharfbuzz. A Font Bakery run is recommended before a 1.001 release; the expected command is:

```bash
fontbakery check-googlefonts fonts/ttf/*.ttf
```

Font Bakery was not available in the build environment, so its profile results are not claimed for 1.0.

## Known limitations

- The family covers Latin and selected symbols, not Greek or Cyrillic.
- The static OTF set is generated from the TTF outlines; it is not a separately drawn CFF.
- The weight engine is parametric, not a hand-correction pass; extreme weights are optically consistent but not individually drawn.
- The specimen page is static HTML with no build step, which keeps deployment simple but means the glyph grid is generated in the browser.
