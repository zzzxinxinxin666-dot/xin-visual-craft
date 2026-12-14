# Visual QA & Taste Loop

First drafts are hypotheses. Every visual deliverable must pass structured pixel inspection before handoff, and every user correction must feed back into durable Taste Rules.

---

## 1. The 2-Round Adversarial Polish Loop

Never deliver an uninspected first render.

1. **Capture at full fidelity**:
   - Web/UI: Capture full-page and per-viewport screenshots (`1440px` desktop, `768px` tablet, `390px` mobile).
   - Raster/Posters/Brand Kits: Open the output image at **100% zoom** AND at **thumbnail size** (`~240px` wide) AND **in place** inside its target layout/feed.
2. **Round 1 Critique**: Name the **top 3 most damaging defects** across hierarchy, anti-slop tells, anatomy/text integrity, contrast, crop, and spacing. Fix them.
3. **Round 2 Critique**: Re-capture and inspect again. Repeat until you cannot find 3 concrete defects worth fixing, and record findings in [visual-qa-ledger.md](../templates/visual-qa-ledger.md).

---

## 2. Six-Axis Audit for Generated Images

Check every generated raster asset side-by-side against its Generation Contract and Reference Image:

1. **Scene Type**: Matches requested medium (photo vs. flat illustration vs. UI mock vs. texture).
2. **Object Inventory**: All required objects present; zero hallucinated clutter or missing limbs/details.
3. **Composition & Safe Area**: Focal point and negative space match contract; no cramped edges or dead-center accidents.
4. **Palette & Lighting**: Dominant colors match hex anchors; single coherent light direction; natural shadow falloff.
5. **Code/Text Separation**: Clean visual plate with zero baked-in garbled text, fake UI chrome, or unrequested logos.
6. **Zero Forbidden Fusion**: Independent foreground objects do not share inseparable shadows, reflections, or occlusions with background layers that must reflow or swap later.

**Verdict per image**: `approve` | `edit` (specify exact surgical prompt) | `re-prompt` (specify what failed and why) | `reject` (quarantine outside approved asset folders).

---

## 3. Corrections Become Rules (The Taste Loop)

A correction the user makes once should never need to be made twice in future sessions.

### Collect Four Signals
1. **Explicit Correction**: *"No, use a subtle tonal step instead of a border."*
2. **Silent Edit**: User manually tweaks a value, spacing, or color after generation.
3. **Repeated Nudge**: *"Smaller... still too heavy... okay."* -> Record the final landing state, not intermediate steps.
4. **Revert or Pick**: Rejecting A in favor of B -> Ask or infer the underlying visual reason.

### Filter & Write Clean Rules
- **Keep only reusable class-level rules**: Skip one-off copy edits or single-campaign tweaks. Write for a *class of components or images* (e.g., *"Raised cards separate via surface tone step, never `1px` solid borders"*), not one specific page.
- **Tighten before adding**: Sharpen an existing rule with exact numbers/tokens rather than creating duplicates.
- **Mark inferred reasons honestly**: If the user didn't state *why*, label the rationale `*inferred*` and confirm before saving permanently.
- **Precedence**: `Brand Core` > `Fixed Design System` > `Taste Rules` > `Skill Defaults`. A Taste Rule may tighten defaults, never silently break the brand core.
