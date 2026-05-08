# Gemini CLI Image Audit

Use this procedure to run the Gemini audit loop on generated academic figures.

## Preferred Non-Interactive Call

Use Gemini CLI in headless mode and attach the image directly in the top-level `-p` prompt:

```bash
gemini -m gemini-2.5-pro \
  -p "@.gemini-audit/<task-slug>/selected-v1.png @.gemini-audit/<task-slug>/audit-instructions-v1.md" \
  --output-format text
```

Key rule: the image `@...png` must appear directly in the top-level `-p` string. If the top-level prompt only references a Markdown prompt file, and the image path is nested inside that Markdown file, Gemini may read the path as text instead of attaching the image as multimodal input.

For long-running automated calls, wrap with a timeout:

```bash
timeout 240s gemini -m gemini-2.5-pro \
  -p "@.gemini-audit/<task-slug>/selected-v1.png @.gemini-audit/<task-slug>/audit-instructions-v1.md" \
  --output-format text
```

Save the command output verbatim as `audit-vN.md` in the canonical results directory. Do not rely only on a hand summary; the raw critique is the audit record.

## Image Path Handling

Gemini CLI respects `.gitignore` / `.geminiignore`. In this repository, `code/results/` is ignored, so Gemini may refuse to read images stored there.

When the selected image is ignored:

1. Copy the selected image into a non-ignored scratch directory such as `.gemini-audit/<task-slug>/`.
2. Copy or create the audit instruction Markdown in the same scratch directory.
3. Run Gemini with direct top-level references to both files.
4. Save Gemini's output back to the canonical results directory as `audit-vN.md`.
5. Delete the scratch directory after the audit completes.

Copy files rather than moving them. The canonical artifacts remain under `code/results/academic_images/<task-slug>/`.

Do not add the scratch directory to `.gitignore` or `.geminiignore`; Gemini may refuse to read ignored inputs. Instead, delete scratch files after the audit.

## Useful Syntax

- `@path/to/image.png`: attach an image or other supported media file.
- `@{path/to/image.png}`: explicit attachment syntax, useful inside custom command templates.
- `@path/to/dir/`: recursively attach files in a directory, subject to ignore rules. Avoid this for figure audits unless intentionally batch-reviewing a set.
- `-p` / `--prompt`: one-shot non-interactive prompt.
- `-i` / `--prompt-interactive`: run an initial prompt and continue interactively.
- `-m` / `--model`: pin a model such as `gemini-2.5-pro`.
- `-y` / `--yolo`: auto-approve tool calls. Do not use by default for audits; direct image audits should not need write access.

## Minimum Audit Inputs

The audit instruction file should include:

- target conference or journal
- resolved target-standard profile
- one-column or double-column width
- figure brief and required claims
- exact labels or text constraints
- for code-generated figures: source file path(s), generation command, output path, and which aspects may be changed safely
- the required Markdown output sections from `gemini-academic-figure-audit.md`

Keep the selected image path out of the audit instruction file unless it is also present directly in the top-level `-p` string.

## Optional Code Patch Mode

Use this only for programmatically generated figures when the user explicitly wants Gemini to edit plotting code directly.

Prefer `auto_edit`, not `yolo`, and bound the editable file set:

```bash
timeout 240s gemini -m gemini-2.5-pro \
  --approval-mode auto_edit \
  -p "@.gemini-audit/<task-slug>/program-vN.png @.gemini-audit/<task-slug>/audit-vN.md @.gemini-audit/<task-slug>/patch-instructions-vN.md" \
  --output-format text
```

Patch instructions must say:

- editable source files
- generation command and output path
- allowed changes: figure size/aspect, fonts, label wrapping, palette, line/marker widths, legend, subplot spacing, annotations, axes, export DPI/format
- forbidden changes: data loading semantics, filters, aggregations, statistics, numeric claims, unrelated refactors, output paths unless necessary
- required response: changed files, visual issue addressed, remaining concerns

After Gemini patches code, Codex must inspect the full diff, reject data/claim/path regressions, rerun the figure command, inspect the output, and send the revised figure back to Gemini unless the user stops.

## Attachment Sanity Check

After Gemini returns an audit, check whether the critique describes the actual selected image.

Rerun the audit if Gemini mentions:

- panel names, labels, colors, icons, or layouts that are not visible in the selected image
- missing/extra panels that do not exist
- a verdict that depends on a feature absent from the selected image

For uncertain cases, run a short direct-image probe:

```bash
gemini -m gemini-2.5-pro \
  -p "@.gemini-audit/<task-slug>/selected-vN.png Briefly describe the visible layout and largest labels." \
  --output-format text
```

Use this only to verify attachment behavior, not as a substitute for the full audit.

## Failure Handling

If Gemini fails due to transient upstream errors such as HTTP 502:

1. Retry once with an explicit model, preferably `-m gemini-2.5-pro`.
2. Use a timeout, normally 180-240 seconds.
3. If the second attempt fails, stop and report that Gemini is unavailable. Do not silently substitute a self-review.

If a Gemini process hangs, stop it before finishing the task. Do not leave background CLI sessions running.

## ACP Mode

Do not use Gemini ACP mode as the default path for figure audits.

ACP mode (`gemini --acp`) is for programmatic control by an ACP client, primarily IDEs or custom developer-tool integrations. It communicates over stdio using JSON-RPC, supports session-style operations such as initialize/authenticate/newSession/prompt/cancel, and proxies file-system access through the ACP client.

Use ACP only when building or using a real ACP client that benefits from persistent sessions, cancellation, client-mediated filesystem permissions, or IDE/MCP tool integration. For this skill's normal audit loop, prefer the non-interactive command above because it is simpler, scriptable, easier to log, and directly supports explicit `@image.png` attachment in the prompt.

If ACP is used, the ACP client must still ensure the selected image is available to Gemini as multimodal input and is not blocked by `.gitignore` / `.geminiignore`. Keep the same canonical artifact policy: save audits and final images under `code/results/academic_images/<task-slug>/`, and treat ACP workspace copies as scratch inputs.
