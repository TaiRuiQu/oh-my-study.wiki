# 供应商适配、工具循环、流式与用量

[首页](https://github.com/TaiRuiQu/oh-my-study/wiki/Home-zh-CN) · [技术内幕](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-for-nerds-zh-CN) · [English](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-Model-Loop)

![数据边界：资料库保留原件与记录，供应商接收图片与上下文，可选代码遵循独立执行策略。](https://raw.githubusercontent.com/wiki/TaiRuiQu/oh-my-study/images/data-boundaries.png)

## 统一轮次契约，不同协议

Responses/Messages 归一化文字、调用、上下文、用量、进度，同时保留原生续接。函数输出与 tool-result 形状不同，若都当聊天字符串会丢调用身份及所需推理上下文。

SDK 适配器负责各自收发，ProviderProtocol 映射并检查结构。流组装器一边反馈接收/思考一边构建完整轮次，部分展示文字不是已校验工具结果。

## 进入会话的内容

上下文含文档、已有题目、参考，图像按 read_page 返回。共享指令先于任务数据，文档只是证据，不能授权改指令。

整卷一个会话，不是多代理逐题独立解答。稳定键、跨页和参考上下文对续题、教师保护很重要。

## 工具是持久化协议

| 阶段 | 操作 |
| --- | --- |
| 查看 | 整页，必要时裁片/旋转。 |
| 参考 | save_references 完整列表。 |
| 整卷提取 | save_paper_info、含完整小问树的 save_question。 |
| 计算 | 执行策略约束的 python/shell。 |
| 核对 | finish 必需覆盖。 |

仅答案任务无存题/试卷信息/计算工具。调用返回成功或错误，错误进入续接让模型修参数后再依赖处理。

## 有界恢复

最多 60 轮、联动 20 分钟，每次代码 60 秒。两次提示后第三次连续纯文字失败。工具错误不是成功，传输/凭据/I/O 不进普通修参数循环。

输出上限还受模型最大值与思考约束。上限防无限运行，不保证每份有效试卷都能完成。

## 用量记录而非从文字猜

成功轮次记供应商/模型、归一化用量、价格、货币和估算。四桶为未缓存输入、缓存读、缓存写、输出。缺必要数量或非零桶价格则未知，零桶无价格可计零。

不按字符猜 token，不把缺缓存当零。目录价格和汇率是参考，不是账单证据。

源码: [GradingRunner.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Grading/GradingRunner.cs) · [GradingTools.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Grading/GradingTools.cs) · [ProviderProtocol.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Providers/ProviderProtocol.cs) · [ProviderStream.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Providers/ProviderStream.cs)

---

[上一章](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-Document-Pipeline-zh-CN) · [章节目录](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-for-nerds-zh-CN) · [下一章](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-Validation-Grading-zh-CN)
