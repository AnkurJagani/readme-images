# Designer guide: artwork, designs and songs (nothing here goes inside the app)

The app ships **no images and no songs**. It downloads them on demand, caches them on the phone, and falls back to a
simple code-drawn look when something is missing or offline. You update the look by editing one file and uploading images.

## How it works
1. `catalog.json` (in this repo: `web/catalog/v1/catalog.json`) lists designs, decorations and songs.
2. Host the `web/` folder (Firebase Hosting, or any HTTPS storage/CDN). Put the real URL in `domain/Links.kt` (`CATALOG_URL`).
3. The app checks for a newer catalog in the background (at most every 6 hours). Entries with the same `id` replace the
   built-in ones; new ids are added. Relative image/song paths are resolved against the catalog's folder.
4. Increase `"version"` when you publish. Never reuse a file name for a different image (the phone caches by URL):
   use `garland-rose-v2.webp`.

## Image rules
- Format **WebP** (or PNG for tiny sharp icons), transparent background, no text baked into the image.
- Design for a card **1080 px wide**. Export at 1x of that. Keep each file **under 150 KB**.
- Keep artwork away from the middle so text stays readable.

## Decorations ("props")
Each prop belongs to one slot. `widthFraction` is relative; `dy` nudges up (-) / down (+) in card pixels.

| Slot | Where it goes | `widthFraction` is a fraction of | Suggested image |
|---|---|---|---|
| GARLAND (fulhar) | hangs over the bottom edge of the photo | the photo frame width (about 1.1 to 1.3) | 800 x 300 px |
| LAMPS (diya) | one image, used on the left AND right of the photo | card width (about 0.12 to 0.16) | 160 x 260 px |
| FLOWERS | centred under the photo (the card leaves 150 px of space) | card width (about 0.4 to 0.6) | 600 x 150 px |
| CORNERS | top-left corner; the other three corners are mirrored automatically | card width (about 0.25 to 0.35) | 300 x 300 px |

Example entry (replaces the code-drawn rose garland once the image has downloaded):
```json
{ "id": "garland-rose", "kind": "GARLAND", "nameGu": "ગુલાબનો ફૂલહાર", "nameEn": "Rose garland",
  "style": "garland-rose",
  "art": { "url": "art/garland-rose-v1.webp", "widthFraction": 1.2, "dy": 0 } }
```
Keep `style` so the card still looks right while the image is not yet on the phone. A prop can be limited with
`"tier": "MEMBER"` (signed-in only) or `"PREMIUM"` (paid, later).

## Designs (templates)
A design is colours + a few switches (see the 18 in the file). Optional full-card artwork:
```json
"art": [
  { "url": "art/kesari-top-v1.webp",    "anchor": "TOP",    "widthFraction": 1.0, "dy": 0, "reserve": 260 },
  { "url": "art/kesari-bottom-v1.webp", "anchor": "BOTTOM", "widthFraction": 1.0, "dy": 0, "reserve": 180 }
]
```
`reserve` = pixels the card keeps free at that edge so text never sits under the artwork. It is part of the design, so the
layout is identical before and after the image downloads. Styles available: `frameStyle` NONE/LINE/DOUBLE/CORNERS,
`headerStyle` PILL/RIBBON/ORNAMENT, `ringStyle` SINGLE/DOUBLE. Colours are `#RRGGBB` or `#AARRGGBB`.

## Songs
```json
{ "id": "flute-1", "nameGu": "વાંસળી", "nameEn": "Flute", "url": "music/flute-1-v1.m4a", "durationSec": 30,
  "credit": "Licence #1234, Studio X, royalty-free, commercial use" }
```
- **Licensing:** commercial bhajan/film recordings are copyrighted, even when the song itself is old. Use music you own, commission,
  or license for commercial use, and keep the licence for every track. The `credit` field is for your records.
- AAC (`.m4a`) 96 kbps is plenty: a 30 s track is about 350 KB. Keep each file under 8 MB.

## Hosting cost note
Every phone downloads each image/song once. Check the current free-tier download quota of your host before launch; if
traffic grows, move `/art` and `/music` to Cloud Storage or a CDN and set `baseUrl` in the catalog.

## Test checklist for a new catalog
1. Airplane mode: the app still shows all 18 designs with code-drawn decorations.
2. Online: open Preview, switch to Decorations, choose your prop: the artwork appears within a couple of seconds.
3. Export a card: the picture contains the artwork.
