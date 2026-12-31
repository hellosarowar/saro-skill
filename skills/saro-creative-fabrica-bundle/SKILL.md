---
name: saro-creative-fabrica-bundle
description: Create an original Creative Fabrica design bundle and complete serial-numbered market pack with pro layered previews, 6 source formats, listing kit, and CSVs. Use when asked to make, preview, package, or list a bundle for Creative Fabrica.
version: 1.1.0
author: Saro (iliak)
license: TBD
tags: [creative-fabrica, bundle, svg, png, marketplace, print-on-demand]
---

# Saro Creative Fabrica Bundle

## When to use

- Use to create a Creative Fabrica design bundle, rebuild its previews, or assemble its market pack and listing kit.
- Do not use to copy existing designs, quotes artwork, or preview layouts. Produce original work for the theme.

## Inputs

- Theme, design count (default: 24), style direction, and color palettes.
- Zero-padded 3-digit serial number: `001-<Name>-MARKET-PACK.zip`, next `002-...`.
- Suggested prices (if omitted, propose set, single, and official bundle prices separately).

## Rules

- **Recheck official rules** before designing or packaging — marketplace rules change.
- **Preview sizes:** Main/supporting previews `1200x800` (3:2); Facebook share image `1200x630`.
- **Bundle rules:** Official store bundle requires 20+ products in store, price range ~$3–$19, and contents cannot change once live. Plan designs so they can also sell individually first.
- **Listing hygiene:** No category word in product name. No prices or discounts in listing text or previews. No custom license file inside the buyer ZIP (Creative Fabrica's license applies).
- **AI disclosure:** Place AI-generated designs in the marketplace's dedicated AI category.
- **Production quality:** 300 DPI graphics, descriptive filenames, single buyer ZIP.
- **One main preview:** Name the hero preview `main-preview.jpg` (uploaded first). Others are supporting close-ups (`preview-2`..`preview-5`) + Facebook share image.
- **Pro layered previews:** Never plain — layered shapes/arches, title plaque with shadow, count/format badges, tinted cards with shadows for designs, footer strip with use cases.
- **Serial-first naming:** Prefix every ZIP (market pack + inner buyer ZIP) and README/listing references with the 3-digit serial (`001-`, `002-`, ...).
- **Single market pack delivery:** One outer ZIP holding the buyer ZIP (upload only that to CF), previews, unpacked source formats, listing TXT kit, and both CSVs.

## Workflow

1. Check current official Creative Fabrica rules and theme market fit.
2. Create original designs across coordinated palettes (evergreen wording for quotes).
3. Export all 6 formats per design: SVG (text converted to paths), PNG (transparent, 3000x3000, 300 DPI), JPG (white bg, 3000x3000, 300 DPI), PDF (vector), EPS (vector), DXF (cutting machines).
4. Build pro layered previews: `main-preview.jpg` (1200x800), `preview-2`..`preview-5` close-ups (1200x800), and FB share image (1200x630).
5. Build buyer ZIP: `<serial>-<Name>-<count>-Designs.zip`.
6. Write listing TXT kit: title (no category word), description, keywords, category/price notes, upload checklist, all-in-one text file.
7. Write both CSVs:
   - `BUNDLE-LISTING.csv` (1 row): serial, ZIP filename, main preview, title, description, keywords, category, price, formats, design count.
   - `INDIVIDUAL-LISTINGS.csv` (1 row/design): number, file name, title, tags, category, price, files.
8. Assemble outer market pack: `<serial>-<Name>-MARKET-PACK.zip` (buyer ZIP, previews, unpacked formats, TXT kit, both CSVs).
9. Verify archive and sample files, then show `main-preview.jpg` and supporting previews in chat.

## Output

- One serial-numbered market-pack ZIP (`<serial>-<Name>-MARKET-PACK.zip`).
- Main + supporting previews shown in chat.
- Listing kit with 3 upload routes: sell as one set now, sell individually, then build official bundle when store qualifies.

## Quality checklist

- [ ] Current official marketplace rules checked.
- [ ] All designs original; count matches listing everywhere.
- [ ] All 6 formats present per design (SVG, PNG, JPG, PDF, EPS, DXF).
- [ ] SVG text converted to paths; PNG transparent 3000x3000 at 300 DPI.
- [ ] `main-preview.jpg` is 1200x800 and strongest; no prices in any preview.
- [ ] No category word in title, no custom license file in buyer ZIP, AI category noted.
- [ ] Serial number prefixes market pack ZIP, buyer ZIP, and all references.
- [ ] Both CSVs present with exact row counts.
- [ ] Archive contents verified and sample files opened.

## Examples

- `001-Bloom-and-Moon-MARKET-PACK.zip`: 24 boho wildflower/celestial quote designs, 3 palettes, 6 formats (144 files), 5 pro previews + FB image, TXT kit, and both CSVs.
- `002-Be-Mine-MARKET-PACK.zip`: 24 retro Valentine/Galentine designs, same pack structure; next serial is `003`.

## References

- Creative Fabrica Help Center (recheck bundle, preview, naming, pricing, and AI category rules before every bundle).
