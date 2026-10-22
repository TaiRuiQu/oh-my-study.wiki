# 2. Import and recognize your first exam

[Home](https://github.com/TaiRuiQu/oh-my-study/wiki/Home) · [Quick Start](https://github.com/TaiRuiQu/oh-my-study/wiki/Quick-Start) · [简体中文](https://github.com/TaiRuiQu/oh-my-study/wiki/Quick-Start-First-Exam-zh-CN)

![Study workflow: model setup, local import, recognition, source review, question collections, and PDF export.](https://raw.githubusercontent.com/wiki/TaiRuiQu/oh-my-study/images/study-workflow.png)

## Prepare a small, readable sample

Use a PDF, PNG, JPEG, or WebP. Check that it opens and the question numbers, diagrams, and writing are readable. An exam including reference pages is limited to 12 pages; a single source file is limited to 64 MiB and an import batch to 256 MiB. Images may not exceed 40 million pixels.

For your first run, use material you can check yourself. A small blank paper is useful for learning recognition; a small answered paper demonstrates grading.

## Choose the right mode

| Your material | Import mode | What to expect |
| --- | --- | --- |
| Questions with no student work | Blank exam | Structured questions without graded attempts. |
| Student work needing evaluation | Answered, needs grading | Student answers plus AI grading. |
| A teacher has already marked it | Already graded by a teacher | Teacher evidence and protected explicit teacher results. |

Do not select answered mode simply to make an empty practice paper appear in Wrong questions. Blank mode intentionally does not classify unfilled questions as mistakes.

## Start processing

Click Import exam, select the files, choose the mode/model, and review thinking options. Keep the default thinking choice unless you have confirmed another option is supported. If capabilities are unconfirmed, understand the uncertainty before allowing a trial.

The confirmation explains provider uploads and may show a sandbox-unavailable warning. Import and recognize starts local preservation and queues recognition. Your external source file is not the app's only copy after import.

## Follow the first result

Open Tasks. Reading, saving, computation, and completion are distinct activities. A question can appear before the job finishes. A saved original is evidence of import, not of complete recognition.

If the task fails, keep the imported exam. Read the error, fix the provider/model or material problem, and re-recognize that exam. This may incur fresh usage, but avoids unnecessary duplicate imports.

Implementation and reference: [MainWindow.Library.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.App/MainWindow.Library.cs) · [LibraryContracts.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Storage/LibraryContracts.cs)

---

[Previous chapter](https://github.com/TaiRuiQu/oh-my-study/wiki/Quick-Start-Setup) · [Section contents](https://github.com/TaiRuiQu/oh-my-study/wiki/Quick-Start) · [Next chapter](https://github.com/TaiRuiQu/oh-my-study/wiki/Quick-Start-Verify)
