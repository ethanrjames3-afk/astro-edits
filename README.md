# Roman Remix

Pick an image from NASA's Nancy Grace Roman Space Telescope, recolour it with simple sliders, and download your own version.
Everything runs in the browser (WebGL); nothing is uploaded.

## Starting points
- **NASA release images** of six fields: Carina Nebula Complex, Large Magellanic Cloud, Orion Nebula, Fornax A, Abell 3128, Milky Way centre.
  Image credit: **NASA, STScI, Caltech/IPAC**. Official releases: https://science.nasa.gov/mission/roman-space-telescope/first-images/
  The site serves copies resized to 4000 px (and 2048 px for phones), plus star-reduced copies made for the "Stars" slider.
- **Roman filters (Carina)**: one grey layer per filter (F213, F129, F062), assembled for this site from the public archive's
  quick-look preview images of program 1059 (all 536 tiles). Edited: tiles brightness-matched, rotated and cropped. Areas with no data
  in a filter are left black, not filled. Lower quality than the full science data.

## Your edits
Edits you make are artistic versions of these images. Please say so when you share them, and keep the image credit.

An independent, unofficial hobby project; not affiliated with or endorsed by NASA or STScI.

## Adding an image
Each starting point is an entry in `bases.json`: a list of channels (image file, colour component, optional star-reduced copy,
optional background map, default display colour). Files live in `data/full/` (4000 px) and `data/small/` (2048 px).
