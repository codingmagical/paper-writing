---
name: paper-writing
description: "Write, revise, translate, polish and format research articles, reviews and theses in English or Chinese from existing evidence. Use for manuscript sections, citations, journal revisions and responses to reviewers. Excludes standalone ideation, new experiments and slide decks."
---

# Academic writing and revision

Write for peers and reviewers at the target journal. Use available evidence to explain the problem, the methodological contribution and where it applies. Retain the author's terminology and accurate wording. Follow the requested scope and applicable submission requirements. Perform only steps relevant to the deliverable.

## Determine the deliverable

| Request | Completion condition |
| --- | --- |
| Assess submission readiness, evidence or possible changes | Explain the judgment, basis and consequential gaps. Leave the manuscript unchanged for review only. |
| Edit one sentence, paragraph or chapter | Preserve scale, wording and format outside necessary edits. Return just replacement text when requested. |
| Format or redraw only | Preserve content and data. Skip language editing. Check rendered pages or exported figures. |
| Write a full research paper from results | Follow the section-by-section workflow below, including when no draft exists. |
| Other drafting, translation, full editing or revision | Finish the target text and check affected sections, displays, references and replies. |
| Add experiments and revise | Verify actual outputs from `sci-experiments` before changing claims, figures, tables or replies. |

Describe the setup actually run. Recheck arithmetic, citations and interpretation from existing results. New controls, splits, training, simulations or statistical inference belong to `sci-experiments`. A writing request alone does not authorize new runs.

Narrow the topic to a testable question. Connect the design to the question, then explain when it worked, where it failed and whether the evidence identifies a cause.

- For individual sections, related work or citation checks, use the relevant part of [Argument and citations](references/argument.md). Preserve the authors' decisions on scope and authorship.
- For revisions, response letters and limited rebuttals, read [Point-by-point responses](references/reviewer-response.md). A reply-only request does not authorize manuscript changes or commitments to new experiments.

## Calibrate claims with worked examples

The speculative decoding abstract in *如何写论文-Abstract* (pp. 2–3) identifies the shared-vocabulary constraint, explains how the authors remove it, and reports a speedup of *up to 2.8×* over standard autoregressive decoding. Preserve the upper bound. Likewise, a maximum reduction at one station cannot support a claim about the network mean.

When drafting, restructuring or reviewing an argument, read the relevant [section example](references/handbook-examples.md). For the two tasks below, also open one matching original image with an image viewer before writing. Reading a Markdown link alone does not show the annotations.

- For a full abstract or its structure, use [training and inference](references/examples/abstract-p02.png) for a mechanism, [heterogeneous vocabularies](references/examples/abstract-p03.png) for a relaxed constraint, or [equation discovery](references/examples/abstract-p04.png) for a benchmark or dataset. Trace the connection between problem, design and result.
- When designing or checking a related-work table, inspect the headings of the [attribute matrix](references/examples/related-p04-1.png) or the [positioning figure with table](references/examples/related-p04-2.png). Choose comparison dimensions for the present study.

Skip these images for grammar-only edits, sentence translations or reviewer replies. If an image cannot be viewed, use the text and note the limitation. Use the manuscript and verified records for every factual claim.

For revisions, consult the [worked reviewer replies](references/reply-examples.md). Page 3 of *如何回复审稿人* gives the opening “We thank the reviewer for pointing out this issue.” For a unit error, distinguish a mislabeled axis from a calculation error. Only after checking the inputs and calculations and correcting the figure could you write “We have corrected the axis label in Fig. 3. The underlying values were already in kPa.”

## Draft a complete research article from experimental results

Even with complete results, **write and verify one section at a time**. Deliver the complete manuscript together. Continue without asking for approval after each section unless the author requested staged review. Keep local edits, review-only work, translation and formatting within their original scope.

