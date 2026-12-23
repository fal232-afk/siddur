# Siddur, Nusach Sefard

A personal prayer book for the phone. It works offline once opened, and lays itself out for a folding screen.

- `index.html` is the reader, `day.js` works out the Hebrew date, the day's additions and the zmanim, and `data/` holds the text.
- After changing any file, raise `VERSION` in `sw.js` so phones fetch the new copy.

## Sources and license

Text: Siddur Sefard from Torat Emet (public domain) and the Metsudah siddur, 1981 (CC BY), through [Sefaria](https://www.sefaria.org). Cantillation marks were removed and some lines joined.
The markings for which day each passage is said are adapted from [Amud](https://github.com/Nt-f/amud), GPL-3.0. This project is therefore under GPL-3.0 as well; see `LICENSE`.
Fonts: Noto Serif Hebrew and Noto Sans Hebrew, SIL Open Font License 1.1.
