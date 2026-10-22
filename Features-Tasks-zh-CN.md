# 任务进度、取消与执行请求

[首页](https://github.com/TaiRuiQu/oh-my-study/wiki/Home-zh-CN) · [功能详解](https://github.com/TaiRuiQu/oh-my-study/wiki/Feature-Guide-zh-CN) · [English](https://github.com/TaiRuiQu/oh-my-study/wiki/Features-Tasks)

![任务生命周期：排队、运行、可选许可等待、继续运行、完成；取消或失败保留之前成功保存。](https://raw.githubusercontent.com/wiki/TaiRuiQu/oh-my-study/images/task-lifecycle.png)

## 理解实时任务

一次一个 AI 任务，其他排队。选对任务，查看状态、已存题数、最新活动和用量。旧题存在不证明本轮完成。

日志区分接收/思考与工具：读页、存参考、存题、计算、finish 各不同。成功工具行简洁不代表未执行，不需要重复全部模型文字。

百分比跟随处理活动和轮次，不预测剩余分钟。等待可能来自供应商或许可，不一定界面卡死。

## 处理许可等待

询问模式查看执行请求，核对 Python/PowerShell 做什么，再允许或拒绝。允许后续仅当前任务，稍后只是延后，既非拒绝也非自动允许。

默认直接本机执行；希望后续询问需先改设置再提交，运行中改偏好不改本任务冻结策略。

## 理解沙箱

每次调用一个 AppContainer，访问输入副本、专用结果、只读运行时。默认网络关闭，这是进程隔离，不是 Windows Sandbox 虚拟机。

启动探测不可用时对话框先解释本机回退，不接受可取消。可用沙箱内调用失败不自动本机重跑。模型上传与沙箱联网不同。

## 取消与恢复

取消停止后续工作，保留已提交题目，不能撤销远端已用费用或成功保存。最小化继续，退出停止，下次标中断，需新任务继续。

两次继续提示后，第三次连续无工具纯文字会失败；更换可靠使用工具的模型/选项，不把文字当已存。

恢复先读最后失败活动，修正原因后对已有试卷重识别。可先人工检查已存成果，再决定是否需要额外调用。

实现与参考: [MainWindow.Tasks.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.App/MainWindow.Tasks.cs) · [JobQueue.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Application/Jobs/JobQueue.cs) · [PermissionBroker.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Application/Execution/PermissionBroker.cs)

---

[上一章](https://github.com/TaiRuiQu/oh-my-study/wiki/Features-References-zh-CN) · [章节目录](https://github.com/TaiRuiQu/oh-my-study/wiki/Feature-Guide-zh-CN) · [下一章](https://github.com/TaiRuiQu/oh-my-study/wiki/Features-Export-zh-CN)
