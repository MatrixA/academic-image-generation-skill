---
name: academic-image-generation
description: "Create, audit, and improve academic figures against target conference or journal standards. Supports two paths: GPT-image-2 generation for new illustrations/infographics/visual abstracts, and programmatic-figure repair where Codex or Gemini edits plotting code after Gemini visual critique. Use when scholarly visuals must match venue width, typography, color/accessibility, density, and publication tone, with Gemini auditing until accepted."
---

# Academic Image Generation

## Decision

Choose one path:

- **AI-generated:** new conceptual illustration, infographic, visual abstract, or mechanism diagram. Use GPT-image-2.
- **Programmatic:** figure is produced by code (Matplotlib, Seaborn, Plotly, R, TikZ, Graphviz, Mermaid, etc.). Do not use GPT-image-2 unless the user asks for a generated replacement.

## Preflight

Before generation or code edits:

1. Know the target conference/journal and whether the figure is one-column or double-column. Ask only for these if missing; do not ask a separate color/style question.
2. Treat the target venue/journal as source of truth for width, typography, density, color, contrast, accessibility, format, caption compatibility, and tone.
3. Resolve standards in this order: user/workspace requirements; official author kit/proceedings/template/journal instructions; recent accepted papers only as secondary style reference; fallback profile if target-specific details are unavailable.
4. Fallback profile: white/light background, restrained colorblind-safe and grayscale-legible palette, large labels, few essential elements, vector-like schematic marks, no decorative gradients/3D/stock imagery, no unsupported claims.
5. Record standard sources, assumptions, figure brief, exact labels/data constraints, commands, and output paths in `iteration-log.md`.

## AI-Generated Path

1. Generate exactly four diverse first-pass variants with GPT-image-2:
   - conceptual overview / visual abstract
   - process or pipeline diagram
   - mechanism / architecture / causal schematic
   - data-forward infographic or multi-panel figure
2. Run the local quality gate. Regenerate failed candidates before showing them.
3. Save `variant-01.png` through `variant-04.png`; ask the user to choose one. Do not pick for them unless asked.
4. Save the chosen image as `selected-v1.png`.
5. Audit with Gemini using `references/gemini-cli-image-audit.md` and `references/gemini-academic-figure-audit.md`.
6. If Gemini returns `accept`, stop. Otherwise revise from the selected image and audit:
   - Preserve the chosen layout family and approved content.
   - Apply only critique-backed changes.
   - Use reference/edit generation if available; otherwise keep the previous image visible in context and state the limitation in `iteration-log.md`.
7. Repeat local gate -> Gemini audit -> targeted revision until Gemini returns `accept`, the user stops, or a blocker appears.

## Programmatic Path

1. Locate the figure output and source code. In this repo, prefer `code/src/plot/` for reusable plotting, `code/src/calculate/` for numbers, and `code/results/` for working outputs unless LaTeX already references the figure.
2. Reproduce the current figure. Record command, source files, output path, and environment limitations.
3. Run the local quality gate, then Gemini audit.
4. Convert Gemini critique into deterministic plotting changes: size, font, label wrapping, legend, palette, line/marker width, subplot spacing, annotations, axis formatting, DPI/export format.
5. Patch code, not generated images.
   - Default: Codex patches the code.
   - Optional: if the user explicitly wants Gemini to patch, use the bounded patch mode in `references/gemini-cli-image-audit.md`.
6. Codex must review every diff before rerun, regardless of who patched it. Reject changes to data loading, filters, aggregations, statistics, claims, unrelated code, or paths unless explicitly intended.
7. Rerun the exact generation command, inspect the new image locally, then send it back to Gemini.
8. Repeat patch -> diff review -> rerun -> local review -> Gemini audit until `accept`, user stop, or blocker.

## Local Quality Gate

Before showing variants, before Gemini audits, and after programmatic reruns, inspect the image locally. Fail or revise if:

- target venue tone/standard is not met
- text is too small for the declared width
- labels are distorted, misspelled, wrong, or too many
- critical categories rely only on color
- unsupported numbers, citations, empirical claims, or causal claims appear
- layout is crowded, decorative, ambiguous, or depends on long in-image prose
- code-generated output changed data semantics or did not reflect the intended patch

For one-column figures, bias toward fewer elements, large labels, grayscale-safe encodings, and abstract schematic marks.

## Output Policy

Keep working artifacts under `code/results/academic_images/<task-slug>/` by default:

- `variant-01.png` ... `variant-04.png` for AI first pass
- `selected-vN.png` for AI revisions
- `program-vN.png` for code-generated revisions
- `audit-vN.md` for raw Gemini output
- `audit-instructions-vN.md` for reproducible Gemini prompts
- `iteration-log.md` for sources, commands, decisions, and status

Only copy final assets to root `figures/` when referenced by venue LaTeX.

## Completion

Report:

- final image path
- Gemini final verdict
- selected-variant lineage or programmatic source-file lineage
- changed source files and reproduction command for programmatic figures
- remaining risks, especially text accuracy, data fidelity, and venue compliance
