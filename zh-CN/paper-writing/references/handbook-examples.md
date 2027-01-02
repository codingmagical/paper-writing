# 论文写作手册实例

按章节读相应小节，需要看标色或表头时打开原图。原图来自《科研入门手册》中的《如何写论文-Abstract》和《如何写论文-Related Works》，页码按 PDF 计。下文注明“改写”的管网内容与教学数字均为示范，不得写进未提供相应证据的论文。正式引用回到论文原文。

## 整篇论文怎样串起来

《如何写论文？》第 1 页从问题 X、已有方案 A/B/C、方案 D 一直追到 D 的强项与弱项。《如何做科研？》第 3–4 页还追问强弱出现的条件和原因。可以先填一行，再分节写。

**管网改写**。X 是报文晚到时如何评价异常预警。A 按采样时刻回填，B 只用已经到达的值，C 再显式记录数据龄期。D 在相同事件上重放各协议，估计回填对预警评价的影响。这里 D 的贡献属于重新评估。A 使用事后信息，只能做诊断对照。若差异很小，如实报告相应工况与不确定性。

## 摘要原例一　先解释一个看似矛盾的现象

*Train for the Worst, Plan for the Best: Understanding Token Ordering in Masked Diffusions*，第 2 页。

![原文标注了训练难度、推理顺序和数独等任务的条件](examples/abstract-p02.png)

先读标色的 *complexity at training time* 和 *flexibility at inference time*。训练要处理大量填空子问题，推理时却可以选择填写顺序。作者据此研究自适应解码顺序能否避开困难子问题。末句报告数独等逻辑谜题的解题准确率从 **不足 7% 到约 90%**。另一个 **7×** 修饰对照模型的参数量，不能当成准确率倍数。

**管网改写**。把“模型在复杂工况下表现差”拆成具体疑问。“负荷突变时，管存变化和仪表偏置都可能造成进出量不平衡。仅凭未校正的输差，能否分辨这两种来源？”若提出校正方案，摘要应回报突变工况下的误报和漏检。

## 摘要原例二　解除限制后还保留了什么

*Accelerating LLM Inference with Lossless Speculative Decoding Algorithms for Heterogeneous Vocabularies*，第 2 页讲解、第 3 页原图。

![原文标注了共用词表约束、三种方法、保留的目标分布和最高加速比](examples/abstract-p03.png)

先点明草稿模型与目标模型共用词表这一要求如何限制模型选择。随后三种方法解除要求，同时保留目标分布，无需重新训练。结尾把收益放回摘要生成、编程和长上下文任务，参照标准自回归解码，保留 *up to 2.8×*。不要把最大值写成每种任务的典型值。

**管网改写**。若论文放宽了站间同步要求，要交代仍保留哪些守恒约束、用了哪些已到达观测，再报告对应延迟范围内的误差和计算开销。只验证过运行时间就只写效率。

## 摘要原例三　评测为什么可能高估能力

*LLM-SRBench: A New Benchmark for Scientific Equation Discovery with Large Language Models*，第 3 页讲解、第 4 页原图。

![原文标注了记忆干扰、239 道题、两类构造方式和最高符号准确率](examples/abstract-p04.png)

熟悉公式可能让记忆混入发现能力的测量。摘要给出 **239 个问题、4 个科学领域**，继而说明 LSR-Transform 改写常见模型的数学表示，LSR-Synth 构造依靠数据推理的合成问题。结尾的 **31.5%** 是所评系统中最佳系统的符号准确率。原图写的是 *several*，若想换成模型数量，就先查正文名单及版本。类别名按原图核对。

**管网改写**。相邻窗口可能来自同一运行事件。若目标是评估跨站泛化，先说现有划分测不到什么，再交代整站留出、工况覆盖与标签来源，最后回报留出站场表现。

## 引言与相关工作　写清假设及其后果

《如何写论文-Introduction》第 2–3 页的反例是 “However, this problem remains challenging.” 只说难，读者无从判断难在哪里。沿用原例 “Despite these advances, ... remains unclear.” 的功能，换成有可检验对象的两句。

> A replay indexed by sampling time can expose a detector to readings that arrived after the alarm deadline. We examine how this choice affects estimated detection delays when station reports arrive late.

