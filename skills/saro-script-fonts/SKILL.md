---
name: saro-script-fonts
description: Create original, non-copyrighted script fonts (elegant calligraphy and simple handwriting), validate every glyph, and package each font as its own marketplace product with previews and an SEO listing CSV. Use when asked to make, recheck, preview, or package a script font.
version: 1.1.0
author: Saro (iliak)
license: TBD
tags: [fonts, calligraphy, handwriting, typography, marketplace]
---

# Saro Script Fonts

## When to use

- Use to create a script font in a requested style, recheck an existing font, make font previews, or package fonts for a marketplace.
- Do not use to copy, trace, or clone an existing font. References show style direction only.

## Inputs

- Style direction: elegant calligraphy (slanted, thick downstrokes, thin upstrokes), simple handwriting (upright, uniform brush stroke), or a described variation.
- Font name, license (default: CC0, stated inside the font and README), and suggested price if packaging.
- Character set (default: A-Z, a-z, 0-9, accented letters, punctuation, symbols).

## Rules

- Draw every glyph from scratch. Never trace a reference font or reuse its outlines, metrics, or name.
- Treat each font as a separate product: two fonts means two packs, two listings, two main previews.
- Show preview images first in chat. Never show or send font ZIPs until asked.
- Keep thin strokes visible at small sizes — explicitly check punctuation and symbols first.
- Set valid font metadata: family name, Regular style flag, version, creation timestamp, license text, install info.

## Workflow

1. Confirm style direction and character set. Note slant, stroke contrast, and joins without copying letterforms.
2. Draw the full character set as original outlines with consistent slant, stroke logic, spacing, and baseline.
3. Build the font file (TTF, plus OTF/WOFF if requested) with accurate names, style bits, timestamps, and license metadata.
4. Run the quality checklist below; fix every failure and rebuild before packaging.
5. Create 3 previews per font at 1200x800 JPG: `main-preview.jpg` (modern marketplace style, original, basic shapes only), an ABCD specimen preview (uppercase, lowercase, numbers, punctuation), and an in-use preview.
6. Package each font in its own ZIP: font file, README with license terms, and its 3 previews.
7. Build one outer market-pack ZIP containing every font-pack ZIP, all previews, a README, and `listing.csv`.
8. Write `listing.csv` (one row per font): pack file, title, description, exactly 50 SEO keywords, category, license, suggested price. No brand or trademark words.
9. Show previews in chat. Send ZIPs only when asked.

## Output

- Per font: `<Font-Name>-Font-Pack.zip`.
- Outer market pack: ZIP containing all font packs, previews, README, and `listing.csv`.
- Previews shown in chat, `main-preview.jpg` first.

## Quality checklist

- [ ] Every mapped character renders — none blank, broken, or missing.
- [ ] Language coverage validated (e.g. `fc-validate` passes).
- [ ] Thin strokes, punctuation, and symbols are legible at small sizes.
- [ ] Internal metadata (name, Regular flag, version, date, license) is accurate.
- [ ] Previews are original, modern, non-copyrighted — no stock image, no copied layout.
- [ ] Exactly 3 previews per font; `main-preview.jpg` is first.
- [ ] `listing.csv` has 1 row per font, 50 SEO keywords, zero brand/trademark words.
- [ ] ZIP contents verified by listing the archive; delivered ZIP matches checked files.

## Examples

- Two original CC0 script fonts (calligraphy + handwriting, 126 chars each, validated) → packaged as two separate `<Font-Name>-Font-Pack.zip` files inside one market-pack ZIP with 6 previews total and `listing.csv`.

## References

- Target marketplace contributor guidelines (check before packaging; rules change).
- Local validator tool options: `fc-validate`, fontTools, or visual glyph-sheet inspection.
