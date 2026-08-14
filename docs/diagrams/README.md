# Diagrams

Editorial figures follow [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design). GitHub READMEs show the PNG. The HTML is the authored source. Mermaid from `PAPER.md` is archived, not discarded.

```text
mermaid/     original PAPER.md fenced blocks (.mmd)
html/        diagram-design standalone figures
png/         README screenshots (diagram SVG only)
FIDELITY.md  what the redraw merged, collapsed, or dropped
```

## Dials used

| Figure | Type | Size | Detail | Audience | Variant |
|---|---|---|---|---|---|
| System context | Architecture | doc-wide | balanced | engineer | light |
| Control / data planes | Architecture | doc-wide | balanced | engineer | light |
| Research fabric | Loop | doc-wide | balanced | engineer | light |

Skin: shipped default (`profile: default` in `.diagram-design`). Brand onboarding was not run.

## Regenerate PNG

From repo root, with Playwright Chromium installed:

```bash
python3 .grok/skills/diagram-design/scripts/self_check.py docs/diagrams/html/01-system-context.html
# then the export snippet in the skill's references/export.md
```

`PAPER.md` still contains the mermaid blocks. That is the paper invariant. The README does not.
