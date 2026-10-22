# 题目结构、评分不变量与保留规则

[首页](https://github.com/TaiRuiQu/oh-my-study/wiki/Home-zh-CN) · [技术内幕](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-for-nerds-zh-CN) · [English](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-Validation-Grading)

![证据模型：未旋转原页上的归一化区域关联结构化题干、答案、评分和小问。](https://raw.githubusercontent.com/wiki/TaiRuiQu/oh-my-study/images/question-evidence.png)

## 三层检查不同问题

封闭 schema 管形状/额外字段，类型反序列化建记录，领域/仓储管语义、归属、引用、运行状态、一致性。JSON 合法不等于评分合法。

Question 有稳定键、印刷题号、类型内容、来源、答案/解析、分值、待确认、小问；Attempt 分开存学生、教师、参考、AI 解答/冲突和 Grade，源生成判别器选择文字/公式/表格/图像。

## 有效性例子

| 输入 | 结果 |
| --- | --- |
| 部分正确，2/4 | 数值一致。 |
| 部分正确，4/4 | 拒绝，必须严格介于零与满分。 |
| 待确认，0/4 | 拒绝，得分需未知。 |
| 得 2，满分未知 | 拒绝，不能制造确定分。 |
| 空白题有作答 | 拒绝，空白不创建评分作答。 |
| 参考区域在材料页 | 拒绝，证据角色错。 |

还检查非空题号/内容/来源、唯一有界键、有限非负分、区域、引用。单题序列化最多 1 MiB、深度八层、树键数有界。

## 总分不能藏不确定

子满分全知且父满分有值时须合计；父得分有值需每个子得分有值且合计。整卷不能同时加父与子造成重复，提示明确禁止。

四分加六分父满分十分合理，第二小问读不清则不能给确定父得分。

## 保护权威，不永久保护一切字段

手动评分受保护，教师模式还保护明确教师评分/证据，相关小问不能静默移除。AI 不能伪造新的手动来源。

稳定键识别更新，省略辅助字段保留旧值，明确空值可替换非保护字段，因此不是完整编辑历史。

## 完成核对

必需页恰好一次且已整页读；覆盖材料页列真正来源于该页的已存键。整卷本轮存全部顶层题，参考匹配指向已存键。

这些检查模型证据的一致/完整，不能独立判别模糊符号是否认对，仍需原件核对。

源码: [Models.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Domain/Models.cs) · [GradingValidation.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Domain/GradingValidation.cs) · [LibraryGrading.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Storage/LibraryGrading.cs) · [GradingPrompts.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Grading/GradingPrompts.cs)

---

[上一章](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-Model-Loop-zh-CN) · [章节目录](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-for-nerds-zh-CN) · [下一章](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-Jobs-Execution-zh-CN)
