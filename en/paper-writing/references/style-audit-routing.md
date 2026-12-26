# Quantitative diagnostics and natural academic editing

## Order of work

1. **First pass by language.** Preserve the untouched manuscript and location mapping. Read the corresponding skill's `SKILL.md`. Apply `humanizer-zh` to Chinese and `humanizer` to English on a working copy. Review paragraphs in context for empty transitions, stock constructions, unsupported emphasis, chat residue and repetitive summaries. Preserve necessary definitions, conditions and logically meaningful lists. For diagnosis only, mark candidates without writing back.
2. **Refinement.** Use the first-pass draft in the relevant branch below. For comparisons, establish a baseline on the saved original, inspect remaining issues in the working copy and measure the final version on identical terms. This covers both editing stages.
   - Chinese uses `lieflat-less-ai-tone`. Combine script locations and semantic criteria to inspect needless renaming, chains of transitions, mechanical summaries and repeated patterns. Use qualitative checks below the measurement threshold.
   - English uses `humanize`. Follow `profiles/research-paper.md` by section for articles. Check noun clusters, empty openings and appended evaluations. Preserve technical terms, mathematical relationships, necessary passives and uncertainty. Use qualitative genre guidance for short passages.
3. **Reconciliation.** Compare numerical attribution, negation, comparison direction, scope and causal strength against the original. Check that association has not turned into causation and simulation into field validation. Correct only affected locations. Deliver one final version and reuse the first-pass judgments in section 3.

Skip language work for formatting alone. For diagnosis, review-first work or a dedicated Lieflat report, mark candidates only at first and follow the reporting procedure in section 4. If tools are unavailable, state missing steps and perform the remaining checks. Do not describe manual review as a script run.

Establish the scientific argument under `paper-writing` first. Combine the evidence for each revision into one contextual edit. Quantitative tools locate patterns and measure changes. Humanizer supplies meaning and voice judgments. Avoid successive independent rewrites.

## 1. Choose by language, genre and scope

| Material | First pass | Refinement |
| --- | --- | --- |
| Chinese article, thesis, long research text or chapter | `humanizer-zh` with academic register | `lieflat-less-ai-tone` by chapter or identical selection |
| English paper, thesis, full review or similar research report | `humanizer` with author and journal style | `humanize` with `research-paper` and section comparisons |
| English essay, blog or popular science | `humanizer` in the appropriate register | Matching `humanize` profile such as `blog-essay` or genuine author baseline |
| Replies, academic email, short abstracts, captions, titles and local edits | Language-specific Humanizer focused on purpose | Qualitative rules of Lieflat or Humanize. Measure only with suitable material and an actual diagnostic need. |
| Bilingual or mixed prose with equations | Apply each first pass to its language | Apply each matching second pass. Reconcile terms, facts and translation. |

For new long drafts, measure after content and structure are settled. For complete chapters, manuscripts or deep review, measure original and revised text. Start qualitatively for small requests. Edit only identifiable problems in proportion to the request.

`research-paper` has section-specific journal reference ranges. Other empirical profiles include `blog-essay`, `book-nonfiction`, `book-fiction` and `conversation`. Profiles `email-professional`, `social-post`, `technical-docs` and `application` lack preinstalled human distributions. Use genuine same-genre author samples or qualitative review. Prefer approved author examples and venue rules. Avoid applying blog distributions to research articles. Interpret Lieflat's general Chinese reference corpus in the academic context.

## 2. Measure and inspect flags

`original` always denotes the untouched manuscript and `revised` the final two-stage revision. Save any intermediate measurement separately. Read the chosen skill and its genre and diagnostic documentation. Run Python 3 from that skill's root or use absolute paths, including the actual interpreter on Windows. For rich documents, extract body prose by section from a copy into UTF-8 text or Markdown with a location map. Handle equations, citations, tables, captions, code and other non-prose objects separately. Retain a backup. Match scope, format and section boundaries across runs.

### Chinese with Lieflat Less AI Tone

Quantitative detection generally needs about 500 Chinese characters. Below that, use semantic review after `humanizer-zh` and omit quantitative claims. For a suitable selection run the following commands.

