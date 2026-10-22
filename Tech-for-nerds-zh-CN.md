# Tech for nerds：技术内幕

[首页](https://github.com/TaiRuiQu/oh-my-study/wiki/Home-zh-CN) · [快速开始](https://github.com/TaiRuiQu/oh-my-study/wiki/Quick-Start-zh-CN) · [功能详解](https://github.com/TaiRuiQu/oh-my-study/wiki/Feature-Guide-zh-CN) · **技术内幕** · [English](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-for-nerds)

本页介绍当前实现及用户行为背后的边界。源码链接指向 `main`，已安装版本和后续提交可能不同。

## 分页阅读路线

从架构到打印输出，七篇章节解释各边界、设计取舍、失败处理与相关源码。

![数据边界：资料库保留原件与记录，供应商接收图片与上下文，可选代码遵循独立执行策略。](https://raw.githubusercontent.com/wiki/TaiRuiQu/oh-my-study/images/data-boundaries.png)

| 章节 | 阅读内容 |
| --- | --- |
| [架构、构建约束与验证](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-Architecture-zh-CN) | 职责分层、操作链、AOT、风险与验证。 |
| [文档准备、页面身份与坐标变换](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-Document-Pipeline-zh-CN) | 资源/页身份、角色、坐标计算和缓存。 |
| [供应商适配、工具循环、流式与用量](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-Model-Loop-zh-CN) | 协议续接、流式、工具、循环边界和用量。 |
| [题目结构、评分不变量与保留规则](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-Validation-Grading-zh-CN) | 结构/语义校验例子、分数、保护和完成检查。 |
| [任务生命周期、取消屏障与代码隔离](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-Jobs-Execution-zh-CN) | 持久状态、取消屏障、摘要许可与隔离。 |
| [SQLite 结构、资源归属、备份与迁移](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-Storage-Recovery-zh-CN) | 表关系、串行仓储、一致快照和迁移。 |
| [原生阅读、公式资源与受控 PDF 编译](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-Rendering-Export-zh-CN) | 原生显示、SVG 公式、固定模板与诊断。 |

下方为本节总览，详细说明请进入相应章节。

## 目录

- [架构](#架构)
- [完整处理流程](#完整处理流程)
- [导入、原件与坐标](#导入原件与坐标)
- [供应商配置与流式响应](#供应商配置与流式响应)
- [有边界的识别工具循环](#有边界的识别工具循环)
- [评分与编辑保护](#评分与编辑保护)
- [任务、进度与执行](#任务进度与执行)
- [用量与费用](#用量与费用)
- [存储、复制与恢复](#存储复制与恢复)
- [阅读、公式与 PDF 导出](#阅读公式与-pdf-导出)
- [本地化、打包与验证](#本地化打包与验证)

## 架构

应用使用 C# 14、.NET 10、WinUI，并将 Native AOT/裁剪兼容作为构建约束。职责分层使领域校验独立于 Windows 控件与外部服务。

| 项目 | 职责 |
| --- | --- |
| `Domain` | 文档、题目树、评分、供应商配置、执行模型与校验。 |
| `Application` | 任务编排、取消、执行许可契约和诊断事件。 |
| `Infrastructure` | SQLite 仓储、文件、凭据、供应商客户端、批改循环与进程执行。 |
| `Documents` | PDF 栅格化、坐标转换、公式渲染和打印文档生成。 |
| `App` | WinUI 导航、编辑器、阅读界面、对话框、本地化与视图模型。 |
| `Setup` | 安装引擎和 Windows 安装集成，打包脚本生成发布产物。 |

界面使用视图模型与按功能拆分的 `MainWindow` 分部文件，通过异步仓储/服务调用将数据库和文档工作移出 UI 线程。JSON 使用源生成上下文，避免依赖运行时反射序列化。

源码：[领域模型](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Domain/Models.cs)、[JSON 上下文](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Domain/DomainJson.cs)、[工作区模型](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.App/ViewModels/WorkspaceViewModel.cs)。

## 完整处理流程

```mermaid
flowchart TD
    A[选择文件、模式、模型和执行策略] --> B[检查限制并在本地准备页面]
    B --> C[保留原件并创建资料库记录]
    C --> D[按配置快照排队任务]
    D --> E[向所选供应商发送任务上下文]
    E --> F[模型请求读页和工具]
    F --> G[读取整页或裁片]
    G --> E
    F --> H[校验并提交参考答案或题目]
    H --> E
    F --> I[可选的许可或沙箱计算]
    I --> E
    F --> J[finish 核对覆盖与保存结果]
    J --> K[对照原件检查答案与待确认内容]
    K --> L[保存人工修正]
    L --> M[本地生成 PDF]
```

每次成功保存都独立持久化，不必等整项任务完成，因此取消或失败仍可保留有用的部分结果。界面可在任务进行时显示结果。导出读取已保存的结构化记录，不读取未经校验的最终模型文字。

## 导入、原件与坐标

导入检查文件、批次、页面和像素限制。媒体解码在数据库线程之外执行：PDFium 栅格化 PDF，Windows 图像处理与原生辅助服务生成页面和缩略图。仓储保留原始资源、页面记录与派生图片。页面可同时标识渲染资源与原 PDF/页号。

题干是 **文字、公式、表格、图像区域** 的有序块，`Parts` 表示嵌套小问。配图引用原件区域以保留证据，不依赖模型提供的任意文件系统路径。

区域 `(x, y, width, height)` 相对 **完整、未旋转页面** 归一化。对 1,000 × 2,000 的页面，`(0.1, 0.2, 0.3, 0.1)` 表示左上角 `(100, 400)`、大小 `300 × 200` 像素的矩形。显示旋转/裁剪单独处理，避免把裁片坐标误当原件坐标导致定位偏移。领域规则检查页面归属、材料/参考角色、正面积和边界；页面管理阻止删除仍被题目、作答或教师证据引用的页。

源码：[导入存储](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Storage/LibraryAssets.cs)、[媒体准备](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.App/Services/NativeMediaProcessor.cs)、[PDFium](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Documents/PdfiumRasterizer.cs)、[坐标转换](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Documents/PageViewportTransform.cs)、[页面管理](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.App/MainWindow.Documents.cs)。

## 供应商配置与流式响应

供应商记录保存协议、地址、模型元数据与凭据引用，使用时从 Windows 凭据管理器读取密钥。JSON 中的 `has_key` 不能宣称真实密钥存在，应用从凭据存储观察其可用性。

Responses 与 Messages 在统一客户端契约后使用各自 SDK 适配器，保留协议原生会话/工具上下文，并归一化用量和活动。请求前校验图片、工具和思考兼容性，尝试未知能力需要显式选择，避免仅凭熟悉的模型 ID 猜能力。

模型列表导入与 models.dev 填充是不同操作。目录按精确 ID 匹配，不自动保存建议。目录与美元/人民币汇率源使用有大小限制的 JSON 获取、每个本地日最多一次网络尝试、原子缓存替换，以及有缓存时回退上次有效数据。这些请求获取元数据；试卷识别会上传页面图片与已有任务上下文。

源码：[客户端](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Providers/ProviderClient.cs)、[Responses](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Providers/ResponsesSdkClient.cs)、[Messages](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Providers/MessagesSdkClient.cs)、[目录](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Providers/ModelCatalog.cs)、[缓存](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Providers/DailyJsonFeed.cs)、[凭据服务](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Credentials/ProviderCredentialService.cs)。

## 有边界的识别工具循环

批改器用 **一份试卷、一个模型会话** 处理整卷，初始上下文包含文档、已有题目与参考答案。共享指令将页面和已存记录视为证据，要求保留抄录语言、用简体中文生成解释。

| 工具 | 作用 |
| --- | --- |
| `read_page` | 返回整页或裁片，附明确页 ID、显示方向、尺寸与坐标系，仅整页读取计入完成覆盖。 |
| `save_references` | 替换完整、已校验参考答案列表，保留题目已引用的键。 |
| `save_paper_info` | 保存推断学科/总分，不覆盖手动试卷信息。 |
| `save_question` | 校验后保存顶层题及完整小问树。 |
| `python`、`shell` | 可选计算辅助，经过执行策略，每次调用设置 60 秒超时。 |
| `finish` | 核对所需页面覆盖、参考答案和已存结果，成功后结束任务。 |

参考答案任务仅暴露读页、存参考答案与完成工具，不能保存题目、修改试卷信息、重批或执行代码。整卷任务最多 60 轮模型调用，并有 20 分钟联动截止时间；连续第三次没有工具调用的回复在两次继续提示后失败。这些是流程边界，不是准确率保证。

封闭工具 schema 拒绝未定义属性。模型参数反序列化为类型记录，再经业务校验后持久化。工具参数/业务错误反馈模型修正；取消、传输、凭据、I/O 错误不会作为普通参数问题循环修复。流畅文字本身不保存题目。

完成时，每个必需页须在覆盖记录中恰好一次，且已整页读取。整卷本轮必须保存所有当前顶层题；参考答案匹配必须指向已存题目/小问。无法识别页可带原因报告，因此完成后仍需人工检查。

源码：[执行器](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Grading/GradingRunner.cs)、[工具 schema](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Grading/GradingTools.cs)、[提示词](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Grading/GradingPrompts.cs)、[持久化检查](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Storage/LibraryGrading.cs)。

## 评分与编辑保护

`Question` 包含题干、标准答案、解析、知识点、来源、待确认内容与小问。`Attempt` 单独保存学生作答、教师证据、参考答案键、AI 解答、冲突和评分。评分来源明确区分 `Teacher`、`AiReference`、`AiSolution`、`Manual`。

空白模式要求没有作答；教师模式保护明确教师结果；其他已作答试卷优先使用已核实参考并保留分歧，没有匹配才使用 AI 解答。无法读取/判定的作答进入待确认，不虚构零分。校验器检查判定与分数、已知满分、来源角色、答案关系及父题/小问合计。

稳定 draft key 让重识别更新已有题目。省略可选字段保留旧值，明确空字段替换旧值。仓储保护手动评分，以及教师模式下的教师评分/证据，也保护相关小问。这不是所有文字字段的完整版本历史。结构化编辑器原子保存草稿并标记手动评分，广泛重新处理前仍应备份。

错题是派生视图：题目或任一小问为 `partial`、`incorrect`、`unanswered` 即收录，单独 `uncertain` 不收录。参考答案与覆盖检查使用已存批改结果，不是另一次独立模型判断。

源码：[领域校验](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Domain/GradingValidation.cs)、[评分保护](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Storage/LibraryGrading.cs)、[编辑器](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.App/MainWindow.Editing.cs)、[错题判定](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.App/ViewModels/QuestionViewModel.cs)、[结果检查](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.App/MainWindow.Results.cs)。

## 任务、进度与执行

队列使用有界 channel 和单个处理 worker，记录状态/活动，协调提交与取消，并为每个任务快照执行策略。进度统计读页和保存，基于轮次的百分比不是耗时预测。流式活动可在完整答复前反馈接收/思考状态。

启动时将未完成任务标为中断，不重放旧许可，也不假装恢复部分完成的模型会话，已提交题目仍可访问。

许可代理绑定具体调用的序列化快照与摘要，许可只能消费一次；取消撤销存活许可，任务授权不跨重启。工作目录由运行器提供，不接受模型参数随意指定。

本机执行使用当前账户的 Windows 进程。沙箱为每次调用建立 AppContainer，复制输入、只读访问专用计算运行时，仅写自己的结果目录。请求/响应核验任务、调用、随机 nonce 和摘要。网络能力独立，默认关闭。失败不会静默本机重试。当前默认跳过逐次许可，需要检查的用户应在提交前选择询问模式。

源码：[任务队列](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Application/Jobs/JobQueue.cs)、[许可](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Application/Execution/PermissionBroker.cs)、[本机执行](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Execution/HostToolExecutor.cs)、[沙箱执行](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Execution/SandboxToolExecutor.cs)、[AppContainer](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Execution/AppContainerControl.cs)。

## 用量与费用

成功的模型轮次记录用量、配置价格、货币和估算，按四个互不重叠的桶计费：

`费用 = (未缓存输入 × 输入单价 + 缓存读取 × 读取单价 + 缓存写入 × 写入单价 + 输出 × 输出单价) / 1,000,000`

零 token 桶无价格也计零。缺必要数量、非零桶缺价格、总数不一致或溢出会产生未知估算。协议适配器先归一化供应商报告，不虚构缺失缓存统计，宁可无法估算也不显示误导性零费用。

源码：[协议与估算](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Providers/ProviderProtocol.cs)、[资料库用量](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Jobs/LibraryUsage.cs)、[任务界面](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.App/MainWindow.Tasks.cs)、[人民币参考](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Providers/CnyExchangeRates.cs)。

## 存储、复制与恢复

资料库使用 `study.sqlite3` 和 `assets` 目录，单一所有者线程按队列顺序执行仓储操作。SQLite 外键、WAL、事务和写入租约协调一致性。结构化题目使用源生成 JSON，与关系型文档/任务元数据共同存储。当前 schema 为 3，支持的升级执行嵌入迁移，升级已有旧 schema 前备份数据库。

备份服务创建暂存目录、执行 SQLite 在线快照、复制受管理资源、写哈希清单、校验后完成。复制并切换使用此服务，保留旧库。恢复/迁移代码创建新目标而不替换原件。实现服务比当前菜单更广：独立备份/恢复/旧版导入及原件打印处理器存在，但未接入当前用户菜单。因此用户指南描述退出后完整目录备份、已有库选择、复制切换和 PDF 阅读器打印。

凭据不在库备份中。语言偏好与资料库位置选择属于本机设置。学习资料本地保存，但不是加密保险库；识别会向所选服务共享图片/上下文，直接执行代码拥有账户权限。

源码：[仓储](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Storage/LibraryRepository.cs)、[SQL 迁移](https://github.com/TaiRuiQu/oh-my-study/tree/main/src/OhMyStudy.Infrastructure/Storage/Migrations)、[备份](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Storage/LibraryBackup.cs)、[迁移](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Storage/LibraryMigrationService.cs)、[资料库设置](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.App/MainWindow.LibrarySettings.cs)、[凭据存储](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Credentials/WindowsCredentialStore.cs)。

## 阅读、公式与 PDF 导出

阅读使用原生页面图片、有界缓存、视口转换和 WinUI 呈现。公式阅读使用 VelociTex/原生渲染，不依赖嵌入网页。结构化编辑器将 LaTeX 源码与渲染显示分开。

导出把已存题目转换为 `ExamDocument`，区分题目/答案版本及 A4 纵向、A3 横向。应用从受管理页面裁图、去重、检查手写标记并限制图片/文字/题数。保留小问结构、原题号，并分配连续导出题号。

VelociTex 将支持的公式转 SVG。Typst 用固定模板、转义文字和受控本地资源编译，不把用户/模型文字当成可执行 Typst 模板。导出使用专用临时根目录、有界进程和空包路径。不支持或过宽公式可回退源码并给诊断，避免静默消失。打印当前以 Windows 新宋体 NSimSun 支持中英为重点。应用读取完成 PDF 后才写目标，实际打印前仍需检查。

源码：[阅读会话](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.App/Services/NativeReadingSession.cs)、[缓存](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Documents/BoundedPageCache.cs)、[公式渲染](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Documents/VelociTexFormulaRenderer.cs)、[导出组装](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.App/MainWindow.Documents.cs)、[Typst 服务](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Documents/TypstDocumentService.cs)。

## 本地化、打包与验证

XML 资源提供简中、英、日、韩界面文字。语言选择与回退独立于试卷内容，打印字体和 AI 输出指令各有自己的规则。

构建用 `global.json` 固定 SDK、集中管理包版本，并保留各发布配置锁文件。脚本准备原生依赖和运行时。发布包括 AOT、AVX512 AOT、自包含、依赖框架版本，分发 MSI/便携包，并支持有兼容基线的补丁包。版本影响 CPU/运行时要求，不改变题目数据模型。

CI 入口执行格式检查、仓库/构建检查、可执行测试与包验证。测试覆盖领域、存储、供应商、执行、批改、媒体/文档、集成、安装。CI 测试阶段发布并运行 Native AOT 控制台套件；桌面视觉验收与物理打印独立进行。这是验证设计说明，不代表每个工作副本都已运行全部检查。

源码：[本地化](https://github.com/TaiRuiQu/oh-my-study/tree/main/src/OhMyStudy.App/Localization)、[SDK](https://github.com/TaiRuiQu/oh-my-study/blob/main/global.json)、[包版本](https://github.com/TaiRuiQu/oh-my-study/blob/main/Directory.Packages.props)、[CI 入口](https://github.com/TaiRuiQu/oh-my-study/blob/main/packaging/Invoke-CI.ps1)、[工作流](https://github.com/TaiRuiQu/oh-my-study/blob/main/.github/workflows/ci.yml)、[测试](https://github.com/TaiRuiQu/oh-my-study/tree/main/tests)、[安装](https://github.com/TaiRuiQu/oh-my-study/tree/main/src/OhMyStudy.Setup)。
