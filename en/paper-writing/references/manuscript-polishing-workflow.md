# Writing, revising and formatting a journal manuscript

Use this workflow for complete Chinese or English papers, including new drafts and major revisions for SCI submission, for example to a Q2 or higher journal.

## 1. Drafting in sections and protecting the original

### Keep a verifiable draft when writing from experimental results

1. **Before writing**, map the requested manuscript and venue template to the final sections in reading order, including a separate Related Work section when required. Use existing notes or result indices to locate each question, supporting record or paper, figure, table and equation. Check data and comparison conditions before deciding what can be claimed.
2. **For each section**, follow the drafting order in the skill entry point and consult the matching guidance in part 2. Draft setup and results in separate passes even when they share a chapter. Write the prose, then check its key numbers, terminology, method steps and citations against the sources. Inspect the actual displays and equations as well as their numbers.
3. **After each section**, for file tasks write the section to the same working manuscript. Read it back and check continuity with existing sections. Briefly record its location, evidence checked, open items and next section outside the paper. For chat-only requests perform the same checks within the task without creating files or sending each draft separately.
4. **On resumption or after data change**, reopen the current manuscript and corresponding evidence. Continue from the first unfinished or invalidated point. Preserve verified passages and the author's edits. A change in comparator, denominator or scope of evidence calls for rechecking affected values, displays, abstract and conclusions wherever they recur.
5. **After assembly**, check that every required section contains substantive prose. Trace each contribution to its comparisons and results and each key number to its source. Apply parts 3 and 4 to language, formatting and delivery. Keep review notes and outstanding items outside the paper and report the effects of any remaining gaps.

For example, if the source table shows lower mean error but higher peak error, discuss both in Results. If the abstract or conclusion still claims that all error metrics improved, narrow the statement and check it against the same table again.

### Existing manuscripts and templates

For successive edits, update the latest file in place after saving the previous version in `历史版本`. Respect read-only requests, specified delivery paths and text-only tasks. Prefer Microsoft Office for Office documents. Check template comments, styles, inline objects, headers and footers. Report template-driven changes outside the authorized scope separately.

Identify the designated current draft, figures, supporting files and manual edits. Give the current draft precedence over output from an older script. Inspect template page settings and styles before working on a copy. Clear sample titles, authors, body and headers. Preserve styles in content-only work and preserve wording and data in layout-only work.

1. Back up every original before editing, including DOCX, TeX and Markdown. Use a backup folder or a version suffix as appropriate. Never overwrite an unprotected original.
2. Preserve substantive technical material, experimental data and elements of the argument. Do not introduce invented or unrequested cases. Refine language, paragraph logic, heading hierarchy and placement.
3. Apply the specified journal or example template to all heading styles, fonts, sizes, spacing, indentation, captions, equations and references.

## 2. Write and revise by section

### Title

Name the task, method and distinguishing feature in the target journal's style. Keep the title informative and searchable. Avoid chaining every module, test scenario and objective together.

### Abstract

Present seven elements in order, combining them into natural sentences.

1. Establish the application and problem.
2. Identify current practice and its concrete shortcoming.
3. Introduce the proposed method.
4. Describe the central mechanism, structure or step.
5. Give the strongest quantitative or comparative finding.
6. State the insight the result supports.
7. Explain the engineering or scientific implication.

Remove redundant modifiers, peripheral background, repeated numbers and empty praise first. Protect the method's distinguishing feature, comparator and decisive result. Check that readers can separate observation from inference. Reconcile Chinese and English titles, abstracts and keywords after the body is complete.

### Introduction

Start with the role of the research object and consequences of bias or failure. Synthesize studies by problem or technical approach, including shared practice, capability, conditions and unresolved difficulties. Cite each claim close to the evidence. Retain useful literature comparison tables.

Follow the abstract's logic in four parts.

1. Establish the wider context and importance.
2. Explain existing approaches and achievements.
3. Explain each gap and its consequences. If many remain, focus on two or three the paper can test.
4. Introduce the design responding to the gaps and end with **three contributions** in separate items. Each should identify a verifiable mechanism or empirical contribution and its use. Leave case details to experiments.

Without a separate Related Work section, expand the middle parts into several paragraphs if needed.

### Methods

Start with an overview and a new or revised framework diagram. In one or two paragraphs connect the problem, modules, cooperation and final output. Order the subsections like the diagram and use technically informative headings. Explain each module's input, internal structure, variable dependencies, transformation, output and recipient.

Test generality by imagining a different case. Define the role, selection rule and influence of window length $K$ in Methods. Put the chosen $K=3$ and its justification in Setup. If three consecutive instants are intrinsic to the algorithm, keep that requirement and its reason in Methods. Apply the same test to datasets, topology, station counts, scenarios and training settings.

Before an equation, state the quantity and why it is needed. Define new symbols, indices, dimensions and necessary ranges nearby without repeating unchanged definitions. Use an unindented “where” in English and “式中” in Chinese. Explain the next use of the result. Reconcile equations, nomenclature, diagrams and text.

Redraw the framework and flow diagrams in scope. Follow the [figure guide](figure-plotting-guidelines.md). Use `paperdraw` for all method overviews, technical frameworks and flow diagrams. Use `img2pptx` only to reconstruct editable objects from the selected raster if an editable master is unavailable. Save the chosen source, vector and high-resolution PNG. Check editable PPTX and archive by number in a dedicated subfolder.

### Cases and experiments

Open with setup, splitting into subsections as needed. Give data sources, split units, baselines, information available to each group, metric directions, aggregation rules, procedure and hyperparameters. Explain what each control, ablation or sensitivity test answers. Keep run IDs and log paths in reproduction materials.

