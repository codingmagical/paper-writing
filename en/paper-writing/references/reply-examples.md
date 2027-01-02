# Worked reviewer replies

*如何回复审稿人* pp. 1–2 describes common concerns and pp. 2–4 provides English stems. The comments, circumstances, numbers, manuscript locations and replies below are **hypothetical**. Check each completed action and replace every locator before delivery.

Follow the [response workflow](reviewer-response.md). For a short rebuttal, keep the answer, evidence and limitation. Cross-reference shared points without dropping a request. When only a reply has been requested, separate proposed edits from completed ones.

## 1. Acknowledge an error and check its impact

Handbook example · “We thank the reviewer for pointing out this issue.”

Assume the axis was mislabeled, the source and calculation both use kPa, and the correction has been checked.

**Reviewer**

> The pressure axis in Fig. 3 is labeled MPa, but the values appear to be in kPa.

**Response**

> We thank the reviewer for pointing out this issue. We checked the input file and the calculation script. Both use kPa. We have corrected the axis label in Fig. 3 and the unit in its caption. The plotted values and the errors in Table 2 are unchanged.

## 2. Clarify the original and split a compound request

Handbook example · “As we stated in Line #id, ...”

The split is documented but the preprocessing log is missing. Answer each part separately.

**Reviewer**

> Was the split chronological? Were the normalization parameters fitted on training data alone?

**Response**

> (a) We split the data by date, as described in Section 3.1. All test dates follow the training period. (b) The archived configuration does not identify the observations used to fit the normalization parameters. We therefore cannot rule out leakage at this step.

## 3. Respond to a novelty concern

Handbook example · The “simple A+B combination” concern on p. 1.

Assume the contribution is the evaluation protocol. The record contains no experiment isolating an algorithmic mechanism.

**Reviewer**

> The method simply combines time alignment and a balance equation. What is new?

**Response**

> Both components are established. Our contribution is the paired replay protocol in Section 2.3. It holds the event sequence fixed and changes when readings become available to the detector. This comparison estimates how retrospective backfilling affects reported detection delays. We have narrowed the contribution statement in the last paragraph of the Introduction accordingly.

## 4. Accept part of a request and qualify a gain

Handbook example · “We have included a new figure/table (cf. Figure/Table #id) to further illustrate…”

Use the four illustrative pairs in the writing example. Assume the table and narrower claim have been checked.

**Reviewer**

> Does the reduction in mean error also hold for the largest error? Please show both.

**Response**

> We have added both metrics to Table 1. On the same four observations, the mean absolute pressure error fell from 4 to 3 kPa, while the maximum rose from 6 to 7 kPa. We have limited the conclusion to the mean error and described the largest error in Section 4.2.

## 5. Disagree with a specific interpretation

Handbook example · “We respectfully disagree with Reviewer #id that ...”

Assume the message log uses a common clock and the aim is online evaluation. Give a traceable counterexample.

**Reviewer**

> All readings sampled before the alarm should be available to the detector.

**Response**

> We respectfully disagree that sampling time alone determines availability. The example in Fig. 2 shows a reading sampled at 5 s and received at 35 s. The detector could not use it for a decision at 20 s. We therefore use receipt time for online replay and retain the backfilled sequence as a retrospective comparison.

## 6. State why a requested experiment is unavailable

Handbook example · “We can/will add/compare/revise/correct ...”

Only simulation evidence is available. No revision has yet been made and independent field records are unavailable.

**Reviewer**

> Please validate the alarm rate at an independent operating station.

**Response**

> The available data are simulated. We do not have independent station records with verified event labels, so we cannot estimate the field alarm rate requested here. The present evidence supports a comparison under the simulated conditions only.

## 7. Address an omitted reference

Handbook example · “Thank you for your suggestion.”

Assume the suggested paper has been read, the difference verified and the bibliography updated. Identify the real authors and year in the final response.

**Reviewer**

> Please discuss the earlier study on asynchronous measurements.

**Response**

> Thank you for your suggestion. We have cited the recommended study in the second paragraph of Section 2. It examines state estimation with asynchronous measurements. We now explain how our evaluation differs by measuring alarm timing under delayed message delivery.

## Match tense to the record

- **Verified in the submitted paper.** “Section 3.1 specifies the split dates.”
- **Proposed edit.** “We propose to specify the split dates in Section 3.1.”
- **Verified in the revision.** “We have added the split dates to Section 3.1.”

For conflicting requests, report the choice and its basis to the editor. If the venue allows an appendix and the move is complete, one example is “Reviewer 1 requests a shorter Methods section. Reviewer 2 asks for the full calibration procedure. We have retained the calibration assumptions in Section 2 and moved the step-by-step procedure to Appendix A.”
