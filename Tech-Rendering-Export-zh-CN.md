# 原生阅读、公式资源与受控 PDF 编译

[首页](https://github.com/TaiRuiQu/oh-my-study/wiki/Home-zh-CN) · [技术内幕](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-for-nerds-zh-CN) · [English](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-Rendering-Export)

![PDF 版式：A4 纵向与 A3 横向双栏，题目版和答案版分别导出。](https://raw.githubusercontent.com/wiki/TaiRuiQu/oh-my-study/images/pdf-layouts.png)

## 显示与打印共享内容，不共享截图

领域块适配原生控件与 ExamDocument。屏幕可响应主题，打印固定纸型，不截当前窗口，缩放不等于打印比例。

文字、公式、表格、区域图独立，公式源保留供编辑/回退，小问不压成整图。

## 原生公式路径

VelociTex 负责阅读和打印 SVG。转换失败或过宽可保留源码、给诊断，不静默删除。这是保留证据，不保证任意 LaTeX 教科书排版，编译成功仍需检查。

## 受控打印模型

界面取当前显示已存题，拒绝快捷草稿，连续编号并留原号。受管理裁图、去重、预算、递归手写检查。

服务选 A4 或 A3 双栏、题目或答案。题目省答案/解析、留空；答案用标准答案/解释，不用 StudentAttempt 当键。

## 固定模板编译数据

Typst 由应用生成，用户/模型文字转义，图路径为生成资源，不接受任意路径。模板控几何、字体、编号、小问。

编译专用根、空包/缓存、清环境覆盖、进程超时、输出有界，不接受用户可执行模板，图和公式在受控区生成。

## 目标与诊断

界面先读完整 PDF，再写 picker 目标，将编译不全与最终写分离，但不承诺通用文件事务。

正文用 Windows NSimSun 重点支持中英，公式有独立轮廓。日韩界面不等于额外打印字体。

结构/契约用文档和媒体测试，再看实际字形、分式、长公式、表格、裁图、分页换栏。打印机设置不属编译器。

源码: [NativeQuestionPresenter.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.App/Services/NativeQuestionPresenter.cs) · [VelociTexFormulaRenderer.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Documents/VelociTexFormulaRenderer.cs) · [TypstDocumentService.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Documents/TypstDocumentService.cs) · [MainWindow.Documents.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.App/MainWindow.Documents.cs)

---

[上一章](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-Storage-Recovery-zh-CN) · [章节目录](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-for-nerds-zh-CN)
