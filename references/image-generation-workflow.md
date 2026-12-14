# AI Image Generation Workflow

A provider-agnostic, reference-locked workflow for generating and editing brand kits, posters, covers, website reference comps, and character/IP assets.

---

## 1. Pre-Generation Contract

Never fire an ad-hoc prompt. Define a compact contract before every generation batch (see [generation-contract.md](../templates/generation-contract.md)):

- **Goal**: One asset class and one clear purpose.
- **Invariant**: Locked mark, character features, proportions, or palette that must not drift.
- **Variation**: The single controlled variable (e.g., lighting, crop, scene, or layout).
- **Composition**: Camera angle, framing, negative space / text safe area, aspect ratio.
- **Visual Rules**: Exact hex palette, surface/material finish, lighting direction, typography treatment (if any).
- **Reference Roles**: Explicitly separate **Identity Source** (must preserve form) from **Composition / Material Reference** (donates layout or texture only).
- **Avoid**: Specific artifacts, baked UI/text, and anti-slop bans.

---

## 2. The 8-Layer Structured Prompt Recipe

Assemble prompts in this exact order so the generator prioritizes structure and invariants before style:

1. **Asset & Purpose**: What is being made and where it lives (e.g., *"Editorial hero key visual for a minimalist audio hardware landing page"*).
2. **Subject & Locked Invariants**: Exact description of the core subject, pose, or approved mark.
3. **Formal Construction Operations**: Geometric or spatial actions—*join, split, offset, fold, repeat, shared axis, controlled gap, overlap, crop, counterform*.
4. **Composition & Safe Area**: Framing, eye-line, focal placement, explicit negative space (e.g., *"subject anchored in lower-right third, upper-left 40% clean dark charcoal safe area for headline"*).
5. **Material & Lighting Honesty**: Real physical light behavior—source angle, hardness, shadow luminance, surface grain, reflectance, and natural falloff (avoid flat HDR glow).
6. **Color Anchors & Minimal Text**: Exact hex codes by role (ground, surface, ink, accent). Include text **only** when necessary, short (`<= 5` words), large, and high-contrast.
   - *Tip for UI/layout reference comps*: If placeholder bars are needed, write **"abstract unreadable placeholder bars and squiggles"**—never use the word `"greeked"`, which models may render as literal Greek text.
7. **Output Constraints**: Aspect ratio (`16:9`, `4:3`, `3:4`, `1:1`, `2.35:1`), background treatment, clean edges, raster format.
8. **Targeted Negative Constraints**: Ban extra symbols, hallucinated letters, melted geometry, waxy skin, generic bokeh, and brand drift.

---

## 3. Reference Roles & Identity Lock

- **Smallest useful reference set**: Do not dump 8 conflicting moodboard images into one call. Use 1–3 purposeful references and state each reference's role in the prompt.
- **Canonical Anchor First**: For any multi-image series (website sections, brand kit panels, character expressions), generate and approve **one canonical anchor** first (e.g., Hero section or Front-view full-body character sheet), then pass it as the identity reference for all siblings.
- **Transcribe Before Generating Isolated Assets**: When generating an isolated asset from an approved reference comp, inspect the comp and transcribe a visual inventory first (scene type, object list + positions, hex palette, light direction, material). Write the prompt from that transcription—never from a vague 1-line summary.
- **Never Crop Low-Res Comps**: Do not slice or crop regions out of a multi-section comp to use as final production assets. Regenerate clean, high-resolution isolated plates or source real photography.

---

## 4. Multi-Format Production Rules

### A. Brand Kits (`3×3` or `2×3` Overview Boards)
- Treat the board as a curated sequence with **rhythm**: quiet logo cover, construction/geometry grid, digital UI application, short tagline panel, color/material swatches, typography specimen, physical mockup, atmosphere image, system detail.
- Do not make every panel equally loud. Keep text sparse (brand name, 1 short tagline, 2–5 labels).
- Honor existing supplied logos/assets—never silently replace an existing brand mark.

### B. Website & App Reference Comps
- **1 Horizontal Image = 1 Section (Hard Rule)**: Never collapse a whole landing page into one tall vertical strip or collage. A 6-section landing page produces **6 separate horizontal images** (`16:9` or `16:10`).
- **Share One Style Fingerprint**: All section frames must share the same palette, typography scale, CTA family, border-radius language, and photo grade.
- **Break the Hero Default**: Explicitly avoid left-text/right-image unless truly optimal; prefer bottom-left over full-bleed image, centered low, off-grid editorial offset, or mini minimalist.

### C. Character / IP Onboarding
- **Step 1**: Generate a clean **front-facing full-body confirmation sheet** on a solid neutral background—even if the user only supplied a headshot.
- **Step 2**: Generate a **3-view turnaround** (front / side / back) locked to the approved confirmation sheet.
- **Step 3**: Generate expression/pose packs as **individual single images** using the approved turnaround as visual reference—never rely on text-only descriptions.

### D. Posters & Article Covers
- **5-Dimension Selector**: `Type` (hero, conceptual, typography, metaphor, scene, minimal) × `Palette` × `Rendering` (photo, flat-vector, painterly, print, 3D) × `Text Level` (none, title-only, title-subtitle) × `Mood` (subtle, balanced, bold).
- **Safe Margins & Print Specs**: Prompt *"keep all text and key subjects at least 5% inside every edge"*. For print, target `300 DPI` at trim size plus `3mm` (`0.125in`) bleed; verify CMYK shift on saturated blues/greens when handing off to print.

---

## 5. Hard Raster & Text Rules

- **No Baked Logos or Fine Copy**: Generators garble small text and distort brand marks. Keep generated images free of logos and body copy; composite locked vector/PNG marks and live HTML/CSS/layout typography on top.
- **Never Patch Garbled Text with Crude Overlays**: Do not paint colored rectangles or crude Pillow/SVG patches over broken AI text in a generated bitmap. Either **edit in place** with a targeted fix prompt or **regenerate a clean text-free plate**.
- **Never Substitute SVG for Requested Rasters**: When the task calls for a photographic, painterly, or rich raster image, do not silently output inline `<svg>` or CSS shapes as a substitute.

---

## 6. Edit-First Iteration & Lifecycle States

- **Edit Before Regenerating**: When an image is 80% right, issue a surgical edit prompt (*"keep composition, lighting, and character pose identical; remove the extra object on the left and cool the background shadows"*) rather than rolling a brand-new seed.
- **Track Explicit States**:
  - `draft` -> `generated` (rendered, unreviewed)
  - `selected` (chosen candidate, pending refinement)
  - `approved` (passed visual QA)
  - `complete` (treated, filed, manifest updated)
  - `blocked` / `replace-later` / `redesign-required` / `external-handoff`
