# paper-writing

**English** · [简体中文](README.zh-CN.md)

A Codex skill for writing, translating, revising and illustrating research papers, reviews and theses in English and Chinese. Check claims against the latest draft, citations and existing experimental records. Includes worked guidance for energy engineering and AI.

## Try it

```text
$paper-writing Revise only the abstract. Keep the values and comparators
from Table 3. Check the scope of the conclusion against the simulation
study. Return a replacement abstract without running new experiments.
```

For a localization study on a simulated pipeline, expect the abstract to identify the simulation conditions, baseline and change in localization error. Field performance requires field evidence. A review-only request leaves the manuscript untouched and returns findings with reasons.

## Install

[English skill](en/paper-writing/SKILL.md) · [中文技能](zh-CN/paper-writing/SKILL.md) · [Codex skills guide](https://learn.chatgpt.com/docs/build-skills)

Both editions use the same invocation name. Choose one. To install the English edition, send this request to Codex.

```text
$skill-installer Install the skill at https://github.com/codingmagical/paper-writing/tree/main/en/paper-writing
```

For a manual install, copy the entire `en/paper-writing/` or `zh-CN/paper-writing/` folder into `~/.agents/skills/` for your account or `.agents/skills/` in a project. The user-level entry point should be `~/.agents/skills/paper-writing/SKILL.md`. Back up an existing copy before updating and avoid duplicates in other skill roots.

## Choose the scope

| Task | What to supply | What to expect |
| --- | --- | --- |
| Draft a paper from results | Actual settings, outputs, figures, references and journal requirements | Draft and check each section against the sources, then deliver one manuscript in publication order. |
| Revise Methods | Latest manual edits, equations and overview | Inputs, outputs and mechanisms agree. Sample counts and run-specific parameters stay in the case study. |
| Polish a full paper | Venue template, manuscript, figure sources and references | Author edits preserved, with checks on prose, equations, figures, citations and rendered pages |
| Reply to reviewers | Original comments, revised manuscript and existing controls | Point-by-point evidence and locations, separating changes made from planned work |
| Redraw a figure | The question the figure answers, data or editable source | Use `paperdraw` for methods and the appropriate plotting tool for data. Check size and editability. |

## Companion skills

| Use | Skills |
| --- | --- |
| Contribution and evidence | `anti-defensive-writing` with optional `anti-defensive-writing-en` |
| Explicit request to remove machine-like academic wording | `paper-de-ai` and its MCP diagnostic on the original. Ordinary editing uses context. |
| Method overviews, architectures, workflows and detailed mechanisms | `paperdraw` for drawing, refinement and proofreading |
| Raster reconstruction and data plots | `img2pptx` for reconstruction, `sci-figure` required for result plots, directly or via `sci-paper-draw` |

Install companion skills separately as needed. Confirm permission before sharing materials with an external drawing service. Image generation, Office, MathType and specialist diagnostics require suitable runtimes. Missing checks should be disclosed. Language diagnostics locate possible editing issues and cannot establish authorship or promise detector scores.

Use [sci-experiments](https://github.com/codingmagical/sci-experiments) to add controls, change splits, train models or run simulations. Existing results can go straight into writing.

## Further reading

[Full manuscript workflow](en/paper-writing/references/manuscript-polishing-workflow.md) · [Energy and AI papers](en/paper-writing/references/energy-ai-manuscript.md) · [Figures](en/paper-writing/references/figure-plotting-guidelines.md) · [Argument and citations](en/paper-writing/references/argument.md) · [Reviewer responses](en/paper-writing/references/reviewer-response.md) · [Meaning checks](en/paper-writing/references/style-audit-routing.md) · [Sources](en/paper-writing/references/sources.md)

The bundled [Anti-Defensive Writing](en/paper-writing/references/anti-defensive-writing.md) retains its [original license](en/paper-writing/references/anti-defensive-writing-LICENSE.txt).
