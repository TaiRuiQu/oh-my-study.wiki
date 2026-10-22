# 任务生命周期、取消屏障与代码隔离

[首页](https://github.com/TaiRuiQu/oh-my-study/wiki/Home-zh-CN) · [技术内幕](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-for-nerds-zh-CN) · [English](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-Jobs-Execution)

![任务生命周期：排队、运行、可选许可等待、继续运行、完成；取消或失败保留之前成功保存。](https://raw.githubusercontent.com/wiki/TaiRuiQu/oh-my-study/images/task-lifecycle.png)

## 队列、上下文、存储

JobQueue 管有界 channel 和控制，IJobStore 存快照/事件，IJobRunner 做工作，IToolExecutor 执行已授权调用。上下文只能由队列构造，提供进度、活动、提交、执行，不暴露任意内部控制。

单 AI worker 避免重叠，持久事件让任务不只剩临时转圈，流式和工具活动写事件。

## 保存穿过取消控制

运行器通过 JobContext 提交。仓储检查任务仍运行且文档页序/方向快照一致，避免旧工作对新结构静默写入。

之前提交保留，取消是停止后续，不整卷回滚。启动把非终态标中断，不自动重放旧会话。

## 许可绑定不可变请求

代理序列化含嵌套参数的调用，摘要绑定决定。许可只能消费一次且可撤销；重复调用 ID 拒绝，摘要改变需重新查看。

任务授权只注册任务内有效，不跨重启，避免单次决定变无限整机授权。

## 本机与沙箱不同

本机用当前账户，询问先审后执行，直接跳过，默认直接。

沙箱每次 AppContainer，复制输入、只读运行时、专用输出。请求/响应包含版本、任务/调用、nonce、摘要，结果必须属于授权会话，不是有同名文件就行。

## 隔离含失败与清理

调用有超时，取消/撤销联动 worker。检查会话并清理，清理失败可能阻止后续直到重启，不静默改本机执行。

提交前探测可用性，不可用时启动框披露本机策略。出站网络与本地文件/网络权限不同，也不控制独立供应商 HTTP 路径。

源码: [JobQueue.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Application/Jobs/JobQueue.cs) · [JobContracts.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Application/Jobs/JobContracts.cs) · [PermissionBroker.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Application/Execution/PermissionBroker.cs) · [SandboxToolExecutor.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Execution/SandboxToolExecutor.cs)

---

[上一章](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-Validation-Grading-zh-CN) · [章节目录](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-for-nerds-zh-CN) · [下一章](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-Storage-Recovery-zh-CN)