1. **Prepare.** Read section 1 of the [full manuscript workflow](references/manuscript-polishing-workflow.md). Check the original and the evidence. Use `anti-defensive-writing` as described below to identify supported contributions. Map the author's or journal's required sections to the questions, methods, controls, raw results, displays and defensible conclusions. Reuse existing records.
2. **Draft.** Repeat steps 2 and 3 for each part. Use the default drafting order below and the author's or journal's order in the final manuscript. Before each section, revisit its row, the matching subsection of part 2 of the workflow, the relevant evidence and previously defined terms and symbols. Write complete manuscript prose. Split long sections by research question.
3. **Verify.** For file delivery, save each section to the same working manuscript and read it back. For chat delivery, reread it within this turn. Check the text against the last column, the section guidance and the original sources. Correct omissions and inconsistencies and check the repair. Narrow unsupported claims, track unresolved issues outside the manuscript and continue independent work. Outlines, placeholders and planned figures do not count as finished work.

| Drafting order | What to write | What to check before continuing |
| --- | --- | --- |
| 1. Methods | Begin with a method overview and a framework diagram drawn with `paperdraw`. Follow module order, inputs, outputs and data flow. Explain design choices, structure and transformations. | Keep general definitions, assumptions, constraints, intrinsic constants and necessary conditions here. Move dataset, instance counts, chosen values and comparison models to setup. |
| 2. Experimental setup | Open the experiments section with the data, metrics, procedure and settings. | Check the dataset, instance counts, chosen values and comparison models against the configuration and logs of the actual run. |
| 3. Results and discussion | In the next subsection, analyze mechanisms behind important differences, conditions and implications for the questions raised. Put complete numbers in tables and judgments in prose. | Check the answers to the research questions against the original records. Use official names or defined abbreviations across text and displays. Remove internal IDs, batch names and production notes while retaining reproducibility details. |
| 4. Introduction | Develop the argument in four parts. Establish importance, synthesize current practice and progress, identify the unresolved problem, then introduce the method and list the supported contributions (often three, depending on the evidence). Explain the novelty and problem solved in one or two sentences each. | Match each contribution to the methods and results. Group related methods and shared limitations. Expand prior work and gaps into natural paragraphs when there is no separate Related Work section. |
| 5. Conclusion | Open with the question, method and objective achieved. Present findings, scientific insight and practical decisions under their relevant conditions. End with material limits and a testable next direction. | Avoid inventories of numbers, repeated procedures and generalization from a single configuration. Keep points already discussed brief. |
| 6. Abstract | Use these seven elements as a check, subject to journal requirements. Cover background, a specific problem with existing methods, the proposed method, its core operation, experimental results, main conclusion and engineering or scientific significance. | When shortening, retain the method name, representative result, interpretation and final implication. Check consistency with the introduction. |
| 7. Title | Identify the distinctive method and contribution. | Check for concision and consistency with the target journal's style. |

**Assemble and review.** Assemble the verified prose directly. Avoid regenerating the article from summaries. Read in publication order and trace each contribution in the introduction through the methods, results and conclusions. Use parts 3 and 4 of the workflow and the language, figure, layout and delivery checks below. Verify the final version.

## Companion skills and triggers

Find skills by name in the current environment or read the corresponding `SKILL.md` in sibling directories of a local bundle. Load only applicable branches. Resolve scripts and baselines relative to each skill.

| Task | Skill and purpose |
| --- | --- |
| Draft, revise or assess an argument | Read `anti-defensive-writing` first and check again before delivery. For English, optionally consult `anti-defensive-writing-en`. |
| Explicit request to remove machine-like prose in a paper | Use `$paper-de-ai` and its MCP diagnostic on the original. Skip this specialized check for ordinary writing, translation and formatting. |
| Plot results | Use the results workflow of `$sci-paper-draw`, which must invoke `$sci-figure`. Call the latter directly if the former is unavailable. |
| Method diagrams | Use `paperdraw` to design, draw, refine and proofread overviews, model architectures, algorithms, training and inference flows, agent interactions, engineering workflows and detailed mechanisms. |
| Existing figures and format conversion | Preserve editable sources for local edits. Use `img2pptx` to reconstruct editable PPTX from a raster when needed. Reserve the host's `imagegen` for other illustrative bitmaps outside method diagrams. |
| Design or run experiments as well | Hand experimental work to `sci-experiments`. Write from already verified results without repeating runs. |

If a dependency is missing, follow the local rules and references for checks that remain possible. Disclose steps that could not run. Skip language editing for formatting alone. Preserve original evidence, scientific qualifications and scope.

