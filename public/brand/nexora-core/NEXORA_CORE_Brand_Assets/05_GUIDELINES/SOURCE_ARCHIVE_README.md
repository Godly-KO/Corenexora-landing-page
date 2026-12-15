# Source archive README (preserved)

# NEXORA CORE — Corrected Vector Brand Asset Library

This release is rebuilt from the latest corrected uploaded SVG master.

## Source and A-flick handling
- `00_MASTER/NEXORA_CORE_master_corrected.svg` is the untouched source.
- All visible logo exports are cropped from the actual vector artwork.
- The hidden embedded-image group in the master is excluded from exports.
- The A letter uses its original gradient in full-colour variants.
- Reverse variants change the dark end of the A gradient to white while retaining the saffron end: white-to-saffron.
- Monochrome variants flatten the A to the single requested colour.
- Grayscale variants use neutral gray tones.

## Directories
- `00_MASTER/` original source SVG
- `01_LOGOS/` primary, horizontal, stacked and wordmark logos
- `02_SYMBOL/` standalone symbol and colour variants
- `03_COLOR_VARIANTS/` full colour, reverse, black, white and grayscale
- `04_DIGITAL/` app icons, favicons and social avatar
- `05_GUIDELINES/` usage guidance
- `06_WEB_SNIPPETS/` HTML and web manifest
- `07_PREVIEWS/` preview sheet

Use SVG for websites and scalable production. PNG is provided for raster-only use cases.


## SVG gradient compatibility correction
The latest source uses linked gradient definitions for the A's fill and stroke. Some SVG renderers handle chained or cross-type gradient inheritance inconsistently. This release makes each referenced gradient self-contained by copying its effective colour stops directly into the referencing gradient and removing the inheritance link. Gradient geometry, transforms, and the A-flick paths are preserved.

- Full colour A: charcoal-to-saffron.
- Reverse A: white-to-saffron.
- Monochrome variants: the selected single colour.
- Grayscale A: neutral grayscale.

`00_MASTER/NEXORA_CORE_master_latest_uploaded.svg` is the untouched uploaded master.
`00_MASTER/NEXORA_CORE_master_gradient_compat.svg` is the compatibility-safe vector master for future exports.


## Critical SVG rendering and crop correction
The previous export had two independent defects:
1. The A fill referenced `radialGradient` elements that inherited stops from `linearGradient` elements. This cross-type gradient inheritance is not consistently handled by browsers. The A fill now references the corresponding explicit `linearGradient` (the same gradient geometry already used by its stroke), and the linear gradients contain their own stop definitions.
2. The horizontal logo had a 330-unit-high viewBox, which cut through the CORE line. The corrected horizontal viewBox now includes the complete NEXORA + CORE lockup. The primary lockup includes the tagline. The stacked logo is now assembled from the original vector symbol, wordmark, CORE line and tagline rather than cropping unrelated page content.

The original uploaded master is retained untouched in `00_MASTER/NEXORA_CORE_master_latest_uploaded.svg`. Production SVGs are browser-compatible and retain vector paths.
