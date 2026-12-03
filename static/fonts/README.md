# Fonts

Drop **EastSyriacAdiabene.otf** (Beth Mardutho Meltho fonts) into this
directory: `style.css` @font-face points at that exact filename. The
Meltho fonts are freeware but are **not redistributed** in this repo;
get them from Beth Mardutho.

Without the file, Syriac falls back to *Noto Sans Syriac Eastern*
(requested from Google Fonts in `base.html`) and then to any system
Syriac font.

Every other face loads from Google Fonts in the same request, one
request per dictionary: Source Serif 4 (reading text), IBM Plex Sans
(interface), Noto Serif Malayalam, and Amiri with Noto Naskh Arabic on
the Arabic side. See docs/design.md for where each is used.
