# Design Workflows & Hard Gates

Deliverable-specific pipelines and quality gates. Select the workflow that matches the requested artifact; never run competing full pipelines for a single small deliverable.

---

## 1. The 3-Direction Structural Gate (Universal for New Visuals)

Whenever creating a **new** visual identity, website, deck aesthetic, poster series, or key visual:

1. **Propose 3 genuinely distinct routes** (varying emotional target, muse abstraction, composition anchor, and typographic voice—never 3 palette swaps of one layout).
2. **Present concrete first drafts**:
   - Web / Prototype / Infographic: 1 full screen/HTML or 1 hero visual per direction
   - Deck / Slides: 2 representative slides per direction
   - Poster / Cover / Single Image: 1 finished candidate image per direction
3. **Stop and let the user choose**. Record the chosen direction and rationale before scaling to full production.
4. **Exemptions**: Only skip when (a) the user explicitly requests skipping, (b) iterating inside an already-approved direction, or (c) performing purely mechanical format conversions.

---

## 2. Brand & Visual Identity Workflow

```text
Intake & Facts -> 3 Structural Routes -> Isolated Mark Exploration -> Reference-Locked Refinement -> Application Matrix
```

- **Intake**: Lock brand name, industry, audience, positioning, emotional target, muses, primary surfaces, and avoid-list.
- **Isolated Mark First**: Explore one mark/wordmark family per image. Do not mix unsettled logos with mockups, alphabets, and packaging on the same exploration sheet.
- **Raster vs. Vector Separation**:
  - Use **image generation** for raster logo concepts, atmospheric brand-kit boards, and application scenes.
  - Use **true vector construction** for editable production logos. **A PNG wrapped inside an `<svg>` is NOT an editable vector logo.**
- **Reference-Locked Refinement**: Once a mark is approved, lock its silhouette, negative space, stroke weights, and proportions. Derive light/dark, monochrome, icon/avatar, and lockup variants directly from that approved master.
- **Application Matrix**: Propose only the touchpoints the brand actually uses (social avatars, web hero, packaging, stationery, signage) and mark each `required`, `optional`, or `not-applicable`.

---

## 3. Website & Personal Site Reference-to-Code (5 Stages)

Do not jump straight into writing HTML/CSS for high-craft or reference-driven sites. Follow five gated stages:

### Stage 1 — Fact-Checked Content & Style Lock
- Verify all real facts, dates, product versions, and proof links.
- Define site form (single page, portfolio + case studies, product landing) and section plan—never default to a stock 6-section SaaS template.
- Propose up to 3 visual directions with concrete screen descriptions and lock one.

### Stage 2 — Per-Section Reference Lock & Render Contracts
- Lock a site-wide **Style Fingerprint** (exact hex roles, display/body/label type roles, chrome/radius/shadow language, photo grade, spacing rhythm, 1 signature motif).
- Generate **1 horizontal reference image per section** (Hero anchor first, siblings locked to it).
- Assign every section a **Render Contract**:
  - `C0 code-only`: Typography, layout, and simple CSS/SVG geometry; zero section-specific raster assets.
  - `C1 integrated-scene`: Live code UI/text overlaid on one clean visual plate with defined text safe area.
  - `C2 independent-media`: Code shell + 1–3 independent photos, screenshots, or product mocks.
  - `C3 scene-plus-identity`: One integrated scene + one real-source portrait, official logo, or product shot.
- Run 4-way review before proceeding: **Visual Meaning** (3-second clarity, single focal point), **Consistency** (matches Style Fingerprint), **Rhythm** (passes Grey-Block Test), **Implementability** (clean code/raster separation).

### Stage 3 — 3-Axis Asset Splitting
Before generating or coding, classify every visual element across 3 axes:
1. **Boundary**: Only split into separate files when independent interaction, replacement, semantic meaning, or responsive reflow requires it; merge static overlapping objects with shared shadows/perspective into one `fusion group`.
2. **Medium**: `code-native` (live text, DOM layout, solid fills, standard icons, simple CSS/SVG) vs. `raster` (photography, tactile textures, complex illustration, 3D, realistic lighting/reflections).
3. **Layer**: `integrated-scene` (section-bound visual plate) vs. `independent-media` (swappable foreground photo/avatar/mock).

### Stage 4 — Asset Generation, 6-Axis Audit & Build Brief
- Generate/collect only approved assets using stable semantic filenames.
- Audit every generated asset on 6 axes (scene type, object inventory, composition/whitespace, palette/light, clean separation from code UI, zero forbidden cross-boundary shadows).
- Lock a concise **Build Brief** (design tokens sampled from approved assets, global chrome, section order, QA targets).

### Stage 5 — High-Fidelity Static Build -> Real Data -> Componentization
- Build **static pixel-fidelity** first with fixed data and locked aspect-ratio containers (`object-fit`).
- Run multi-viewport Screenshot QA (`1440px`, `768px`, `390px`) side-by-side against the locked references.
- Integrate real data only after static fidelity passes; refactor into clean components only after real-data integration passes.

---

## 4. UI Handoff Fidelity Discipline

- Never treat a single JPEG/PNG screenshot as a complete engineering handoff.
- Require: (1) PRD / technical context, (2) frozen visual source of truth, (3) explicit `tokens` (colors, type scale, spacing, radii, shadows, states), (4) isolated `assets/`, (5) static pixel-fidelity mock + screenshot QA before wiring business logic/APIs.

---

## 5. Slide & Presentation Aesthetic Workflow

1. **Structure Gate First**: Never style unorganized text. Confirm each slide's core claim, 3-second takeaway, and logical relationship (comparison, sequence, hierarchy, data).
2. **4-Dimension Reference Deconstruction**: When analyzing or replicating a strong slide reference, break it down across:
   - **Style** (mood, visual metaphors, material)
   - **Layout** (grid, reading path, whitespace ratio, wireframe)
   - **Color** (ground, surface, primary ink, 1 protected accent)
   - **Assets** (photo grade, icon stroke consistency, diagram style)
3. **Cross-Slide Design Spec**: Lock master margins, title placement, type scale (`body >= 24px`, `label >= 16px`), and chart/icon rules across the entire deck so slides never look like mismatched templates.
4. **Asset Admission Check**: Before placing any image/icon onto a slide, verify it matches the deck's palette, lighting, and stroke language—remove backgrounds, unify color grade, or replace mismatched clip-art.
