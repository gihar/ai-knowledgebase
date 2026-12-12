---
source_url: https://raw.githubusercontent.com/Jaksenc/icon-design/da41f91f2d72e467571eb4332a8c0d113279b795/skills/icon-design/SKILL.md
ingested: 2026-12-12
sha256: 5bd4d3c3bbb6fe8c274a37f24e7f46551b2538c2c7cf01c7d2826e8f0735093a
---
# Icon Design — документация по коммиту `da41f91`

[README](https://github.com/Jaksenc/icon-design/blob/da41f91f2d72e467571eb4332a8c0d113279b795/README.md) · [SKILL.md](https://github.com/Jaksenc/icon-design/blob/da41f91f2d72e467571eb4332a8c0d113279b795/skills/icon-design/SKILL.md) · [Лицензия](https://github.com/Jaksenc/icon-design/blob/da41f91f2d72e467571eb4332a8c0d113279b795/LICENSE).

Ниже — зафиксированный текст `SKILL.md`. SHA256 исходного файла: `b92287dfbf65107f0a4a950722fe4fc5849a03f886525945e51e5fc33ec4a5e2`.

````markdown
---
name: icon-design
description: Work with existing icon systems or create and deliver a custom family. Use for requests like “add a custom icon matching Lucide,” “fix misaligned toolbar icons,” “audit inconsistent SVGs,” “pick a better icon for sharing,” or “trace this screenshot or logo into SVG.”
---

# Icon Design

## Start with the host system and scope

Identify the outcome and the first open decision. Preserve established choices.
Check the host package, `<Icon>` wrapper, assets, and tokens before choosing a Glyph.

1. **Reuse** the host set for standard Concepts. Honor existing Bindings.
2. **Use the authoritative source** when the Glyph exists as a design export or repo asset.
3. **Draw a custom match** for a gap. Match the host geometry, paint, and wrapper.

For a new family, start with family rules and a Calibration specimen.
For brand marks, favicons, cursors, or sprites, follow the [asset boundaries](references/choose-a-symbol.md#adjacent-symbols).

## Read the required references before acting

Read the single primary reference for the task before acting.
Open a second reference only when another decision is genuinely open. Count linked references within this limit.
Skip unused rows. Skip System decisions, Choose a symbol, and Delivery when icon names, canvas rules, and output paths are already given.

| Decision or task | Reference |
| --- | --- |
| Decide if an icon helps, choose a Concept or Metaphor, or check adjacent asset boundaries | [Choose a symbol](references/choose-a-symbol.md) |
| Match or reconstruct a supplied reference 1:1 | [Reference matching](references/reference-matching.md) |
| Integrate, align, or debug an icon in a live screen or control | [Interface integration](references/interface-design.md) |
| Establish, infer, or change family rules or a Calibration specimen | [System decisions](references/system-decisions.md) |
| Explore visual character | [Design principles](references/design-principles.md) |
| Draw a new or host-matched SVG, cutout, variant, or token-based or multi-tone Glyph | [Vector construction](references/vector-construction.md) |
| Edit an existing Glyph or diagnose its weight, bounds, or fit in a squint comparison | [Optical review](references/optical-review.md) |
| Run a read-only review, codebase SVG audit, or Visual pass | [Review loop](references/review-loop.md) |
| Package Exports, check a Manifest, or plan a compatible migration | [Delivery](references/delivery.md) |

## Verify and reply

For a decision alone, give the decision and its evidence.
For SVG work, run [`icon_tool.py audit`](references/tooling.md#audit) on the target paths to find structural defects.
For a [Visual pass](references/review-loop.md#visual-pass), inspect every Export beside text at Use size on Light and Dark backgrounds. Inspect a separate enlarged Render for defects.
For a refinement, follow the [before-and-after check](references/review-loop.md#correct-and-recheck).
Report the result and display conditions. Use the [reply format](references/review-loop.md#reply-format) for audits, family contracts, handoffs, or an unverified Visual pass.
````

## Лицензия исходного текста

```text
MIT License

Copyright (c) 2026 Jaksen

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