## Check the manuscript and its evidence

1. For a new draft, locate the protocol as run, configuration, results and figure sources. For an existing manuscript, identify the specified latest version, manual edits and current figures. Before modifying a file, back up the complete original in `历史版本`. Verify the versions of templates, old drafts and generators to protect manual edits.
2. Check data, figures, templates, reviewer comments and references as needed. Confirm objects, methods, conditions, numbers, terminology and structure. Preserve specified facts and scope. Resolve conflicts from primary records. Flag unverifiable values, citations, mechanisms or author positions for confirmation. Never invent them.
3. Identify what readers know and what they need to learn. Skip textbook openings. Connect the problem, gap, innovation and verified insight in one sentence. Map each question in the introduction to methods, controls, displays and conclusions. Keep that checklist in working notes.
4. Write and verify directly when information suffices. Narrow claims with limited support, identify missing evidence and the conclusions affected, and continue independent work. Clarify only essential missing facts or a proposed change to the central claim. Get agreement before substituting a deliverable.

For interdisciplinary work read [Energy and AI manuscripts](references/energy-ai-manuscript.md). Identify the engineering task, the step the method changes and the independent validation scope. Support algorithmic advances and engineering benefits separately.

## Lead with the strongest supported contribution

Read `anti-defensive-writing` before writing and check again at final review. For deeper review or an unavailable external skill, use the [local guide](references/anti-defensive-writing.md).

- Organize around the strongest defensible finding. State a testable claim early in the abstract and introduction. Show which evidence supports a mechanism, capability, perspective or practical value. Omit trial chronology unless the process is itself under study.
- Remove defenses against hypothetical criticism, self-evaluation, ritual concessions and unsupported judgments such as “unfortunately” or “limited effectiveness.” Place material limits on interpretation, reproduction and use in methods, discussion or limitations. Keep conditions essential to the finding in the abstract and conclusion without repetitive self-criticism.
- Preserve original results, prespecified primary metrics, counterexamples and unfavorable evidence. Explain trade-offs when performance varies. Never switch comparisons post hoc, conceal negative findings, inflate novelty or claim superiority without evidence.

## Edit for natural academic prose

Use [Editing scope and meaning checks](references/style-audit-routing.md) to separate ordinary polishing, specialist diagnostics and review only. For deeper edits or gaps in reasoning see [Natural academic prose](references/de-ai-writing.md). Compare subjects, conditions, causal strength, negation, scope and numbers with the original. Reconcile bilingual versions.

### Review paragraphs in context

- Open chapters with the preceding question. Explain why a step is needed before its action and effect. Let the result lead to the next step. Use established terms and expand uncommon abbreviations on first use. Merge incomplete fragments only when restructuring is allowed and the argument has a genuine break. Keep paper prose distinct from operating instructions, progress reports and replies.
- In English research papers, favor passive descriptions of methods, contributions and findings where appropriate. Avoid empty “We” openings. Keep active voice where agency, credit or mechanism matters, or when requested. Use concrete subjects, clear verbs, natural Chinese syntax and consistent English spelling.
- Each paragraph should supply a claim, measurement, mechanism, observation, boundary or necessary context. Replace interchangeable filler with manuscript-specific evidence, or remove it.
- Cite identifiable sources for statements about consensus, or identify the analysis as the authors’ own. Replace decorative metaphors and unsupported terms such as “pivotal” or “transformative” with verifiable changes and mechanisms.
- Check causal, conditional and contrasting connections. Supply a real premise or remove an invalid inference. Reduce empty contrasts, fixed triplets, automatic sequencing, repeated transitions and slogans.
- Use punctuation sparingly and simplify deeply nested sentences. Reserve `≠`, `≈` and terms such as loop, chain and coupling for exact technical meanings. Calibrate hedging to evidence.
- Lead with the claim. Read paragraphs without headings to test continuity. Preserve technical details, conditions and distinctive judgments. Avoid compressing an argument into fragments or lists. End when complete. Vary rhythms where sameness impedes reading, retain useful comparisons and lists, and protect terminology and mathematical precision.

## Work by manuscript type

