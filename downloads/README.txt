KOPOLART 1.0
==============

A Latin serif with a calligraphic pulse.
Nine weights, true italics, two variable fonts, 603 glyphs.

CONTENTS
--------
fonts/ttf/        18 static TrueType fonts
fonts/otf/        18 static OpenType/CFF fonts
fonts/variable/   2 variable TrueType fonts (wght 100-900)
fonts/webfonts/   20 WOFF2 files for the web
LICENSE.txt       SIL Open Font License 1.1
README.txt        this file

INSTALL
-------
macOS    Double-click a TTF/OTF and choose Install Font, or copy to ~/Library/Fonts.
Windows  Select the files, right-click, Install for all users.
Linux    Copy to ~/.local/share/fonts and run: fc-cache -f -v

WEB
---
@font-face {
  font-family: "Kopolart";
  src: url("fonts/webfonts/KopolartVF.woff2") format("woff2-variations");
  font-weight: 100 900;
  font-style: normal;
  font-display: swap;
}

body { font-family: "Kopolart", Georgia, serif; }
h1   { font-variation-settings: "wght" 900; }

VARIABLE AXES
-------------
wght 100-900, default 400, in both Roman and Italic.

LICENSE
-------
SIL Open Font License 1.1. Free for personal and commercial use.
Copyright (c) 2026 Ali Yousefi / Kopolart Project.
Based on Averia Serif Libre, Copyright (c) 2011 Dan Sayers.
The names "Averia" and "Averia Libre" are reserved by their copyright
holder and are not used in this family.

ONLINE
------
Specimen: https://kopolart.github.io/kopolart-font/
Download: https://github.com/kopolart/kopolart-font/releases/download/v1.0/Kopolart-1.0.zip
Source:   https://github.com/kopolart/kopolart-font
Website:  https://kopolart.ir
Design:   Ali Yousefi, founder of kopolart.ir
