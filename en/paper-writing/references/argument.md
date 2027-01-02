# Argument and citation checks

## From evidence to contribution

Identify the readership, manuscript type and journal requirements. For a full paper follow the section workflow. Map each question to a prior assumption, the change or observation, discriminating evidence, counterexamples and scope. The contribution may be a measurement, dataset, empirical relationship or re-evaluation. Never force algorithmic novelty.

## Abstract and introduction

Use the seven elements of the manuscript workflow to check five functions in a concise abstract. Establish the task, explain the specific difficulty, connect the design to it, quantify the relevant comparison and state the implication. Combine sentences as appropriate. A robustness claim needs results under perturbation. Narrow it if only an overall mean is available. Keep a proposed mechanism tentative until tested.

Open the introduction with a consequential decision or scientific question. Give each paragraph a focal claim and supporting evidence. Explain what established methods achieve, then specify a failed assumption, conflicting finding, unmeasured capability or uncovered operating condition and its consequence. Tie each contribution to an identified need and a result, dataset or derivation. A new model name, combination of modules or extra cases alone does not establish novelty.

## Related work

Use the introduction to motivate the question. If a separate review is needed, group studies by problem, mechanism or shared assumption. Introduce each route, cite representative studies, compare capabilities, conditions and costs, then state how the present work extends, complements, contrasts with, unifies or re-evaluates it. Compare the closest work directly.

For metering bias, separate anomaly detection, instrument localization and bias estimation. A comparison table might show reference measurements, treatment of linepack, source of ground truth and cross-station validation. Trace each cell to a source. Distinguish missing reporting from confirmed absence. Separate results with incompatible boundaries or metrics.

## Methods, experiments and discussion

- Follow the overview diagram. Define time indices, available information, states, observations, outputs, objectives and constraints. Separate offline identification or training from online use. Explain the motivation, inputs, transformation, outputs and alternatives for each new module. Use consistent pseudocode for branches, iteration and stopping rules.
- Motivate each equation. Define new symbols, units, domains and how the output is used. Distinguish physical and normalized quantities. Keep general assumptions, boundary definitions and parameter selection principles in Methods. Give the actual network, values, samples and baselines in the case study.
- Report data provenance, temporal or station splits, information access, compute budgets, baseline selection, actual replication, randomness and statistical units. Check for future leakage, events spanning partitions and omitted failures. State which inferences missing controls prevent.
- Point to the specific comparison in a figure or table. Interpret key differences and unfavorable cases against the question. Use removal, replacement or budget-matched controls to test the rationale. Add strata, sensitivity, transfer, costs or cases when relevant. Distinguish observation, possible explanation and tested attribution.
- If mean absolute error falls while maximum absolute error rises, report both. Simulated pressure errors alone cannot establish fewer field violations. Explain which decisions the evidence informs and what test could distinguish the remaining explanations.

## References

1. Check support in the original paper near each citation. Record pages, sections or exhibits. Use reviews for broad classifications and primary work for specific methods, values and findings. Limit abstract-only claims to what the abstract states. Retain relevant counterevidence.
2. Check author order, title, venue, year, volume, issue, pages or article number, identifier and version against the publisher, DOI record and manuscript. Reconcile preprints, published versions and corrections. Preserve relevant metadata without inventing missing fields.
3. In BibTeX distinguish `@article` from `@inproceedings`, preserve working keys, assign unique new ones and protect capitals such as `{SCADA}`. Retain authors and let the target style abbreviate names. Protect reference-manager fields.
4. After compilation or field updates check citations and bibliography in both directions for numbering, duplicates, omissions, capitalization and style. Verify claim support separately from formatting.
