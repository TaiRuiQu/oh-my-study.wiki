# Task progress, cancellation, and execution requests

[Home](https://github.com/TaiRuiQu/oh-my-study/wiki/Home) · [Feature Guide](https://github.com/TaiRuiQu/oh-my-study/wiki/Feature-Guide) · [简体中文](https://github.com/TaiRuiQu/oh-my-study/wiki/Features-Tasks-zh-CN)

![Task lifecycle: queued, running, optional permission wait, running again, and completed; earlier saved results survive cancellation or failure.](https://raw.githubusercontent.com/wiki/TaiRuiQu/oh-my-study/images/task-lifecycle.png)

## Interpret the live task

One AI task runs at a time and other jobs queue. Select the task you mean to inspect, then read its state, saved-question count, latest activity, and usage details. Older saved questions do not prove the current run has reached completion.

The log distinguishes model receiving/thinking from tool work. Reading a page, saving references, saving a question, calculating, and checking finish are different operations. A compact successful-tool row need not repeat all the model's text to establish that the operation succeeded.

Progress percentages follow processing activity and model rounds, not a forecast of remaining minutes. A wait can reflect provider latency or permission review rather than a frozen UI.

## Deal with permission waits

In ask mode, View execution request opens the exact Python/PowerShell request. Read what it computes and decide Allow or Deny. Allow later calls grants permission only for this task. Later defers the decision and leaves the job waiting; it is not a denial or an automatic approval.

Current defaults use direct host execution. To make future tasks ask, change Settings → Execution before submitting them. Changing the preference while a task runs does not rewrite its frozen policy.

## Understand sandbox choice

Sandbox mode uses AppContainer per call. It gives access to copied inputs, a private result folder, and read access to the computation runtime. Networking is off unless enabled. This is process isolation, not a Windows Sandbox VM.

If the capability check reports sandbox unavailable, the start dialog explains the local execution fallback before submission. Cancel if that is unacceptable. A call that fails inside an available sandbox does not automatically rerun on the host. AI provider uploads remain separate from sandbox networking.

## Cancel and recover

Cancel stops future task work and retains committed questions. It cannot undo remote usage already incurred or a completed save. Minimizing keeps work alive; exiting stops it. On next startup unfinished jobs become interrupted and require a fresh run to continue processing.

Repeated text-only replies are another failure mode: after two continuation prompts, a third consecutive reply without tools fails. Switch to a model/options that reliably use tools rather than assuming its prose was saved.

For recovery, read the last failed activity first, correct the cause, and re-recognize the existing exam. Use saved results for manual review while deciding whether another model call is necessary.

Implementation and reference: [MainWindow.Tasks.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.App/MainWindow.Tasks.cs) · [JobQueue.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Application/Jobs/JobQueue.cs) · [PermissionBroker.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Application/Execution/PermissionBroker.cs)

---

[Previous chapter](https://github.com/TaiRuiQu/oh-my-study/wiki/Features-References) · [Section contents](https://github.com/TaiRuiQu/oh-my-study/wiki/Feature-Guide) · [Next chapter](https://github.com/TaiRuiQu/oh-my-study/wiki/Features-Export)