《如何写论文-Related Works》第 2–3 页举出 Extension、Complement、Contrast、Unification 和 Re-evaluation。重评研究可以这样衔接。

> Earlier studies estimated meter bias from reconciled flow measurements. We revisit their evaluation protocol by replaying the same events in order of message arrival.

这是示范句。只有核实所引研究确实采用相应协议且自己确实重放了相同事件，才可这样写。否则缩小范围，或改成研究问题。

**第 4 页原表一**。先读列名。MMLU-ProX 一行同时给出 29 种语言、10 选 1、推理过程、平行数据、57 个学科和约 34.3 万题。每列解释一个比较维度，题量不能代替评测质量。

![MMLU-ProX 与其他数据集按语言、题型、学科和题量比较](examples/related-p04-1.png)

**第 4 页原表二**。MMMU 左侧以广度、深度示意定位，右表再列出规模、图像、格式、来源和答案形式。左图没有给出可量化的点间差距。

![MMMU 的定位图和数据集属性表](examples/related-p04-2.png)

改成计量论文时，可列“真值来源、管存处理、观测何时可得、是否整站留出、现场或仿真”。先确定这些维度怎样影响结论，再填表。原文未交代的格子写“未报告”。

## 方法　把公式前后的话写完整

《如何写论文-Methods》第 2–3 页建议用 “To model ..., we define ...” 引入，随后用 “where ... denotes ...” 解释符号并说明作用。以下改写用评价量举例。

> To quantify typical pressure errors on a common set of observations, we compute the mean absolute error (MAE).
>
> $\mathrm{MAE}=\frac{1}{N}\sum_{i=1}^{N}|\hat p_i-p_i|$
>
> Here, $p_i$ and $\hat p_i$ denote the reference and estimated pressures in kPa for observation $i$, and $N$ is the number of paired observations. We use MAE to compare average error magnitudes across methods.

确保压力基准一致，说明共同有效样本怎样确定、缺测和失败如何处理。只有训练实际最小化该量时才写 “This objective encourages ...”。通用方法写定义与适用条件，算例交代站点、时窗和实际样本量。

## 实验　读出主表、消融和不利结果

《如何写论文-Experiments》第 2–3 页从 “Table 1 compares our method with existing baselines on ...” 和 “To evaluate the contribution of ..., we remove ...” 入手。以下两组绝对误差为**教学数据**，单位 kPa，共用四个样本。基线为 2、4、4、6，方法为 1、2、2、7。

> Table 1 compares pressure errors on the same four observations. Mean absolute error fell from 4 to 3 kPa, while the largest absolute error rose from 6 to 7 kPa. The reduction in mean error therefore does not establish better worst-case performance.

均值按 16/4 和 12/4 复算。若另有消融记录，可写 “To isolate the contribution of time alignment, we disable it and replay the same events with the remaining settings unchanged.” 消融结果另报，主表不能替代消融。

手册还举了平均不确定度略超 50% 限值的句子。实际写作中应查明限值出处和实测值。假设为 52%，可写 “Mean uncertainty was 52%, exceeding the 50% limit by 2 percentage points.” 这组数字只演示百分点。超限事实和工程后果应保留。

## 参考文献　核对一个字段再改一处

《如何写论文-Reference》第 1–2 页示范了以下片段，来自不同条目。

- 会议键示例 `@inproceedings{zhou2024symagent,`。已有键先检查正文引用，不批量改名。期刊类型用 `@article`，手册中的 `@arcticle` 是拼写错误。
- 专名大小写保护示例为 `title = {{GPT}-4o mini}`、`title = {{Qwen3}-8B}` 和 `title = {{SymSkill}: Symbol and Skill Co-Invention for Data-Efficient Robot Learning}`。只保护需要保留的词。
- 期刊字段示范为 `journal={Nature}, volume={529}, number={7587}, pages={484--489}, year={2016}`。这是字段片段，不能与上面的会议键拼成一条引文。
- 原例中的 *Advances in Neural Information Processing Systems 34* 要分清论文集名和卷号。保留核实过的元数据与作者名单，由目标样式控制最终显示。

按[论证与引文检查](argument.md)复查全文。需要答复审稿人时转到[回复示范](reply-examples.md)。
