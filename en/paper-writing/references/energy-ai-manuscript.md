# From experimental records to claims in energy and AI papers

Use relevant sections for forecasting, operations, hybrid physics and data models, diagnosis or multi-agent research. For a sentence-level edit, check the sentence and its context.

## 1. Start with the engineering decision

Identify the decision the research could change. Who faces what difficulty, at what time, with what information and consequences? A daily balance discrepancy may force an engineer to choose a meter to inspect first. Reducing prediction error and improving that inspection order require separate evidence.

Use existing indices or notes to locate the comparator, valid conditions, sampling unit, raw outputs, calculation rule and display for each important claim. Avoid duplicate tracking tables. Prefer the outputs, name mappings and recomputation entry points supplied by `sci-experiments`. Resolve discrepancies between an old figure and a new table by checking the actual calculation version.

| Proposed claim | Evidence to check | If evidence falls short |
| --- | --- | --- |
| Forecasts improve dispatch | Forecast origin, inputs available then, lead time and matched costs or feasibility | Report the error reduction and period. Present dispatch as a potential application. |
| Physical constraints improve the model | How constraints enter the model, independently calculated residuals and prediction error under matched settings | Report conservation or feasibility separately from measured accuracy. |
| The method locates causes | Ability to distinguish causes with similar observations and validation of location, timing and contribution | Distinguish detection, candidate ranking, localization and quantitative decomposition. Claim only the verified level. |
| Cooperation produces gains | A strong single agent or rules with matched information, tools and budget, plus changes in communication or roles | For whole-system comparisons, report the system difference and qualify its explanation. |
| Transfer or real-time use is feasible | New conditions versus new topology, target calibration or retraining, timing boundaries and hardware load | Distinguish direct transfer, recalibration and retraining. Report inference time and end-to-end latency separately. |

## 2. Give each section a purpose

**Introduction and prior work.** Move from the industry task to a specific constraint. Compare representative approaches by inputs, assumptions, decision scale and validation scope. If Related Work is separate, keep the evidence needed to pose the question in the introduction and place systematic comparison there. Explain the insight behind the design, such as different trajectories sharing a daily total, then explain how the method exploits it. Write for the venue's audience and select references for relevance. Support interdisciplinary terms with definitions and evidence.

**General method.** Define the system boundary, knowns, estimates or actions, time scales, constraints, objective and output. Identify the computation replaced or supplemented by learning. Specify whether physics supplies features, training constraints, feasibility repair or independent evaluation. Use diagrams and equations to distinguish training from inference information. Separate penalty terms, stepwise enforcement and retrospective correction. A small mean residual cannot establish strict satisfaction.

**Setup.** Put the specific network, device count, dates, scenarios, measurement frequency, forecast horizon, solver tolerances and chosen model values in the case study. Explain reference values, shared inputs and budgets, and selection data. Keep symbols consistent. Define short legend names at first use.

**Results and discussion.** Center each paragraph on one engineering judgment. State the conditions and observed difference, the supporting comparison and alternative explanations. Include absolute and relative differences and uncertainty as needed. Interpret average improvements alongside local violations, fewer false alarms alongside misses, and savings alongside feasibility. If a difference interval crosses zero, report the estimate and interval without claiming stable superiority or equivalence.

**Conclusion.** Derive decisions from patterns across samples. State which method is worthwhile under which conditions. Include simulation provenance, operating regime or comparison conditions in the finding itself when they limit the conclusion. In a review, synthesize current practice, consensus, disagreement and open questions. Individual projects illustrate those findings.

## 3. Handle easily confused evidence

- Label field measurements, public calibration tests, simulation cases and model outputs separately. If public calibration identifies meter parameters while network attribution is tested in simulation, describe both steps. Agreement across simulators is a model comparison.
- Classify references as background, direct support, partial support or opposing evidence. Trace mechanistic and numerical claims to a section, display or source data. Split or narrow partially supported sentences. Compare assumptions and methods when heating value bases, time windows or splits differ.
- Separate the observed result from a literature-based interpretation and cite the latter. Use definite causal language only when matched conditions isolate the mechanism or sufficient independent evidence exists.
- Use the overview to explain the solution, the main result to show a decisive comparison and trajectories to reveal what an average hides. Propagate actual model names through plot mappings, labels, captions and prose. Retain internal IDs for reproduction. Keep colors tied to the same methods, variables or conditions across the paper.

## 4. Revise and finalize

After new results or a change in framing, trace the impact through title, abstract, contributions, overview, method names and abbreviations, experiments, conclusions, supplements and Highlights. Update within authorization and flag only material conflicts outside it. Recheck embedded labels, footnotes and replies for obsolete IDs.

**Illustrative wording.** Suppose the comparison supports reduced cumulative bias after adding a balance constraint but no stable change in instantaneous peak error. “Under the tested conditions, the balance constraint reduced bias in daily totals. Peak errors varied across conditions, so the daily improvement was concentrated in cumulative estimates.” Preserve quantitative values and display references where supplied. Omit development history and replies to imagined reviewers.
