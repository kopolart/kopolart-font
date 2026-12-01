# Kopolart

**A Latin serif with a calligraphic pulse.** Free, open-source, and built to work from 12 px captions to 200 px headlines.

[![License: OFL 1.1](https://img.shields.io/badge/license-OFL%201.1-b03826?style=flat-square)](LICENSE)
[![Styles: 18](https://img.shields.io/badge/styles-18-181410?style=flat-square)](#the-family)
[![Glyphs: 603](https://img.shields.io/badge/glyphs-603-181410?style=flat-square)](#character-set)
[![Variable: 100-900](https://img.shields.io/badge/variable-100%E2%80%93900-b03826?style=flat-square)](#variable-fonts)

[**Live specimen**](https://kopolart.github.io/kopolart-font/) · [**Download 1.0**](https://github.com/kopolart/kopolart-font/releases/download/v1.0/Kopolart-1.0.zip) · [**kopolart.ir**](https://kopolart.ir) · [**License**](LICENSE)

![Kopolart specimen](assets/og-image.png)

---

## The family

Kopolart is a humanist serif derived from **Averia Serif Libre** by Dan Sayers, redrawn and extended into a complete nine-weight family with true italics and two variable fonts. It is designed by **Ali Yousefi**, founder of [kopolart.ir](https://kopolart.ir).

| Property | Value |
|---|---|
| **Styles** | 9 weights × Roman & Italic = 18 static styles |
| **Variable axes** | `wght` 100–900 (Roman and Italic) |
| **Glyphs** | 603 per style |
| **Kerning** | 11,000+ pairs; 3,000+ at ≥ 8 units |
| **UPM** | 1000 |
| **Formats** | TTF, OTF, WOFF2, variable TTF |
| **License** | SIL Open Font License 1.1 |
| **Version** | 1.0 (2026) |

The design keeps Averia's warm, slightly calligraphic skeleton and adds sharper terminals, a larger x-height, and a weight axis that holds its counters open from Thin to Black. The lowercase **f** ends in a rounded terminal rather than a flat shear — a small correction that matters at text sizes.

### Nine weights

`Thin 100` · `ExtraLight 200` · `Light 300` · `Regular 400` · `Medium 500` · `SemiBold 600` · `Bold 700` · `ExtraBold 800` · `Black 900`

Each weight has a true italic: the slant is carried by the stems, not applied to the finished roman.

---

## Download

| Package | Contents | Link |
|---|---|---|
| **Everything** | 18 TTF + 18 OTF + 2 variable TTF + 20 WOFF2 + license + specimen | [`Kopolart-1.0.zip`](https://github.com/kopolart/kopolart-font/releases/download/v1.0/Kopolart-1.0.zip) |
| **Variable** | `KopolartVF.ttf`, `Kopolart-ItalicVF.ttf` | [`fonts/variable/`](fonts/variable/) |
| **Web** | 20 WOFF2 files | [`fonts/webfonts/`](fonts/webfonts/) |
| **Static** | TTF and OTF, all 18 styles | inside the ZIP |

The ZIP is the canonical release. The repository also keeps the two variable fonts and the webfont kit so the specimen page works without a build step.

---

## Install

**macOS** — double-click a TTF or OTF and choose *Install Font*, or drop the files into `~/Library/Fonts`.

**Windows** — select the files, right-click, and choose *Install for all users* (or *Install*).

**Linux** — copy to `~/.local/share/fonts` and run `fc-cache -f -v`.

**Adobe / Affinity / Figma** — install the static styles for the cleanest style menu, or the variable fonts if your app exposes the `wght` axis.

---

## Use on the web

```css
@font-face {
  font-family: "Kopolart";
  src: url("fonts/webfonts/KopolartVF.woff2") format("woff2-variations");
  font-weight: 100 900;
  font-style: normal;
  font-display: swap;
}

@font-face {
  font-family: "Kopolart";
  src: url("fonts/webfonts/Kopolart-ItalicVF.woff2") format("woff2-variations");
  font-weight: 100 900;
  font-style: italic;
  font-display: swap;
}

body {
  font-family: "Kopolart", Georgia, "Times New Roman", serif;
}

.display {
  font-variation-settings: "wght" 750;
  letter-spacing: -0.03em;
}
```

Preload the roman if it is the first paint face:

```html
<link rel="preload" href="fonts/webfonts/KopolartVF.woff2"
      as="font" type="font/woff2" crossorigin>
```

The WOFF2 files are subset to Latin and Latin Extended, punctuation, currency, arrows, and mathematical operators. For other scripts, use the TTF/OTF sources.

---

## Variable fonts

| File | Axis | Range | Default |
|---|---|---|---|
| `KopolartVF.ttf` | `wght` | 100–900 | 400 |
| `Kopolart-ItalicVF.ttf` | `wght` | 100–900 | 400 |

Both fonts share the same five masters (Thin, Light, Regular, Bold, Black) and the same glyph order, so Roman and Italic interpolate cleanly and stay metrically compatible.

```css
h1 { font-variation-settings: "wght" 900; }
.caption { font-variation-settings: "wght" 300; font-style: italic; }
```

---

## Character set

- Basic Latin and Latin-1 Supplement
- Latin Extended-A and Latin Extended-B (selected)
- Punctuation, quotation marks, dashes, primes
- Currency: `$ € £ ¥ ₹ ₽ ₺ ₴ ₦ ₩`
- Arrows and mathematical operators
- Small caps (`smcp`, `c2sc`)
- Five figure sets: lining, oldstyle, tabular, proportional, fractions
- Superiors and inferiors
- Discretionary ligatures: `st ct sp ch ck`
- Stylistic sets: `ss01` single-storey **a**, `ss02` single-storey **g**, `ss03` straight-tail **y** and simplified **k**, `ss04` alternate **&**

---

## Build

The family is built with **fontTools** directly; no fontmake or ufo2ft is required. The pipeline reads the upstream Averia Serif Libre masters, normalizes metrics to 1000 UPM, applies a normal-offset weight engine, generates five masters per style, builds the variable fonts, instances the 18 statics, and converts TrueType outlines to CFF for the OTF set.

```bash
python -m pip install -r requirements.txt
python build_family.py     # roman masters, VF, statics
python build_italic.py     # italic masters, VF, statics
python make_otf.py         # TTF -> OTF (CFF)
python package.py          # webfonts, metadata, release tree
```

See [`BUILD.md`](BUILD.md) for the full pipeline, the glyph-compatibility rules, and the QA checklist. The generated `sources/` and `build/` trees in the full working copy contain the designspace files, the ten masters, and the feature file.

**Requirements:** Python 3.10+, `fonttools`, `brotli`, `skia-pathops`, `uharfbuzz`, `pillow`, `numpy`.

---

## Project layout

```
.
├── index.html                 # specimen + SEO landing page
├── 404.html
├── assets/                    # favicon, social image
├── fonts/
│   ├── variable/              # 2 variable TTF
│   └── webfonts/              # 20 WOFF2
├── downloads/                 # release ZIP
├── LICENSE                    # SIL OFL 1.1
├── BUILD.md
├── CITATION.cff
├── CHANGELOG.md
├── CONTRIBUTING.md
├── robots.txt
├── sitemap.xml
└── site.webmanifest
```

---

## License

Kopolart is released under the **SIL Open Font License, Version 1.1**. You can use it in commercial and personal work, embed it in documents and apps, and redistribute it, provided the license and copyright notice travel with the font and the reserved names are respected.

Kopolart itself is **not** a Reserved Font Name. The names **“Averia”** and **“Averia Libre”** are reserved by the upstream copyright holder and are not used in this family.

- Copyright © 2026 Ali Yousefi / Kopolart Project
- Based on Averia Serif Libre, Copyright © 2011 Dan Sayers
- Full text: [LICENSE](LICENSE)

If you build something with Kopolart, a link back to the [specimen](https://kopolart.github.io/kopolart-font/) is appreciated but not required.

---

## Credits

**Design and production:** Ali Yousefi — founder of [kopolart.ir](https://kopolart.ir)  
**Studio:** [kopolart.ir](https://kopolart.ir)  
**Upstream design:** Dan Sayers, *Averia Serif Libre*  
**Build:** fontTools, uharfbuzz, brotli, skia-pathops

Kopolart is an independent derivative and is not affiliated with or endorsed by the Averia project.
