# Job lifecycle, cancellation barriers, and code isolation

[Home](https://github.com/TaiRuiQu/oh-my-study/wiki/Home) · [Tech for nerds](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-for-nerds) · [简体中文](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-Jobs-Execution-zh-CN)

![Task lifecycle: queued, running, optional permission wait, running again, and completed; earlier saved results survive cancellation or failure.](https://raw.githubusercontent.com/wiki/TaiRuiQu/oh-my-study/images/task-lifecycle.png)

## Queue, context, and store

JobQueue owns a bounded channel and the execution controls for submitted jobs. IJobStore persists snapshots/events; IJobRunner performs work; IToolExecutor runs an authorized call. The context is constructed by the queue and exposes progress, activity, commit, and execute operations rather than unrestricted queue internals.

A single AI worker avoids overlapping recognition jobs. Durable events give the task page state beyond a transient spinner. Streaming model progress and individual tools update that event stream.

## A save crosses cancellation control

The runner commits through JobContext rather than writing arbitrary results after cancellation. The repository checks that a grading job is running and its document snapshot still matches current page order/rotation. This prevents stale work from silently writing against changed source structure.

Earlier successful commits remain if the job later stops. Cancellation is therefore a forward stop, not a transaction that rolls the entire paper back. On startup nonterminal persisted jobs become interrupted; an old model conversation is not automatically replayed.

## Approval identifies one immutable request

The broker serializes the reviewed call, including nested arguments. Its digest binds a decision to that snapshot. AuthorizedCall can be consumed once and has a revocation token. Reused call IDs are rejected; a changed digest requires a fresh review.

Task-level permission applies only within the registered job and is not restored after restart. This avoids converting a one-time decision into an indefinite machine-wide grant.

## Host and sandbox execution differ

Host tools run with the current Windows account. Ask mode reviews before host execution; direct mode skips that review. The default preference is direct mode.

Sandbox execution creates a separate AppContainer per call, copies inputs, grants read access to the private runtime, and writes to a private result folder. Requests/responses include protocol version, job/call identity, nonce, and digest checks. Results must belong to the authorized session, not merely exist as a conveniently named file.

## Failure and cleanup are part of isolation

Call execution is time-bounded and cancellation/revocation is linked to worker lifetime. The executor checks session state and cleans up; a failed cleanup can prevent another session until restart. Sandbox failures do not silently rerun under host permissions.

Availability is probed before job submission. If unavailable, the proposed local policy is disclosed in the start dialog. Enabling sandbox outbound networking is distinct from exposing local files/network, and it does not affect the separate model-provider HTTP request path.

Source: [JobQueue.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Application/Jobs/JobQueue.cs) · [JobContracts.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Application/Jobs/JobContracts.cs) · [PermissionBroker.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Application/Execution/PermissionBroker.cs) · [SandboxToolExecutor.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Execution/SandboxToolExecutor.cs)

---

[Previous chapter](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-Validation-Grading) · [Section contents](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-for-nerds) · [Next chapter](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-Storage-Recovery)
