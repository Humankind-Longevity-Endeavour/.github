# Humankind Longevity Endeavour: Brand Kit

Canonical brand colors, logos, avatars, and favicons for **Humankind Longevity Endeavour** repositories, websites, documentation, and public mentions.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="HLE-Logo-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="HLE-Logo.svg">
    <img alt="Humankind Longevity Endeavour" src="HLE-Logo.svg" width="520">
  </picture>
</p>

## Official Color Palette

All brand marks use flat solid colors (no gradients).

| Token | Hex | Role |
|---|---|---|
| `--hle-navy` | `#0E1F32` | Primary dark navy (stems, wordmark on light backgrounds, dark surfaces) |
| `--hle-blue` | `#12A4E3` | Science, data, and open technology |
| `--hle-amber` | `#F69600` | Human endeavour, warmth, and vitality |
| `--hle-teal` | `#06B883` | Biology and healthy longevity |
| `--hle-white` | `#FFFFFF` | Stems and wordmark on dark backgrounds |

CSS custom properties are available in [tokens.css](tokens.css).

## Ready-to-Use Assets

| File | Purpose | Notes |
|---|---|---|
| [HLE-Logo.svg](HLE-Logo.svg) | Primary horizontal logo (light backgrounds) | Pure outlined vector paths (no font dependency) |
| [HLE-Logo-dark.svg](HLE-Logo-dark.svg) | Primary horizontal logo (dark backgrounds) | White stems and wordmark, identical geometry |
| [HLE-Logo.png](HLE-Logo.png) | High-resolution raster horizontal logo | Transparent background PNG |
| [HLE-GitHub.png](HLE-GitHub.png) | Organization avatar / monochrome mark | White monogram on `#0E1F32` circle |
| [HLE-favicon.svg](HLE-favicon.svg) | Scalable browser favicon | Auto-adapts to dark/light browser themes via `prefers-color-scheme` |
| [HLE-favicon.ico](HLE-favicon.ico) | Legacy multi-size favicon | For browsers and bookmarks requiring `.ico` |

## Usage Guidelines

- Keep colors flat; do not add gradients, drop shadows, or extra outlines to the mark.
- Preserve aspect ratio and clear space around the logo.
- Use `HLE-Logo.svg` on light surfaces and `HLE-Logo-dark.svg` on dark surfaces.
- Open-source contributors, researchers, and media are welcome to use these assets when referencing or contributing to Humankind Longevity Endeavour, without implying official endorsement of third-party products or fundraising.