Read the [full manuscript workflow](references/manuscript-polishing-workflow.md) for complete drafts, substantial revisions, chapter restructuring, formatting and final checks. For a single section, use its row in the drafting table and the matching subsection of part 2. Keep the work within that section. Use section 5 for reviews, theses and replies.

### Full revision for submission

- Retain all substantive content and avoid unrequested cases. Improve language, paragraph logic, heading levels and placement. Recheck meaning and attribution after language and non-defensive writing review.
- Match the journal or template for headings, body, figures, tables and equations. Merge excessive second-level headings or demote them to third-level headings or `(1) (2)`. Use MathType in Word with right-aligned equation numbers. Keep captions clear and concise.
- Check authors, year, journal, volume, issue and pages for every reference. Reconcile citation numbering and order, missing entries and misplaced references.

### Other writing tasks

- **Reviews** Organize by question or mechanism. Separate demonstrated facts from possible transfer. Explain different objects and validation conditions. Avoid ranking isolated numbers from incompatible studies.
- **Theses** Start each chapter with the preceding unresolved issue and current task. End with findings and their use in the next chapter. Separate theory, design and analysis. Verify cross-chapter models, data and assumptions.
- **Deep editing** Identify real problems and make the smallest sufficient repair. Reorganize only with authorization and a genuine break. Avoid gratuitous synonym changes, informal contractions, slang and direct second person in formal prose. Flag gaps requiring author input.
- **Reviewer replies** Address each original comment, thank briefly, and give actual edits, locations and evidence. Support disagreement with facts and reasoning. Never claim unperformed experiments.
- **Translation** Preserve terms, variables, logical scope, citation numbers and units. Verify official institutional names. Use idiomatic academic English.
- **Defensive-writing review** Give the original sentence, issue and usable replacement. Distinguish removable defenses from essential scientific qualifications. Report a clean review honestly.

## Figures and archiving

Read the [figure guidelines](references/figure-plotting-guidelines.md) when planning, drawing or checking figures.

- Invoke `$sci-figure` on verified records as above. If unavailable, check the data and captions and flag the unfinished plots. Save to `paper/Figures` or numbered subdirectories by default.
- **Method diagrams** Choose the composition to suit the question. Check runtime and sharing authorization before drawing with `paperdraw` from current sources. Retain the selected source and vector PDF. Verify the editable PPTX separately. Skip raster reconstruction when an editable master exists.
- Draw method and measured-data panels separately, then assemble them. Check inputs, outputs, arrows, legends and provenance. Retain matched sources, vectors, high-resolution PNG and editable PPTX for method figures.
- Reuse a specified palette throughout. Otherwise use a consistent, journal-appropriate, color-vision-friendly palette.

Apply seven standards to data figures.

1. Match chart type to data. Prefer wide layouts for long series, error growth or accuracy decay, forecast comparisons and probability intervals.
2. Apply the journal or existing author style. Pass the 1 pt frame and inward ticks explicitly when preserving this house style. Otherwise use `sci-figure` defaults.
3. Center the data within appropriate limits and avoid excessive blank space.
4. Put a clear legend at the top inside or above the frame, with no overlaps.
5. Avoid sparse scatter plots, three-point lines and empty layouts. Combine information or use a table.
6. Arrange panels symmetrically with balanced proportions, consistent type and frames.
7. Deliver high-resolution PNG and vector SVG together. Include editable PPTX for method diagrams and figures requiring fine adjustment. Archive by number.

## Verify and deliver

- Check backups and substantive completeness. Align contributions in the abstract, introduction, results and conclusions. Verify each citation against the adjacent claim and each key number against the same sample and aggregation rule.
- Verify reading improvement and preserved science. Check for filler, logical gaps, unsupported judgments, defensive language and empty endings. Reconcile keywords, abbreviations, bilingual terms, units, headings, equation and display numbers, captions and reference order.
- Reopen Word or PDF deliverables and inspect rendered pages, equations, number alignment, displays and cross-references. Verify exports. Match each response to an actual change in the final manuscript.

Deliver self-contained, paste-ready or submission-ready text without conversational shorthand or process notes. For combined delivery, separate backups, final files and numbered figures within one directory. Add suggestions or diagnostic reports only when requested. Identify material gaps outside the manuscript.

[Sources and licenses](references/sources.md)
