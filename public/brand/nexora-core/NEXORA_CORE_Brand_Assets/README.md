# NEXORA CORE — Brand Asset Library

This repository contains the supplied NEXORA CORE vector brand assets, reorganized for website and Git use. Existing artwork files have been moved into a clearer directory structure; the original asset files have not been redrawn or recoloured in this reorganization.

## Quick start

- **Website logo:** `01_LOGOS/HORIZONTAL/SVG/nexora-core_horizontal.svg`
- **Primary logo with tagline:** `01_LOGOS/PRIMARY/SVG/nexora-core_primary.svg`
- **Stacked logo:** `01_LOGOS/STACKED/SVG/nexora-core_stacked.svg`
- **Wordmark:** `01_LOGOS/WORDMARK/SVG/nexora-core_wordmark.svg`
- **Standalone symbol:** `02_SYMBOL/SVG/`
- **Reverse logo for dark backgrounds:** `03_COLOR_VARIANTS/REVERSE/SVG/`
- **Favicon files:** `04_DIGITAL/FAVICONS/`
- **App icons:** `04_DIGITAL/APP_ICONS/`

## Directory map

```text
NEXORA_CORE_Brand_Assets/
├── 00_SOURCE/
│   └── MASTERS/              # Original, working and browser-compatible master SVGs
├── 01_LOGOS/
│   ├── PRIMARY/{SVG,PNG}/
│   ├── HORIZONTAL/{SVG,PNG}/
│   ├── STACKED/{SVG,PNG}/
│   └── WORDMARK/{SVG,PNG}/
├── 02_SYMBOL/
│   ├── SVG/
│   └── PNG/
├── 03_COLOR_VARIANTS/
│   ├── FULL_COLOR/{SVG,PNG}/
│   ├── REVERSE/{SVG,PNG}/
│   ├── MONOCHROME_BLACK/{SVG,PNG}/
│   ├── MONOCHROME_WHITE/{SVG,PNG}/
│   └── GRAYSCALE/{SVG,PNG}/
├── 04_DIGITAL/
│   ├── APP_ICONS/{SVG,PNG}/
│   ├── FAVICONS/{SVG,PNG}/
│   └── SOCIAL/{SVG,PNG}/
├── 05_GUIDELINES/
├── 06_WEB/
└── 07_PREVIEWS/
```

## Suggested website use

For a static website that serves the repository's public assets, place this folder under your project's `public/brand/nexora-core/` directory. Example:

```html
<img
  src="/brand/nexora-core/01_LOGOS/HORIZONTAL/SVG/nexora-core_horizontal.svg"
  alt="NEXORA CORE"
/>
```

If your framework has a different public-asset convention, adapt the path to that framework.

## Asset selection and master files

- `00_SOURCE/MASTERS/ORIGINAL/` contains the latest uploaded master SVG retained as supplied.
- `00_SOURCE/MASTERS/WORKING/` contains the corrected working master from the supplied archive.
- `00_SOURCE/MASTERS/WEB_COMPATIBLE/` contains compatibility-oriented master variants.

The source archive's README described the A-flick gradient handling and crop corrections. Review the original master and web-compatible export before making future logo edits. This reorganization does not independently certify every logo for all renderers.

## Brand handling

Use SVG for scalable web and print workflows where supported. Use PNG when a raster asset is specifically required. Do not stretch, skew, rotate, crop, or redraw the A-flick. Refer to `05_GUIDELINES/brand-usage.md` for the supplied usage notes.

## Change control

Keep master files unchanged. Put new exports in the appropriate logo, symbol, colour-variant or digital folder. Update `ASSET_INVENTORY.txt` and this README whenever files are added, removed or replaced.
