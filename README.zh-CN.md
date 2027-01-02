# paper-writing

[English](README.md) · **简体中文**

面向中英文研究论文、综述和学位论文的 Codex 技能。依据最新稿件和已有实验记录，逐条检查论断、引用和图表，按指定范围完成写作、翻译、润色与返修。包含能源工程与 AI 交叉研究的具体示例。

## 试一试

```text
$paper-writing 只修改摘要，保留表 3 的数值和比较对象。论文只做了仿真，
请核对结论的适用条件。不要新增实验，直接给出可替换的摘要。
```

如果作者只在仿真管网上测量了定位误差，修改后会交代仿真条件、对照方法与误差变化。现场定位效果需要现场证据。只请求审查时，技能会给出依据和修改建议，保留原稿。

## 安装

[中文技能](zh-CN/paper-writing/SKILL.md) · [English skill](en/paper-writing/SKILL.md) · [Codex 技能说明](https://learn.chatgpt.com/docs/build-skills)

两版使用相同的调用名，选择一版即可。要安装中文版，可在 Codex 中发送下面的请求。

```text
$skill-installer 请从 https://github.com/codingmagical/paper-writing/tree/main/zh-CN/paper-writing 安装这个技能。
```

手动安装时，下载仓库，将完整的 `zh-CN/paper-writing/` 或 `en/paper-writing/` 目录复制到 `~/.agents/skills/`。仅供单个项目使用时放入项目的 `.agents/skills/`。确认目标文件是 `~/.agents/skills/paper-writing/SKILL.md`。更新时先备份已有同名目录，避免在多个技能根目录重复安装。

## 选择工作范围

| 任务 | 推荐提供 | 交付重点 |
| --- | --- | --- |
| 根据实验结果起草全文 | 实际运行配置、原始结果、图表、文献与投稿要求 | 逐节写作并核对来源，最后按期刊顺序合稿，交付完整论文 |
| 改写方法章节 | 最新手改稿、公式、方法总图 | 模块输入输出与机理一致，数据量和本次参数留在算例 |
| 全稿润色 | 目标期刊模板、稿件、图源和文献 | 保护作者修改，核对正文、公式、图表、引用和最终版面 |
| 回复审稿人 | 原始意见、修订稿、已有对照证据 | 逐条给出修改位置与证据，区分已完成工作和计划 |
| 重绘一张图 | 图要回答的问题、数据或可编辑源稿 | 方法图用 `paperdraw`，数据图按类型绘制，核对成稿尺寸与可编辑性 |

## 按需使用配套技能

| 场景 | 技能 |
| --- | --- |
| 贡献与证据 | `anti-defensive-writing`，英文可辅以 `anti-defensive-writing-en` |
| 明确要求论文去 AI 味 | `paper-de-ai` 与同名 MCP 诊断原文。普通润色按上下文核对 |
| 方法总览、技术架构、流程与局部机制图 | `paperdraw` 负责方法图的绘制、精修与校对 |
| 位图还原与数据图 | `img2pptx` 用于还原，结果图通过 `sci-paper-draw` 或直接调用 `sci-figure` |

技能按需另装。使用外部绘图服务前先确认材料共享授权。图像生成、Office、MathType 和专项诊断需要相应的运行环境。缺少工具时说明未完成的检查。语言诊断用于定位表达问题，不能判定作者身份或保证检测分数。

新增对照、改变划分、训练或运行仿真请使用 [sci-experiments](https://github.com/codingmagical/sci-experiments)。已有结果可直接用于写作。

## 深入阅读

[全稿工作流](zh-CN/paper-writing/references/manuscript-polishing-workflow.md) · [能源与 AI 论文](zh-CN/paper-writing/references/energy-ai-manuscript.md) · [绘图指南](zh-CN/paper-writing/references/figure-plotting-guidelines.md) · [分节论证与引文核查](zh-CN/paper-writing/references/argument.md) · [逐点回复审稿人](zh-CN/paper-writing/references/reviewer-response.md) · [原意核对](zh-CN/paper-writing/references/style-audit-routing.md) · [来源说明](zh-CN/paper-writing/references/sources.md)

随附的 [Anti-Defensive Writing](zh-CN/paper-writing/references/anti-defensive-writing.md) 保留其[原始许可](zh-CN/paper-writing/references/anti-defensive-writing-LICENSE.txt)。
