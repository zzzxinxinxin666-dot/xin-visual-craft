---
name: xin-visual-craft
description: "Use when designing visual systems, brand identities, logos, posters, covers, web/app layouts, slides, or generating and critiquing AI images where taste, hierarchy, anti-AI-slop discipline, reference consistency, and visual QA matter. 适用于品牌视觉、海报封面、网页/App设计、信息图、演示审美及 AI 生图工作流与视觉验收。"
metadata:
  version: "1.0.0"
  author: "xin"
---

# Xin Visual Craft

A unified visual design aesthetic standard and AI image-generation workflow for agentic production.

---

## 1. Core Belief & Studio Mindset

**Design serves the message; the message comes first.**
Design is not decoration applied on top of content—it is the intentional arrangement of meaning, hierarchy, and emotion so a viewer feels the right thing in the right order.

- **Designed vs. Assembled**: Every element is ranked and given space, scale, and contrast matching its rank. If you cannot name the single most important thing in a frame and explain why every other element exists, the piece is *assembled*, not *designed*.
- **Operate as a Studio, Switch Lead by Medium**:
  - *Art Director* sets emotional target, muses, and cuts mediocre options.
  - *Brand Researcher* verifies real facts and real brand assets before drawing.
  - *Visual Designer* owns composition, hierarchy, color, and typography.
  - *Visual QA Reviewer* judges rendered pixels—never intent.
  - Switch the lead role when the medium changes: a slide deck must not look like a webpage; an app screen must not look like a poster.
- **Judge Pixels, Not Intent**: A clever concept in notes means nothing if the rendered image or screenshot reverts to generic category defaults.

---

## 2. Quick Router by Deliverable

Load only the references and templates needed for the active deliverable:

| Deliverable / Task | Primary Workflow & Gate | Required Reference(s) |
|---|---|---|
| **Any new visual design** (taste, principles, critique) | Emotion → Muses → Hierarchy → Anti-slop audit | [aesthetic-principles.md](references/aesthetic-principles.md), [anti-slop-checklist.md](references/anti-slop-checklist.md) |
| **AI image generation & editing** | Pre-gen contract → 8-layer prompt → Reference lock → Edit-first | [image-generation-workflow.md](references/image-generation-workflow.md), [generation-contract.md](templates/generation-contract.md) |
| **Brand identity, logo, brand kit, packaging** | Intake → 3 structural routes → Isolated mark → Raster vs. vector split | [design-workflows.md](references/design-workflows.md), [direction-brief.md](templates/direction-brief.md) |
| **Posters, covers, social cards** | 5-dimension selector → Safe margins → Typographic hierarchy | [image-generation-workflow.md](references/image-generation-workflow.md), [composition-and-color.md](references/composition-and-color.md) |
| **Website, landing page, personal IP site** | 5-stage reference-to-code → `C0–C3` render contracts → Static fidelity first | [design-workflows.md](references/design-workflows.md), [composition-and-color.md](references/composition-and-color.md) |
| **UI handoff & pixel-fidelity implementation** | PRD/Tech context → Frozen source + tokens + assets → Static mock → Real data | [design-workflows.md](references/design-workflows.md) |
| **Slides & presentation aesthetics** | Content structure → 4-dimension reference deconstruction → Cross-slide spec | [design-workflows.md](references/design-workflows.md) |
| **Visual QA & capturing user taste** | 2-round polish loop → 6-axis asset audit → Taste Rule capture | [visual-qa-and-taste-loop.md](references/visual-qa-and-taste-loop.md), [visual-qa-ledger.md](templates/visual-qa-ledger.md) |

---

## 3. Universal Non-Negotiables