```text
python scripts/detect.py original.md --json > before.json
python scripts/detect.py original.md --candidates --out candidates.json
```

Save JSON in UTF-8. Follow the skill's `references/semantic-criteria.md`. Retain raw counts and decisions on individual hits. Review long drafts in matched chunks. Use A/B and valid semantic candidates for localization, C distributions for context, and human review for uncertain H metaphors. Judge F fingerprints in context. Never edit solely because a rejected X feature appears. Preserve warranted headings, lists, quotations, questions, real contrasts, logical transitions and meaningful distinctions between related terms.

### English with Humanize

The basic threshold is 50 words and three sentences. Frequencies below 250 words have limited value. Prioritize qualitative review for short texts. Read the profile. Use section detection for full LaTeX or Markdown manuscripts, or specify `--section` with `intro`, `methods`, `results`, `discussion` or `conclusion`.

```text
python scripts/humanize.py measure original.tex --profile research-paper --json > before.json
python scripts/humanize.py measure original.md --profile research-paper --section discussion --json
```

A reusable author baseline can be built from sufficient original writing in the same genre, typically at least 2,000 words.

```text
python scripts/humanize.py baseline writer_sample1.md writer_sample2.md -o voice.json
python scripts/humanize.py measure draft.md --profile research-paper --baseline voice.json
```

`gaps` mark measures outside reference ranges. `spots` identify possible locations. Use the first-pass context to distinguish redundancy and mechanical language from authentic genre differences. Preserve necessary connectors, nominalizations, long sentences, passives, first person, citations and technical idioms as logic, author and journal require. Never change numbers, citations or sentence forms to match a distribution.

## 3. Make the smallest warranted revision

Check facts, argument, venue and author instructions. Combine first-pass and quantitative observations into one list of concrete issues. Address real reading obstacles and then problems the scripts miss. Resolve conflicts in this order.

1. Editing scope, journal requirements, scientific truth and explicitly requested style.
2. Integrity of facts, numbers, units, terms, variables, equations, references, comparators, conditions, association versus causation, qualifiers, genre and argument.
3. Demonstrable readability gains and natural phrasing. A single flag, length, frequency, parallelism or distributional gap alone cannot justify a change.

Retain accurate, natural sentences that define, connect, contrast or explain. Preserve values, citations and qualifications. Use one term per concept while distinguishing different variables, entities and meanings. Keep three genuine contributions, meaningful lists, connectors, limits and concessions. Avoid mechanical changes to punctuation, contractions, connectors, references, figures, sentence length, sections or terminology to lower counts. Never invent experience, examples or an informal voice. Expand to paragraph or section restructuring only when authorized and a real break exists. Follow the evidence rules for unsupported claims. Group only unresolved questions that materially affect conclusions.

## 4. Retest, verify facts and stop

Keep scripts, profiles, text scope and preprocessing identical. For Chinese, repeat `detect.py revised.md --json`. For a dedicated comparison, supply Lieflat's `report.py` with before and after JSON plus reviewed semantic candidates. For English run both commands.

```text
python scripts/humanize.py measure revised.tex --profile research-paper --json > after.json
python scripts/humanize.py check original.tex revised.tex
```

Review resolved, recurring and deliberately retained patterns. Even a passing `check` of numbers, references, formulas, cross-references and commands requires manual verification of scientific meaning and attribution. Recheck Word objects and formatting in the actual document. Chinese measures likewise cannot replace factual checks. Report only observed counts, flags, omissions and limitations. Never infer authorship, optimize for detectors or promise detector scores.

One meaningful revision and one retest usually suffice. Repair only introduced errors or clear remaining obstacles and verify again. Stop when further reductions have no reading benefit or compromise voice or science. Accept justified flags and genre differences. Avoid targeting zero flags or a human median. If measurement is unavailable, perform valid remaining checks and disclose the limitation.

Deliver advice and actual results without writing back for diagnosis only. Follow Lieflat's separate detection, report, confirmation and revision phases if explicitly commissioned. For authorized writing or editing, integrate diagnosis and retesting without repeated approvals or separate whole-paper rewrites. Respect explicit boundaries. Deliver the requested manuscript and brief checks. Place dedicated comparison data, examples and reasons for exclusions outside the manuscript.
