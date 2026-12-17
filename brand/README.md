# Humankind Longevity Endeavour: Brand Kit

![Humankind Longevity Endeavour Brand Identity](HLE-Identity.png)

The H monogram combines two upright stems and a woven crossbar. Both ribbons use a sharp 45° colour change. The colour artwork uses continuous ribbons with no outline. The black and white versions use narrow transparent cuts so both strands remain visible. The same curves define all versions.

## Choosing an asset

| Use | File |
| --- | --- |
| Logo on a light page | `Logos/HLE-Logo.svg` |
| Logo on a dark page | `Logos/HLE-Logo-Dark.svg` |
| Single-ink printing | `Logos/HLE-Logo-Black.svg` |
| Reversed logo | `Logos/HLE-Logo-White.svg` |
| Narrow layout | `Logos/HLE-Stacked.svg` |
| Standalone symbol | `Monograms/HLE-Monogram.svg` |
| White monogram on a navy disc | `GitHub/HLE-GitHub.png` |
| White monogram on a navy square | `GitHub/HLE-GitHub-Square.png` |
| Full colour on a transparent canvas | `GitHub/HLE-GitHub-Color.png` |
| Colour on a navy disc | `GitHub/HLE-GitHub-Dark.png` |
| Colour on a navy square (GitHub org avatar) | `GitHub/HLE-GitHub-Dark-Square.png` |

The logos and standalone marks come in transparent SVG and PNG versions. The wordmark uses outlined Montserrat Bold. No fonts need to be installed. All GitHub avatars are 800 × 800 pixels.

## Favicons

Copy the two files from the top level of the Web folder to the public root of the site. Include both links in the document head.

```html
<link rel="icon" href="/favicon.ico" sizes="16x16 24x24 32x32 48x48 64x64 128x128 256x256">
<link rel="icon" href="/favicon.svg" type="image/svg+xml" sizes="any">
```

The SVG uses white stems in dark mode. The ICO fallback uses navy stems. The Light, Dark, Black and White folders contain fixed-colour alternatives. The 16, 24 and 32 px PNGs use a wider centre opening and adjusted stems.

## Colours

| Use | Hex |
| --- | --- |
| Navy | #0E1F32 |
| Emerald | #06B883 |
| Cyan | #12A4E3 |
| Amber | #F69600 |

CSS custom properties are available in [tokens.css](tokens.css).
