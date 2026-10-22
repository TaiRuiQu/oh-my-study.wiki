# 2. 导入并识别第一份试卷

[首页](https://github.com/TaiRuiQu/oh-my-study/wiki/Home-zh-CN) · [快速开始](https://github.com/TaiRuiQu/oh-my-study/wiki/Quick-Start-zh-CN) · [English](https://github.com/TaiRuiQu/oh-my-study/wiki/Quick-Start-First-Exam)

![学习流程：模型设置、本地导入、识别、对照原件、题目集合和 PDF 导出。](https://raw.githubusercontent.com/wiki/TaiRuiQu/oh-my-study/images/study-workflow.png)

## 准备少量、可读的样本

使用 PDF、PNG、JPEG 或 WebP，先确认能打开，题号、配图和笔迹可辨。试卷含参考答案最多 12 页，单个源文件最多 64 MiB，单批 256 MiB，单张图不超过 4,000 万像素。

首次选择你能自己核对的材料。少量空白试卷适合学习识别，少量已作答试卷可体验评分。

## 选对模式

| 材料 | 模式 | 预期 |
| --- | --- | --- |
| 只有题目，没有学生作答 | 空白试卷 | 结构化题目，不创建评分作答。 |
| 有学生作答，需要评价 | 已作答，需批改 | 学生答案与 AI 批改。 |
| 教师已经批阅 | 已有教师批改 | 教师证据，保护明确教师结果。 |

不要为了让空练习进入错题而选已作答模式。空白模式刻意不把未填写题目算错。

## 开始处理

点击导入试卷，选文件、模式、模型并核对思考选项。未确认其他选项受支持时先用默认。模型能力未确认时，了解不确定性后再允许尝试。

确认框说明上传与费用，沙箱不可用时可能提示。本地保存原件后任务排队；导入成功后，外部源文件不再是唯一副本。

## 观察首次结果

打开任务，区分读页、保存、计算与完成。题目可能先于整项任务完成出现；原件已保存只证明导入，不证明整卷已识别。

任务失败时保留试卷，阅读错误、修正模型或材料问题，再对已有试卷重新识别。新调用可能计费，但可避免无谓重复导入。

实现与参考: [MainWindow.Library.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.App/MainWindow.Library.cs) · [LibraryContracts.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Storage/LibraryContracts.cs)

---

[上一章](https://github.com/TaiRuiQu/oh-my-study/wiki/Quick-Start-Setup-zh-CN) · [章节目录](https://github.com/TaiRuiQu/oh-my-study/wiki/Quick-Start-zh-CN) · [下一章](https://github.com/TaiRuiQu/oh-my-study/wiki/Quick-Start-Verify-zh-CN)
