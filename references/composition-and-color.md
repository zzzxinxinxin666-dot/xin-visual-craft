# Composition, Layout & Color System

Practical rules for spatial hierarchy, rhythm, typography scale, perceptual color palettes, and unified imagery treatment.

---

## 1. Breaking the Hero Composition Default

The **left-text / right-image** split is the most overused AI layout pattern. Use it only when content genuinely demands a 50/50 comparison. Choose intentionally from these 10 anchors:

1. **Bottom-left statement over full-bleed image** (with clean tonal scrim)
2. **Centered low** (text anchored in lower 40% over dominant hero visual)
3. **Top-left lead + bottom-right support** (diagonal tension)
4. **Image-as-canvas** with text placed in a planned negative-space safe zone
5. **Off-grid editorial offset** (asymmetric column pulls with strong type contrast)
6. **Giant statement typography** (massive headline dominating the viewport + restrained media crop)
7. **Mini minimalist** (small mark + concise statement + single CTA + generous negative space)
8. **Stacked center** (ultra-clean, high-restraint vertical axis—use sparingly)
9. **Right-text / left-image** (inverted classic)
10. **Left-third caption + right-two-thirds visual** (editorial gallery split)

---

## 2. Section Rhythm & Layout Discipline

- **Vary adjacent sections**: Never stack two sections with the same layout, density, or image-to-text ratio. Alternate between visual-led, typographic, bento/modular, and calm breathing sections.
- **Equal outer margins**: Keep consistent left/right outer margins across the entire page. Asymmetry lives *inside* the grid—never by leaving half the screen accidentally empty.
- **Purposeful whitespace vs. empty ground**: Whitespace directs the eye and isolates priority. Unexplained blank stretches (`> 50%` viewport height) read as unfinished.
- **2-Line Headline Ceiling**: Keep display headlines to `<= 2` lines at every viewport width. Trim words first, widen measure second, adjust font size last.
- **8-Category Layout Thinking**: Match composition structure to the medium:
  - *Swiss / Grid* (posters, SaaS, editorial systems)
  - *Bento / Modular* (feature matrices, brand kits—gapless, balanced hierarchy)
  - *Z-Pattern / Focal / Split* (event posters, flyers, key art)
  - *Cinematic Depth* (foreground/midground/background framing for film/hero scenes)
  - *Eastern Negative Space* (*计白当黑*, *三远法*—high/deep/level distance for cultural & editorial work)

---

## 3. Perceptual Color System (OKLCH & 5-Stop Discipline)

- **Build scales in OKLCH**: Use OKLCH for palettes and gradients so lightness and chroma stay perceptually uniform across hues—avoiding HSL's muddy yellows/dark blues and grey mid-gradient dead zones (`color-mix(in oklab, ...)`).
- **Gamut-safe chroma**: Clamp chroma within the target gamut (`sRGB` or `Display P3`) without shifting hue or lightness.
- **Role-based palette (1 + 1 + 1 + Neutrals)**:
  - **Ground**: Primary canvas background (do not default to plain `#FFFFFF` when mood calls for warm paper, deep charcoal, or bold solid fields).
  - **Surface Step**: Subtle tonal step (`5–8%` lightness shift) to separate cards/panels without `1px` borders or resting shadows.
  - **Ink (Primary & Secondary)**: High-contrast text (`>= 4.5:1` WCAG / APCA verified). Never set long body copy in faint grey.
  - **Protected Action Accent**: Reserved strictly for primary CTAs and focal highlights.
- **Five stops per color**: Base + 2 tints + 2 shades.
- **Disciplined Gradients**: Subtle, low-chroma tonal washes, soft radial vignettes, and micro-noise tactile gradients are encouraged when matched to the palette. Rainbow meshes, neon halos, and purple-blue AI gradients are banned.

---

## 4. Unifying Mixed Imagery (The Treatment Recipe)

When combining generated images, product screenshots, and sourced photography, run every image through **one shared treatment recipe** so they look like one world:

- Define exact **color grade** (shadow temperature, highlight tint, or duotone stops).
- Define **contrast curve & grain** (e.g., lifted blacks, matte film grain, or crisp studio contrast).
- Define **crop & corner discipline** (consistent aspect ratios; keep media corners sharp/square unless the design system explicitly commits to a unified radius).
- Verify any **shader or texture** (grain, halftone, scanline) traces directly to a muse, stays inside the system palette, and never obscures logos or typography.
