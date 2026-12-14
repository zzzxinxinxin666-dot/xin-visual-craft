# xin-visual-craft

Consolidated visual design aesthetic standards, anti-AI-slop rules, and provider-agnostic AI image-generation workflows for AI coding & creative agents.

将视觉设计审美标准、反 AI 模板化（Anti-AI-Slop）清单与 AI 生图 / 视觉验收工作流沉淀为一套统一、可移植的 Agent Skill。

---

## What It Covers

- **Aesthetic Principles (`references/aesthetic-principles.md`)**: Message-first hierarchy, *Designed vs. Assembled*, restraint, contrast over competition, muse abstraction, and four distinctiveness tests (*Cover-the-Logo*, *Competitor Cluster*, *Grey-Block*, *Carry-Through*).
- **Anti-AI-Slop Checklist (`references/anti-slop-checklist.md`)**: Explicit 6-category audit covering layout, color/material, typography, AI image generation artifacts, copy clichés, and execution defects.
- **AI Image Generation Workflow (`references/image-generation-workflow.md`)**: Pre-generation contracts, 8-layer structured prompt recipe, identity vs. material reference locking, multi-format rules (brand kits, 1-image-per-section web comps, character/IP sheets, posters/covers), and edit-first iteration.
- **Design Workflows & Hard Gates (`references/design-workflows.md`)**: 3-direction structural gate, brand/VI raster-vs-vector separation, 5-stage website reference-to-code (`C0–C3` render contracts & 3-axis asset splitting), UI handoff fidelity, and slide aesthetic deconstruction.
- **Composition & Color (`references/composition-and-color.md`)**: 10 hero anchors breaking the left-text/right-image reflex, section rhythm, OKLCH 5-stop palettes, and unified imagery grading.
- **Visual QA & Taste Loop (`references/visual-qa-and-taste-loop.md`)**: 2-round adversarial polish loop, 6-axis asset audit, and turning user corrections into reusable class-level Taste Rules.
- **Ready-to-Use Templates (`templates/`)**: `direction-brief.md`, `generation-contract.md`, and `visual-qa-ledger.md`.

---

## Repository Structure

```text
xin-visual-craft/
├── SKILL.md
├── README.md
├── LICENSE
├── .gitignore
├── references/
│   ├── aesthetic-principles.md
│   ├── anti-slop-checklist.md
│   ├── composition-and-color.md
│   ├── design-workflows.md
│   ├── image-generation-workflow.md
│   └── visual-qa-and-taste-loop.md
└── templates/
    ├── direction-brief.md
    ├── generation-contract.md
    └── visual-qa-ledger.md
```

---

## Installation

### Option 1: Skills CLI (`npx skills`)
```bash
npx skills add zzzxinxinxin666-dot/xin-visual-craft
```

### Option 2: Manual Clone
Clone into your agent's skills directory (e.g., `~/.agents/skills/xin-visual-craft`, `~/.codex/skills/xin-visual-craft`, or `~/.claude/skills/xin-visual-craft`):

```bash
git clone https://github.com/zzzxinxinxin666-dot/xin-visual-craft.git ~/.agents/skills/xin-visual-craft
```

---

## License

MIT License. See [LICENSE](LICENSE).