Then analyze results in terms of the core claims. Identify the comparison conditions and one or two decisive differences. Use design, physical principles or controls to explain them and answer the introduction. Avoid repeating every number in the table. If mean error falls while peak error rises, separate routine and extreme conditions. Distinguish a plausible mechanism from causation verified by controls.

Label field observations, public tests, simulations and predictions. Attribute calibration and simulated validation to the correct stages. Report sample counts, denominators and evaluation conditions separately for independent batches. Verify baselines, relative changes versus percentage points, conversions, error direction and significant digits. Keep incompatible statistics separate.

Redraw case figures according to the [figure guide](figure-plotting-guidelines.md). Coordinate dimensions, align panels symmetrically and organize files by figure number.

### Conclusion

Open with the specific problem, proposed method and objective achieved. List insights about patterns or mechanisms and implications for research or practice. Avoid repeating percentages. Ask what readers can decide and under which conditions. Preserve evidence boundaries without elevating a single station or configuration into a general result. End with a concrete next test motivated by an unexplained difference or uncovered regime. Avoid routine self-appraisal or a work plan.

## 3. Style, structure and layout

Apply user requirements, the template and current manuscript conventions before defaults. Local edits do not trigger full reformatting.

- Use restrained academic prose. Favor passive or inanimate-subject descriptions of procedures, methods and observations where useful. Keep the actor or mechanism clear when attributing an effect.
- Follow [the editing sequence](style-audit-routing.md). In Chinese use `humanizer-zh` then `lieflat-less-ai-tone`. In English use `humanizer` then `humanize`. Check the contribution against evidence with `anti-defensive-writing` in both languages. Combine diagnosis and local repair. Review short or unmatched genres qualitatively. Use [natural academic prose](de-ai-writing.md) and [non-defensive writing](anti-defensive-writing.md) or `anti-defensive-writing-en`. Change structure only when necessary and authorized.
- Merge excessive second-level headings or demote details to third-level headings or `(1) (2)` items.
- Use MathType in Word or the editor required by the template. Center equations, align numbers at the right with a borderless table and reconcile in-text references. Check inline variables, subscripts, superscripts, appendices and nomenclature. Italicize variables and set units and standard function names upright. Test editability and inspect exports for missing, displaced or clipped objects.
- Match caption placement, numbering and type to the template. By default center bold titles and keep them to one line where possible. Move conditions and abbreviation definitions to notes. Use three-rule tables with text usually one size below body text. Apply and explain highlighting consistently. Distinguish the proposed method from the best value.
- Without a specified style, use SimSun for Chinese and Times New Roman for English and numerals. Use black, justified body text with balanced paragraph spacing. Avoid blank lines for positioning. Bold complete cross-references such as **Fig. 2**, **Table 1**, **Eq. (3)** and **Section 2.1**. Number by first mention, checking appendix and supplement sequences separately.

## 4. Final checks and packaging

Retest edited text on comparable terms where appropriate. Verify real problems and reasons for retained flags. Preserve claims, qualifiers, numbers, references, equations and paragraph logic. Stop when the writing is sound even if some measures remain atypical. See [diagnostic procedures](style-audit-routing.md).

- Verify the object, conditions and conclusion in the original full paper before checking metadata with the journal, publisher or DOI registry. Prefer formal publication when available. Check English titles of Chinese papers against the journal. Use internal records for traceability and retrievable public sources for academic claims. State when only metadata was checked. Keep a restricted citation set intact and list mismatches separately.
- Trace abstract, main text, tables, figures and conclusions to original records or summaries using consistent definitions and rounding. Propagate changes in names, numbers or data through authorized language versions, appendices, supplements, Highlights, figure sources and final packages. Keep checks separate.
- Provide verifiable public data links. State actual access conditions for private or simulated data. Promise availability on request only with author confirmation. Base authorship, funding, competing interests and tool declarations on facts and venue requirements. List pending confirmations separately.
- Reopen the deliverable. Inspect every page of the complete draft or every affected page for local revisions. Check contents and page numbers, split tables, figure placement and corrupt characters.

Verify authors, year, title, journal, volume, issue, pages or DOI for every source. Match in-text numbering to the list and resolve misplaced, duplicate, missing or uncited items.

Use a single delivery folder with separate locations for `00_backup/`, `01_manuscript/`, `02_figures/Fig1_xxx/` and other numbered sources, PNG, SVG and editable PPTX. Add a checklist or response map when needed.

## 5. Adapt to the manuscript

### Reviews

Organize advances by question or mechanism. Compare conditions, evidence and obstacles to transfer. Explain principles or bottlenecks before engineering examples. Put the research question, synthesis and significance in the abstract and conclusion. Report actual search methods, criteria and counts in review methods. Recheck counts, classifications, figures and text when the corpus changes. Derive research questions from bottlenecks and avoid repetitive prescriptions.

### Theses

Link each chapter to a preceding question and its own task. Use an overview for complex chapters. Separate principle, design and analysis. End with findings and their use in the next chapter. Check variables, data definitions and assumptions across chapters. Synthesize the conclusions supported jointly.

### Revisions and responses

Write the revised science for peers. Thank editors and reviewers, summarize changes, then address original numbered comments with brief acknowledgments, evidence, actual changes and final locations. Point directly to existing coverage and explain partial acceptance or disagreement. Follow marking instructions for tracked and clean copies and the reply. After layout, verify pages, lines, figures, equations and promised attachments. Keep planned work distinct from completed work.
