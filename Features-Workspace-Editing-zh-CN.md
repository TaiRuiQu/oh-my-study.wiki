# 阅读、导航与结构化题目编辑

[首页](https://github.com/TaiRuiQu/oh-my-study/wiki/Home-zh-CN) · [功能详解](https://github.com/TaiRuiQu/oh-my-study/wiki/Feature-Guide-zh-CN) · [English](https://github.com/TaiRuiQu/oh-my-study/wiki/Features-Workspace-Editing)

![证据模型：未旋转原页上的归一化区域关联结构化题干、答案、评分和小问。](https://raw.githubusercontent.com/wiki/TaiRuiQu/oh-my-study/images/question-evidence.png)

## 找到材料

试卷列表支持标题/学科搜索、学科筛选、最新/最早、标题/学科、得分率降序。满分为正时得分率为得分除以满分。这些是试卷列表功能，不是所有题目全文搜索引擎。

打开试卷看本卷，题库看跨卷已存题，错题看派生集合。试卷标题、学科、总分应通过试卷信息编辑，不与单题混淆。

## 阅读证据

查看原件展开阅读区，定位原件按题目区域跳转。缩放/适应改变显示，旋转独立于原坐标。窄窗关闭原件可回到题目。

快捷键 Ctrl+O 导入，Ctrl+S 保存快捷编辑/设置，Ctrl+E 编辑题目，Ctrl+0 适应，Ctrl+1/2/3/4 切试卷/题库/错题/任务。对话框保留自己的按键。

## 将题目拆成块

题干是有序列表，不是单一文字框：文字、LaTeX 公式、行列表格、原件区域图。调整顺序匹配阅读；需要时图注与标记公式分开。

例如说明、方程、示意图可为三个块。整题换截图保留外观但减少可编辑文字，应在无法可靠抄录时有意识选择。

## 来源与小问

百分比相对未旋转整页。左 10%、上 20%、宽 30%、高 10% 对应归一化 0.1、0.2、0.3、0.1，矩形需在页内。换裁片改变来源，不擦手写。

小问分别有题号、来源、答案、评分。领域限制深度八层、稳定键唯一。修改的是印刷题号，不是用于跨次保持身份的内部键。

## 谨慎保存

编辑器保留草稿，检查内容/来源、分数、嵌套和引用后提交，失败可继续修正。

十分父题的四分与六分小问需合计一致；小问得分未知时不制造已知父题总分。结构化保存标为手动评分，但不提供题干完整版本历史。导出前保存快捷编辑，广泛重识别前备份。

实现与参考: [MainWindow.Editing.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.App/MainWindow.Editing.cs) · [MainWindow.Accessibility.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.App/MainWindow.Accessibility.cs) · [MainWindow.Papers.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.App/MainWindow.Papers.cs)

---

[上一章](https://github.com/TaiRuiQu/oh-my-study/wiki/Features-Import-zh-CN) · [章节目录](https://github.com/TaiRuiQu/oh-my-study/wiki/Feature-Guide-zh-CN) · [下一章](https://github.com/TaiRuiQu/oh-my-study/wiki/Features-References-zh-CN)
