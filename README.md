# Astro Edits

Live at https://astroedits.com. Pick a famous image from the Roman, Webb, Hubble, Euclid or Chandra space telescopes, recolour it with simple sliders, and download your own version.
Everything runs in the browser (WebGL); nothing is uploaded.

## Starting points
### Roman
- **NASA release images** of six fields: Carina Nebula Complex, Large Magellanic Cloud, Orion Nebula, Fornax A, Abell 3128, Milky Way centre.
  Image credit: **NASA, STScI, Caltech/IPAC**. Official releases: https://science.nasa.gov/mission/roman-space-telescope/first-images/
  The site serves copies resized to 4000 px (and 2048 px for phones), plus star-reduced copies made for the "Stars" slider.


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

### Euclid
Nine release images from ESA's Euclid mission (esa.int): Horsehead Nebula, Messier 78, Perseus Cluster, IC 342, NGC 6744,
Dorado Group, NGC 6397, NGC 6822 and Abell 2390. Credit: ESA/Euclid/Euclid Consortium/NASA, image processing by
J.-C. Cuillandre (CEA Paris-Saclay), G. Anselmi. Licence CC BY-SA 3.0 IGO: edits that people share must keep the credit and the same licence.

### Chandra
Five fields from NASA's Chandra X-ray Observatory photo album (chandra.harvard.edu/photo). The Chandra X-ray Center asserts no
copyright on NASA material; only images whose credits are all NASA are used. Two starting points (Sagittarius A* 2022 and the
Crab Nebula) are built from the separate X-ray / infrared / optical layer images on the release pages; each layer is stored as grey
with its release colour as the default. The 2022 Sagittarius A* layers are only 864 px.

| Image | Release | Credit |
|---|---|---|
| Sagittarius A* (deep X-ray) | 2010/sgra | NASA/CXC/MIT/F.K. Baganoff et al. |
| Sagittarius A* (X-ray + infrared layers) | 2022/sgra | X-ray: NASA/CXC/SAO; IR: NASA/HST/STScI |
| Centaurus A | 2008/cena | NASA/CXC/CfA/R.Kraft et al. |
| Perseus Cluster | 2017/perseus | NASA/CXC/GSFC/S.A.Walker et al. |
| Crab Nebula (and its layers) | 2018/crab | X-ray: NASA/CXC/SAO; Optical: NASA/STScI; Infrared: NASA-JPL-Caltech |

## Telescope pages
`telescopes/roman.html`, `webb.html`, `hubble.html`, `euclid.html` and `chandra.html` explain each telescope and how its images were made, with sources at the bottom.

## Poster size
On desktop computers with enough graphics memory, the download options include **Poster** (up to 8000 px on the long side).
`data/poster/` holds one larger copy per image, made from the largest original the source publishes (`index.json` lists sizes);
it is downloaded only when someone saves at Poster size, and rendered in 4096-px tiles. Images whose originals are not much
larger than 4000 px (Milky Way centre, Chandra, two Webb images) have no poster version.

## Your edits
Edits you make are artistic versions of these images. Please say so when you share them, and keep the image credit.

An independent, unofficial hobby project; not affiliated with or endorsed by NASA, ESA, CSA, STScI, the Euclid Consortium or the Chandra X-ray Center.

## Adding an image
Each starting point is an entry in `bases.json`: a list of channels (image file, colour component, optional star-reduced copy,
optional background map, default display colour). Files live in `data/full/` (4000 px) and `data/small/` (2048 px).