1. **3-Direction Structural Gate**: For any new visual design, explore **3 genuinely different structural and emotional directions** (not 3 color swaps of one layout) before scaling into production. Stop and let the user choose unless the user explicitly waives the gate or is iterating on an already-approved direction.
2. **Real Facts & Real Assets First**: Verify product names, versions, dates, and claims before designing. Use real logos, product screenshots, and licensed/open-collection photography where real entities appear. Never fabricate customer portraits, testimonials, metrics, or brand logos.
3. **Anti-AI-Slop Hard Bans**: Explicitly audit against [anti-slop-checklist.md](references/anti-slop-checklist.md). Never pass off unexamined defaults (left-text/right-image hero reflex, purple-to-blue gradients, `rounded-lg` + left accent rail cards, eyebrow dots, fake `01/02/03` numbering, generic bokeh/neon/clay 3D) as intentional design.
4. **Readability Floors (No Exceptions)**:
   - Web body copy: `>= 14px` (prefer `16–20px`), labels `>= 12px`
   - Presentation / deck body: `>= 24px`, labels `>= 16px`
   - Mobile long-form image (`1080px` wide): body `>= 36px`, labels `>= 28px`
   - Text-to-background contrast: `>= 4.5:1`
   - Headlines: `<= 2` lines at every target viewport.
5. **No Baked Logos or Fine Copy in Raster Images**: Do not ask image generators to bake final brand logos, dense paragraphs, or small UI text into bitmap scenes. Render clean visual plates with defined safe areas and overlay locked marks/type in layout. Never paint crude patches over garbled AI text—edit in place or regenerate cleanly.
6. **Raster vs. Vector Integrity**: Never silently substitute inline SVG or HTML blocks when a raster photograph, illustration, or bitmap asset is requested. Conversely, a raster PNG wrapped inside an `<svg>` tag is **not** an editable vector logo.
7. **Explicit Asset Lifecycle States**: Track every asset honestly using one state: `draft`, `generated`, `selected`, `approved`, `complete`, `blocked`, `replace-later`, `redesign-required`, or `external-handoff`. An API-successful generation is `generated`, never `approved`.

---

## 4. Compact End-to-End Execution Loop

```text
1. Scope Depth       -> Revolution (3 routes) | Evolution (deltas on core) | Optimization (execution fix)
2. Brief & Fingerprint -> Lock emotional target, muses, palette roles, type roles, never-list
3. 3 Directions      -> Present 3 structurally distinct concepts -> User picks 1 (Gate)
4. Production Contract -> Fill generation contract / render contract (C0-C3) + asset split
5. Locked Execution  -> Canonical anchor first -> reference-locked siblings / static pixel-first code
6. 2-Round Visual QA -> Inspect 100% + thumbnail + responsive -> list top 3 defects -> fix -> re-check
7. Taste Capture     -> Distill user corrections into reusable class-level Taste Rules
```

---

## 5. Reference & Template Map

### References (`references/`)
- [aesthetic-principles.md](references/aesthetic-principles.md) — Core design philosophy, muse abstraction, distinctiveness tests, and depth scoping.
- [anti-slop-checklist.md](references/anti-slop-checklist.md) — 6-category catalog of AI/template tells and execution defects.
- [image-generation-workflow.md](references/image-generation-workflow.md) — Provider-agnostic 8-layer prompt recipe, reference-locking, multi-format rules, and edit-first iteration.
- [design-workflows.md](references/design-workflows.md) — Deliverable-specific pipelines for Brand/VI, Web Reference-to-Code, UI Handoff Fidelity, and Slides.
- [composition-and-color.md](references/composition-and-color.md) — 10 hero anchors, section rhythm, layout frameworks, OKLCH 5-stop color systems, and unified photo grading.
- [visual-qa-and-taste-loop.md](references/visual-qa-and-taste-loop.md) — 2-round polish loop, 6-axis asset audit, and turning user corrections into Taste Rules.

### Templates (`templates/`)
- [direction-brief.md](templates/direction-brief.md) — Structured 3-direction exploration and gate approval template.
- [generation-contract.md](templates/generation-contract.md) — Pre-generation contract and 8-layer prompt worksheet.
- [visual-qa-ledger.md](templates/visual-qa-ledger.md) — Section/asset visual QA and fidelity ledger template.
