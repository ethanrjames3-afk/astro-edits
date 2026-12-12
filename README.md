# Astro Edits

Live at https://astroedits.com. Pick a famous image from the Roman, Webb or Hubble space telescopes, recolour it with simple sliders, and download your own version.
Everything runs in the browser (WebGL); nothing is uploaded.

## Starting points
### Roman
- **NASA release images** of six fields: Carina Nebula Complex, Large Magellanic Cloud, Orion Nebula, Fornax A, Abell 3128, Milky Way centre.
  Image credit: **NASA, STScI, Caltech/IPAC**. Official releases: https://science.nasa.gov/mission/roman-space-telescope/first-images/
  The site serves copies resized to 4000 px (and 2048 px for phones), plus star-reduced copies made for the "Stars" slider.
- **Roman filters (Carina)**: one grey layer per filter (F213, F129, F062), assembled for this site from the public archive's
  quick-look preview images of program 1059 (all 536 tiles). Edited: tiles brightness-matched, rotated and cropped. Areas with no data
  in a filter are left black, not filled. Lower quality than the full science data.

### Webb and Hubble
Six release images from each, from ESA/Webb (esawebb.org) and ESA/Hubble (esahubble.org), used under the
**Creative Commons Attribution 4.0 (CC BY 4.0)** licence. Each image's full credit and its original page are shown in the editor
and listed in `bases.json`. The site serves copies resized to 4000 px and 2048 px (converted to sRGB where needed) plus star-reduced copies.

| Telescope | Image | Credit |
|---|---|---|
| Webb | Pillars of Creation (weic2216b) | NASA, ESA, CSA, STScI; J. DePasquale, A. Koekemoer, A. Pagan (STScI) |
| Webb | Cosmic Cliffs (weic2205a) | NASA, ESA, CSA, and STScI |
| Webb | Stephan's Quintet (weic2208a) | NASA, ESA, CSA, and STScI |
| Webb | Webb's First Deep Field (weic2209a) | NASA, ESA, CSA, and STScI |
| Webb | Cartwheel Galaxy (weic2211a) | NASA, ESA, CSA, STScI |
| Webb | Rho Ophiuchi (weic2316a) | NASA, ESA, CSA, STScI, K. Pontoppidan (STScI), A. Pagan (STScI) |
| Hubble | Pillars of Creation (heic1501a) | NASA, ESA/Hubble and the Hubble Heritage Team |
| Hubble | Westerlund 2 (heic1509a) | NASA, ESA, the Hubble Heritage Team (STScI/AURA), A. Nota (ESA/STScI), and the Westerlund 2 Science Team |
| Hubble | Hubble Ultra Deep Field (heic0406a) | NASA, ESA, and S. Beckwith (STScI) and the HUDF Team |
| Hubble | Whirlpool Galaxy (heic0506a) | NASA, ESA, S. Beckwith (STScI), and The Hubble Heritage Team (STScI/AURA) |
| Hubble | Sombrero Galaxy (opo0328a) | NASA/ESA and The Hubble Heritage Team (STScI/AURA) |
| Hubble | Bubble Nebula (heic1608a) | NASA, ESA, Hubble Heritage Team |

## Telescope pages
`telescopes/roman.html`, `webb.html` and `hubble.html` explain each telescope and how its images were made, with sources at the bottom.

## Your edits
Edits you make are artistic versions of these images. Please say so when you share them, and keep the image credit.

An independent, unofficial hobby project; not affiliated with or endorsed by NASA, ESA, CSA or STScI.

## Adding an image
Each starting point is an entry in `bases.json`: a list of channels (image file, colour component, optional star-reduced copy,
optional background map, default display colour). Files live in `data/full/` (4000 px) and `data/small/` (2048 px).
