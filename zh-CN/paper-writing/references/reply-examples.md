# 从手册句式到逐点答复

《如何回复审稿人》第 1–2 页给出常见质疑，第 2–4 页提供英文句式。下文保留原句片段，另配**假设的**审稿意见、论文情景和完整回答。编号、秒数、数值、改动和验证状态仅供练习。发稿前逐条核对，绝不能把例中的完成时或图表号直接带入真实回信。

期刊返修先按[逐点回复流程](reviewer-response.md)核对原意见与修订稿。限字答复保留直接回答、证据和限制，共性问题可交叉定位。若没有改稿权限，写明目前证据能回答什么，拟改句单列。

## 1. 承认错误，核查影响

手册原例　“We thank the reviewer for pointing out this issue.”

假设图轴误写为 MPa，原始值和计算均使用 kPa，已核查图和正文。

**审稿意见**

> The pressure axis in Fig. 3 is labeled MPa, but the values appear to be in kPa.

**示范答复**

> We thank the reviewer for pointing out this issue. We checked the input file and the calculation script. Both use kPa. We have corrected the axis label in Fig. 3 and the unit in its caption. The plotted values and the errors in Table 2 are unchanged.

## 2. 澄清原文，拆开两个追问

手册原例　“As we stated in Line #id, ...”

原稿只说明按时间划分。预处理记录缺失时，把两个问题分开答。

**审稿意见**

> Was the split chronological? Were the normalization parameters fitted on training data alone?

**示范答复**

> (a) We split the data by date, as described in Section 3.1. All test dates follow the training period. (b) The archived configuration does not identify the observations used to fit the normalization parameters. We therefore cannot rule out leakage at this step.

## 3. 回应创新性质疑

手册原例　第 1 页举出“简单的 A+B 的组合”。

假设可核实的贡献是评测协议。没有机制对照时，不把组合包装成算法突破。

**审稿意见**

> The method simply combines time alignment and a balance equation. What is new?

**示范答复**

> Both components are established. Our contribution is the paired replay protocol in Section 2.3. It holds the event sequence fixed and changes when readings become available to the detector. This comparison estimates how retrospective backfilling affects reported detection delays. We have narrowed the contribution statement in the last paragraph of the Introduction accordingly.

## 4. 部分采纳，解释有限改善

手册原例　“We have included a new figure/table (cf. Figure/Table #id) to further illustrate…”

用写作示例的四组教学数据。假设已补表并收窄结论。

**审稿意见**

> Does the reduction in mean error also hold for the largest error? Please show both.

**示范答复**

> We have added both metrics to Table 1. On the same four observations, the mean absolute pressure error fell from 4 to 3 kPa, while the maximum rose from 6 to 7 kPa. We have limited the conclusion to the mean error and described the largest error in Section 4.2.

## 5. 有依据地不同意

手册原例　“We respectfully disagree with Reviewer #id that ...”

假设报文日志对应同一时钟，且目标是在线评测。只讨论判据，给出能核实的反例。

**审稿意见**

> All readings sampled before the alarm should be available to the detector.

**示范答复**

> We respectfully disagree that sampling time alone determines availability. The example in Fig. 2 shows a reading sampled at 5 s and received at 35 s. The detector could not use it for a decision at 20 s. We therefore use receipt time for online replay and retain the backfilled sequence as a retrospective comparison.

## 6. 补实验暂不可行

手册原例　“We can/will add/compare/revise/correct ...”

只有仿真、没有授权的独立现场记录，尚未改稿。说明缺口和可以核验的边界。

**审稿意见**

> Please validate the alarm rate at an independent operating station.

**示范答复**

> The available data are simulated. We do not have independent station records with verified event labels, so we cannot estimate the field alarm rate requested here. The present evidence supports a comparison under the simulated conditions only.

## 7. 补充遗漏文献

手册原例　“Thank you for your suggestion.”

假设已读所荐论文、核对差异并更新文献表。正式答复应补实际作者和年份。

**审稿意见**

> Please discuss the earlier study on asynchronous measurements.

**示范答复**

> Thank you for your suggestion. We have cited the recommended study in the second paragraph of Section 2. It examines state estimation with asynchronous measurements. We now explain how our evaluation differs by measuring alarm timing under delayed message delivery.

## 同一个问题的三种状态

- **已核实原稿**可写 “Section 3.1 specifies the split dates.” 先核对投稿版本。
- **建议改稿**可写 “We propose to specify the split dates in Section 3.1.” 不替作者许诺追加实验。
- **确已改完**才写 “We have added the split dates to Section 3.1.” 对照修订版、清稿和页行号。

若两条意见相互冲突，向编辑说明各自要求与采用依据。例如 “Reviewer 1 requests a shorter Methods section. Reviewer 2 asks for the full calibration procedure. We have retained the calibration assumptions in Section 2 and moved the step-by-step procedure to Appendix A.” 此例仅适用于期刊允许附录且已经完成调整的情形。
