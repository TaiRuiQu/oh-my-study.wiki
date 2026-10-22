# Feature Guide

[Home](https://github.com/TaiRuiQu/oh-my-study/wiki/Home) · [Quick Start](https://github.com/TaiRuiQu/oh-my-study/wiki/Quick-Start) · **Feature Guide** · [Tech for nerds](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-for-nerds) · [简体中文](https://github.com/TaiRuiQu/oh-my-study/wiki/Feature-Guide-zh-CN)

## Chapter reading path

Choose a workflow below for prerequisites, exact behavior, worked examples, limits, and recovery steps. The quick reference remains farther down this page.

![Evidence model: a normalized region on the unrotated source page links to structured question blocks, answers, grades, and nested parts.](https://raw.githubusercontent.com/wiki/TaiRuiQu/oh-my-study/images/question-evidence.png)

| Chapter | What you will learn |
| --- | --- |
| [Providers, models, thinking, and cost configuration](https://github.com/TaiRuiQu/oh-my-study/wiki/Features-Models) | Configuration fields, catalog drafts, thinking, and a cost example. |
| [Import modes, limits, and original-page management](https://github.com/TaiRuiQu/oh-my-study/wiki/Features-Import) | Format/size limits, three mode contracts, page order and evidence. |
| [Reading, navigation, and structured question editing](https://github.com/TaiRuiQu/oh-my-study/wiki/Features-Workspace-Editing) | Search/sort, original viewer, shortcuts, blocks and nested parts. |
| [Reference answers, grading evidence, and re-recognition](https://github.com/TaiRuiQu/oh-my-study/wiki/Features-References) | Matching evidence, grading priority, coverage, safe reruns. |
| [Task progress, cancellation, and execution requests](https://github.com/TaiRuiQu/oh-my-study/wiki/Features-Tasks) | Activity logs, permissions, sandboxing, cancellation and interruption. |
| [PDF editions, page layouts, figures, and formula checks](https://github.com/TaiRuiQu/oh-my-study/wiki/Features-Export) | Scope, editions, layouts, figures and formula diagnostics. |
| [Library location, backups, recovery, and deletion](https://github.com/TaiRuiQu/oh-my-study/wiki/Features-Library) | Copy/switch, independent backups, recovery and deletion scope. |
| [Troubleshooting, appearance, language, and practical limits](https://github.com/TaiRuiQu/oh-my-study/wiki/Features-Troubleshooting) | Stage-based diagnosis, language/font limits, useful issue reports. |

The overview below is a reference; open a chapter for the detailed walkthrough.

## Contents

- [Providers, models, and pricing](#providers-models-and-pricing)
- [Importing and grading](#importing-and-grading)
- [Exams and originals](#exams-and-originals)
- [Editing questions](#editing-questions)
- [Question bank and wrong questions](#question-bank-and-wrong-questions)
- [References, results, and re-recognition](#references-results-and-re-recognition)
- [Tasks and execution permissions](#tasks-and-execution-permissions)
- [PDF export](#pdf-export)
- [Library, backup, and deletion](#library-backup-and-deletion)
- [Appearance and language](#appearance-and-language)
- [Troubleshooting](#troubleshooting)

## Providers, models, and pricing

In **Settings**, add a provider with a name, API type, base address, and API key, then save. Match the API type to the service: the app supports **OpenAI Responses** and **Anthropic Messages**. A different API shape cannot be made compatible just by changing the model ID.

Use **Import models** to select offered models, or **Add model** for a manual ID. The editor includes display name, ID, context window, image/tool support, thinking options, prices, and currency. Recognition needs image input and tool calling. Leave unknown capabilities unconfirmed; the processing dialog can let you attempt an unconfirmed configuration. Explicitly unsupported capabilities can prevent a task from starting.

Thinking controls depend on API type and saved capabilities. Configure only options supported by your service. Budget-based thinking for Messages requires an integer budget of at least 1,024 tokens. More thinking may increase time and cost without guaranteeing correctness.

**Fill from models.dev** retrieves reference metadata for the exact model ID. Review it and click **Save model**; filling the form alone does not save. Importing a model list also does not prove every capability. **Test connection** sends a short, potentially billable request; success does not establish accuracy on exams. Deleting a provider or model retains existing study materials and results.

Prices are per **one million tokens**, separately for ordinary input, cache reads, cache writes, and output, in USD or CNY. **Tasks → Details** shows usage and estimated cost. Missing rates or required statistics can make estimates unavailable; “not provided” differs from zero. Estimates use recorded model-call pricing. Any displayed CNY conversion is a reference based on an exchange-rate feed, not a billing quote. Provider billing is authoritative.

## Importing and grading

Choose **Import exam**, select supported files, choose a mode/model, confirm thinking and capability options, then **Import and recognize**. Originals are copied into the library; PDF pages and image previews are prepared locally before model processing.

| Mode | Expected result |
| --- | --- |
| Blank exam | Extract questions, options, figures, and available answers/explanations without graded student attempts. |
| Answered, needs grading | Extract responses and grade against verified references where available; otherwise use the model's solution. |
| Already graded by a teacher | Preserve explicit teacher verdicts/scores; use AI where teacher results are unknown and supplement explanations. |

Limits are **12 pages per exam including references**, **64 MiB per source file**, **256 MiB per import batch**, and **40 million pixels per input image**. PDFs count by their pages. Split longer exams or reduce oversized images. Supported formats are PDF, PNG, JPEG, and WebP; decrypt password-protected PDFs first.

Preservation and recognition are separate stages. If recognition fails after import, open the saved exam, fix the cause, and use **Re-recognize**. You do not need to delete and re-import a preserved original just because a task failed.

The app separates student answers, teacher evidence, reference answers, and AI solutions. Generated explanations, subject labels, knowledge points, and uncertainty reasons are currently requested in Simplified Chinese; transcribed content preserves the source language. Interface language does not change these model instructions.

## Exams and originals

In **Exams**, search by title or subject, filter by subject, and sort newest/oldest first, by title, by subject, or by descending score rate. Score rate uses earned/possible when the maximum is positive. Open an exam to see its questions. **Exam information** edits title, subject, earned total, and possible total; leave unknown totals blank. User-edited paper information is protected during later model processing.

**View original** opens the viewer. Use page, zoom, fit-to-page, and rotation controls. **Locate in original** uses a question's source region; continued questions can have multiple regions. **Recognition results** can open reference evidence.

In **More → Manage pages**, move pages up/down, rotate, or remove unused pages, then save. Pages referenced by questions, student work, teacher evidence, or references cannot be removed directly; at least one page must remain. Ordering/rotation are stored while original document bytes are preserved. If saving is blocked during a task, finish or cancel it first.

## Editing questions

Select a question and choose **Edit question**. The editor keeps a draft until **Save** succeeds. Expand the relevant sections:

| Section | Editable content |
| --- | --- |
| Identification | Printed number, subject, question type. |
| Stem | Ordered text, LaTeX formulas, tables, and source-image regions; add, move, or remove blocks. |
| Options | Add, edit, reorder, or remove choices. |
| Answers and notes | Standard answer, explanation, knowledge points, uncertainty notes. |
| Scores and evidence | Maximum points and source regions; for attempts, student answer/regions, verdict, earned score, grading reason, and solution. |
| Subquestions | Expand/edit nested parts, add parts, and reorder or remove eligible content. |

Tables support rows and cells. Image blocks use an original-page region, caption, and handwriting flag. Region fields are percentages relative to the **unrotated full page**: left, top, width, height. A crop is not an independent replacement file. Use a genuinely clean source region for a clean question sheet; clearing a handwriting flag does not erase handwriting.

Unknown scores remain blank. Scores must be nonnegative, earned cannot exceed possible, and parent/part totals must agree. Correct means full credit, partial means strictly between zero and full credit, and uncertain means earned points are unknown. If saving fails, check numbers, score totals, and source bounds; wait for active processing to finish if necessary.

Teacher comments and conflicts appear as evidence. Saving through the structured editor marks attempt grades in that question tree as manual, so later AI runs preserve them. Quick answer/notes edits also need an explicit save. Save before leaving or switching libraries. Re-recognition can update non-grade content; back up before substantial reprocessing.

## Question bank and wrong questions

**Question bank** gathers saved questions across exams. **Wrong questions** includes a top-level question if it or any nested part is **partial**, **incorrect**, or **unanswered**. Blank-exam questions have no graded attempts and do not enter simply because nobody answered them.

**Uncertain** means insufficient evidence, not an established mistake, and does not by itself enter Wrong questions. Review uncertainty notes/originals separately. Correct grades in the editor; the collection reflects saved results rather than a separate manual bookmark.

## References, results, and re-recognition

1. Open the exam and **Add reference answers** to append files. The combined 12-page limit still applies.
2. Choose **More → Organize reference answers**, select a model/options, and start the reference-only task.
3. Open **Recognition results** to inspect answers, matched question/part numbers, unmatched reasons, and source-page links.
4. To apply references to grading, start **Re-recognize** for the whole exam. Organizing references alone does not regrade or rewrite questions.

Matches must agree on number and content; identical printed numbers alone are insufficient. Where a verified reference is used, an AI disagreement is recorded separately. Explicit teacher results in teacher mode and existing manual grades take priority.

Results also report pages as covered, unreadable, or containing no questions, with relevant question/part counts and reasons. Review these even after completion. Coverage checks cannot establish that every symbol was transcribed correctly.

Whole-exam re-recognition reuses existing keys, saves progressively, and can incur charges. Missing optional fields preserve existing values; explicit empty replacements can clear non-protected content. Committed results remain after cancellation or failure.

## Tasks and execution permissions

**Tasks** shows state, progress, saved-question count, activity logs, and costs. One AI job runs at a time; others queue. Use the latest-entry control to return to new activity, or open the question bank to inspect saved work.

Progress reflects model/tool activity, not a precise time estimate. Logs distinguish receiving/thinking, successful tools, waiting calls, and failures. Text alone does not save: the app prompts continuation after each of the first two consecutive text-only replies; a third consecutive text-only reply fails the task. Those calls still count toward usage.

Cancel stops further work but keeps committed questions. Minimizing permits continued work; exiting stops it. Unfinished tasks are marked interrupted on next startup rather than silently resuming the model conversation. Correct the cause and start re-recognition.

Set **Settings → Execution → Code and commands** before starting:

| Mode | Effect |
| --- | --- |
| Ask every time | Review model-requested Python/PowerShell before it runs locally. |
| Run in sandbox | Each call uses a separate Windows AppContainer, copied inputs, and private result folder. Network is denied by default. |
| Run directly on this machine | Current default. Code uses your Windows account's file/network permissions without a prompt per call. |

In ask mode, open **View execution request**, inspect code, and **Allow** or **Deny**. Allowing later calls applies only to this task. **Later** keeps waiting; return or cancel. Settings changes affect new tasks.

Sandbox availability is checked at startup of a task. If unavailable, the app explains the proposed local run before starting; cancel if you do not accept it. Sandbox code failures do not automatically retry on the host. Enabling sandbox networking grants outbound Internet access, not arbitrary local-file or local-network access. AppContainer uses process isolation and needs neither a VM nor Windows Sandbox. Recognition still contacts the provider regardless of code-execution mode.

## PDF export

Save edits, open an exam/question list, and **Export questions**. Confirm the count: export includes **currently displayed saved questions**, not just the highlighted item. Choose **A4** portrait or **A3 landscape**, then **Questions** or **Answers and explanations**, and a destination.

Question sheets contain stems, choices, figures, subquestions, and writing space. Answer sheets include questions with standard answers/explanations. These are separate exports; student-attempt text is not the answer key. Numbering is sequential with original numbers retained in the body. A3 landscape uses two columns.

Question-sheet export is blocked for figures flagged as containing handwriting, including nested parts. Replace them with clean source regions. Export supports up to 500 top-level questions and enforces text/image limits; use smaller batches if needed. Unsupported or oversized formulas may retain source notation with a diagnostic. Inspect formulas, figures, and page breaks before printing in a PDF reader. Export is local and makes no model calls.

## Library, backup, and deletion

Default location: `%LOCALAPPDATA%/OhMyStudy/Library`. **Settings → Library → Save location** shows the actual path; **Open folder** opens it. A complete library includes its database and managed assets, not just exports.

- **Change location:** save edits, end tasks/model requests, choose a parent folder, then **Copy and switch**. A new `OhMyStudy资料库` is created there; the original remains. Choose another destination if that folder exists.
- **Select existing library:** select a complete current-version library. This opens it without merging. Keys may need re-entry on another account/computer.
- **Manual backup:** save, quit, and copy the entire directory. Copying only `study.sqlite3` while running can omit committed write-ahead-log data; copying only the database also omits originals.
- **Recovery:** preserve the untouched backup, make a copy, and select the copy as an existing library. If rejected, preserve it and check version/completeness. Older materials require a compatible migration path; do not overwrite them with an empty library.

Keys are in the current account's Windows Credential Manager and do not travel with the library. Protect backup copies as you would the originals. Read [installation and upgrades](https://github.com/TaiRuiQu/oh-my-study/blob/main/docs/installation.md) before changing versions.

**Delete exam**, from its context menu or **More**, removes its questions, references, task records, and stored original after confirmation. There is no app undo; back up first. Deleting a provider/model does not delete exams.

## Appearance and language

**Settings → Appearance** offers system/light/dark. Languages are Follow Windows, Simplified Chinese, English, Japanese, Korean. Save and restart after a language change. This computer's preference is independent of the library; unsupported Windows languages fall back to English, Chinese locales use Simplified Chinese.

UI language does not translate imported questions, edits, or model output. Chinese/English are the main typesetting targets; Japanese/Korean UI support does not add print fonts. Inspect PDFs using those scripts.

Keyboard shortcuts: **Ctrl+O** imports, **Ctrl+S** saves the settings form or current quick edits, **Ctrl+E** opens the question editor, **Ctrl+0** fits the original page, and **Ctrl+1/2/3/4** opens Exams/Question bank/Wrong questions/Tasks. Open dialogs retain their own keyboard handling. On narrow windows, the original viewer can replace the question area; close the original to return to questions.

## Troubleshooting

| Symptom | Next step |
| --- | --- |
| No recognition model | Save a provider, key, and at least one model. |
| Connection/recognition fails | Check API type/address, key, exact model ID, quota, image/tool capability, thinking, and network. |
| Original saved but task failed | Read the error, fix the cause, and re-recognize; saved results remain. |
| Task waits | Check execution requests; allow, deny, or cancel. |
| Repeated text-only replies | Use a model that reliably calls tools or adjust thinking; text cannot save questions. |
| Missing questions/unclear grades | Check coverage, reference matches, uncertainty notes, and originals; edit or reprocess. |
| Cannot import | Check page/file/pixel limits, integrity, and PDF encryption. For missing components, re-extract fully or repair/reinstall. |
| Cannot save/manage pages | Check validation and page references; end active processing. |
| Cost unavailable | Check rates and usage; missing cache statistics are not zero. |
| Cannot export | Save, check handwritten figures/source regions and destination, then try a smaller batch. |
| Formula source in PDF | Review fallback, correct/simplify the formula if appropriate, and inspect before printing. |
| Library unavailable | Reconnect the disk or select an intact copy; check permissions/free space before moving. |

When [reporting issues](https://github.com/TaiRuiQu/oh-my-study/issues), include app/package/Windows versions, steps, and the error. Remove API keys and private exam/student content from shared logs or screenshots.
