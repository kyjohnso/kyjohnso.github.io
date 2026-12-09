# Analemma Explorer: credits and licences

Analemma Explorer (`index.html`) is by Kyle Johnson. It is a single-page
three.js app; everything it needs is in this folder, so it can be served
from any static host (on this site it lives at <https://www.kyjohnso.com/analemma/>).

## Earth textures (`tex/`)

| File | What it is | Source and terms |
| --- | --- | --- |
| `earth_day_2k.jpg`, `earth_day_4k.jpg` | Daytime Earth, equirectangular (2:1) | NASA Blue Marble: Next Generation (NASA Earth Observatory / Goddard Space Flight Center; Reto Stöckli, with NASA GSFC Earth Observatory). NASA imagery is in the public domain; NASA asks to be credited as the source. |
| `earth_night_2k.jpg`, `earth_night_4k.jpg` | Earth at night (city lights), equirectangular | NASA Black Marble / Earth at Night (NASA Earth Observatory, Suomi NPP VIIRS data processed by NASA GSFC). Public domain; credit NASA. |
| `earth_water.png` | Land/water mask, equirectangular | Binary land/water mask (with lakes and rivers) derived from public domain NASA Blue Marble and Natural Earth coastline data. Used to tint the seas in the antique and chalk globe styles and to find coastlines. |

The low-resolution coastline mask that is embedded in `index.html` as a
data URI (the placeholder globe shown before the textures load) is derived
from Natural Earth 1:110m data, which is in the public domain.

NASA image use policy: <https://www.nasa.gov/nasa-brand-center/images-and-media/>.
Natural Earth terms: <https://www.naturalearthdata.com/about/terms-of-use/>.

## Sky data (`tex/`)

| File | What it is | Source and terms |
| --- | --- | --- |
| `tex/stars.json` | Star positions, magnitudes and colours; constellation lines | Derived from [d3-celestial](https://github.com/ofrohn/d3-celestial) data. Copyright (c) 2015 Olaf Frohn, BSD 3-Clause licence. Full text in `tex/d3-celestial-LICENSE.txt`. |
| `tex/milkyway.jpg` | Milky Way outline, equatorial equirectangular | Rendered from the d3-celestial Milky Way outline data. Same copyright and licence as above. |

## Code (`vendor/`)

| File | Source and terms |
| --- | --- |
| `vendor/three.min.js`, `vendor/OrbitControls.js` | [three.js](https://threejs.org) r128. Copyright © 2010-2021 three.js authors, MIT licence. Full text in `vendor/three-LICENSE.txt`. |

## Fonts

The page loads IBM Plex Sans, IBM Plex Mono, EB Garamond, IM Fell English,
IM Fell English SC, Cinzel, Spectral and Caveat from Google Fonts. All are
released under the SIL Open Font License 1.1. If Google Fonts is
unreachable the page falls back to system fonts and still works.

## Astronomy

Sun positions come from a two-body Kepler orbit with a tilted axis, good to
about a minute of time. Orbital elements for other epochs (Hipparchus,
most eccentric, most circular) are from the La2004 long-term solution:
Laskar, J. et al. (2004), *A long-term numerical solution for the
insolation quantities of the Earth*, A&A 428, 261-285.
