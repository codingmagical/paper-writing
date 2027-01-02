# Worked manuscript examples

Use the relevant section and open its source image for annotations or column headings. Page numbers refer to the supplied handbook PDFs. All gas examples and teaching values are illustrative. Verify claims against the target manuscript, underlying data and primary papers before use.

## Build the argument

*如何写论文？* p. 1 connects problem X, prior approaches A/B/C, contribution D, comparisons and limitations. *如何做科研？* pp. 3–4 asks when the method succeeds or fails and why.

**Adaptation.** X is the evaluation of alarms with delayed reports. A fills readings back to sampling time, B uses only messages already received, and C also tracks observation age. D replays the same events under each protocol to estimate the effect of backfilling on reported detection delay. The contribution is a re-evaluation. A has retrospective information, so treat it as a diagnostic comparison. Report small or absent differences with their conditions.

## Annotated abstract 1 · Explain a tension

*Train for the Worst, Plan for the Best: Understanding Token Ordering in Masked Diffusions*, *如何写论文-Abstract* p. 2.

![Highlighted contrast between training and inference, with the puzzle results](examples/abstract-p02.png)

Follow the contrast between training complexity and inference flexibility. Training covers many infilling problems. At inference the model can choose the order, allowing it to sidestep difficult subproblems. The result refers to logic puzzles such as Sudoku. Solving accuracy rose from **below 7% to about 90%**. The **7×** figure refers to the comparator's parameter count.

**Adaptation.** Replace “The detector performs poorly under complex conditions” with a question about the cause. “Both changes in linepack and meter bias can produce a flow imbalance during a load transient. Can the uncorrected imbalance distinguish them?” A proposed correction calls for evidence about false alarms and missed detections during transients.

## Annotated abstract 2 · Name the constraint and the property retained

*Accelerating LLM Inference with Lossless Speculative Decoding Algorithms for Heterogeneous Vocabularies*, commentary on p. 2, image on p. 3.

![Highlighted shared-vocabulary constraint, three methods, target distribution and peak speedup](examples/abstract-p03.png)

The shared vocabulary limits the choice of draft models. Three methods relax this constraint while preserving the target distribution without retraining. The abstract reports **up to 2.8×** speedup over standard autoregressive decoding across summarization, programming and long-context tasks. A peak says little about the mean.

**Adaptation.** If a method relaxes synchronization across stations, explain which conservation constraints remain and which readings are available. Report error and cost under the tested delays. Runtime evidence alone supports an efficiency claim.

## Annotated abstract 3 · Explain a measurement problem

*LLM-SRBench: A New Benchmark for Scientific Equation Discovery with Large Language Models*, commentary on p. 3, image on p. 4.

![Memorization, 239 problems, two categories and best symbolic accuracy](examples/abstract-p04.png)

Familiar equations may reward recall in a test of discovery. The authors describe **239 problems in four scientific domains**. LSR-Transform changes the mathematical representation of familiar models. LSR-Synth uses synthetic problems requiring data-driven reasoning. **31.5%** is the symbolic accuracy of the best evaluated system. Check the actual model list before replacing *several* with a count. Take category names from the original image.

**Adaptation.** Adjacent windows may belong to the same operating event. If the goal is transfer to unseen stations, describe the station holdout, conditions and source of truth. Report performance on held-out stations.

## Introduction and related work

*如何写论文-Introduction* pp. 2–3 contrasts the vague sentence “However, this problem remains challenging.” with specific gaps. Identify the failed assumption and its consequence.

> A replay indexed by sampling time can expose a detector to readings that arrived after the alarm deadline. We examine how this choice affects estimated detection delays when station reports arrive late.

*如何写论文-Related Works* pp. 2–3 distinguishes extension, complement, contrast, unification and re-evaluation. The following is a re-evaluation example. Verify the cited protocol and the actual replay before using past tense.

> Earlier studies estimated meter bias from reconciled flow measurements. We revisit their evaluation protocol by replaying the same events in order of message arrival.

**First comparison on p. 4.** MMLU-ProX reports 29 languages, ten answer options, chain-of-thought and parallel data indicators, 57 subjects and roughly 343,000 questions. Question count alone cannot establish assessment quality.

![Dataset coverage in the MMLU-ProX comparison](examples/related-p04-1.png)

**Second comparison on p. 4.** MMMU uses a qualitative breadth/depth diagram and a table of size, images, format, source and answer type. Do not calculate a gain from distances between points.

![MMMU positioning and dataset attributes](examples/related-p04-2.png)

For a metering review, consider ground truth, linepack treatment, data availability at decision time, station holdout and evidence type. Explain how these affect the comparison. Mark missing details as “unreported”.

## Methods

*如何写论文-Methods* pp. 2–3 places the reason before the equation and defines the symbols and purpose after it. Here is a metric example.

> To quantify typical pressure errors on a common set of observations, we compute the mean absolute error (MAE).
>
> $\mathrm{MAE}=\frac{1}{N}\sum_{i=1}^{N}|\hat p_i-p_i|$
>
> Here, $p_i$ and $\hat p_i$ denote the reference and estimated pressures in kPa for observation $i$, and $N$ is the number of paired observations. We use MAE to compare average error magnitudes across methods.

Use a common pressure reference. Account for missing observations and failed estimates. Call this a training objective only if the optimizer actually minimizes it. Keep definitions in the method and station selection, time window and sample count in the case study.

## Experiments

*如何写论文-Experiments* pp. 2–3 starts with “Table 1 compares our method with existing baselines on ...” and “To evaluate the contribution of ..., we remove ...”. The next four absolute errors per method are **teaching values** in kPa. The baseline has 2, 4, 4, 6 and the proposed method has 1, 2, 2, 7.

> Table 1 compares pressure errors on the same four observations. Mean absolute error fell from 4 to 3 kPa, while the largest absolute error rose from 6 to 7 kPa. The reduction in mean error therefore does not establish better worst-case performance.

The means are 16/4 and 12/4. With a verified ablation, one could write “To isolate the contribution of time alignment, we disable it and replay the same events with the remaining settings unchanged.” Report that comparison separately.

The handbook mentions uncertainty just above a 50% limit. With a hypothetical value of 52%, write “Mean uncertainty was 52%, exceeding the 50% limit by 2 percentage points.” Verify the threshold and address the consequences.

## Bibliography

*如何写论文-Reference* pp. 1–2 contains these independent fragments.

- The conference example starts with `@inproceedings{zhou2024symagent,`. Keep existing keys stable. Use `@article` for a journal paper. The source's `@arcticle` is a typo.
- Preserve names with `title = {{GPT}-4o mini}`, `title = {{Qwen3}-8B}` or `title = {{SymSkill}: Symbol and Skill Co-Invention for Data-Efficient Robot Learning}`.
- The fragment `journal={Nature}, volume={529}, number={7587}, pages={484--489}, year={2016}` illustrates journal fields. Never attach it to the unrelated conference key.
- Separate the proceedings title from volume 34 in *Advances in Neural Information Processing Systems 34*. Retain verified metadata and the full author list. Let the target style determine display.

Finish with [argument and citation checks](argument.md) or [worked reviewer replies](reply-examples.md).
