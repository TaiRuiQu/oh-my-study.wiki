# Reference answers, grading evidence, and re-recognition

[Home](https://github.com/TaiRuiQu/oh-my-study/wiki/Home) · [Feature Guide](https://github.com/TaiRuiQu/oh-my-study/wiki/Feature-Guide) · [简体中文](https://github.com/TaiRuiQu/oh-my-study/wiki/Features-References-zh-CN)

![Evidence model: a normalized region on the unrotated source page links to structured question blocks, answers, grades, and nested parts.](https://raw.githubusercontent.com/wiki/TaiRuiQu/oh-my-study/images/question-evidence.png)

## Adding a file is not applying its answers

Add reference answer pages to the open exam, keeping the combined page count within 12. The pages are source material. Organize reference answers starts a separate reference-only model task that extracts and matches entries. Existing question grades do not automatically change.

After that task, open recognition results. Each entry includes its printed number, answer, optional explanation, match or uncertainty, and original evidence. Use the source link to verify a suspected mismatch.

## Match by content as well as number

Two exam sections can both contain Question 1. The same number in an answer key is insufficient. Check subject, stem context, part structure, and the answer's meaning.

An answer can remain unmatched with a reason rather than forcing a weak association. One question/part cannot have multiple competing matched entries in the saved reference list. A list replacement must retain keys already used by saved attempts.

## Regrade only when you intend to

To use the organized references for grading, run whole-exam Re-recognize. This starts new provider calls. Read existing manual grades first: those are protected, and a new reference is not an instruction to overwrite them.

The priority rules are:
- Existing manual grades remain manual.
- In teacher mode, explicit teacher grades/evidence are preserved.
- Otherwise a verified matched reference is the grading basis.
- Without a match, the model's own solution is the basis.

If the AI solution disagrees with a matched reference, the conflict is stored separately; it is not silently substituted for the reference.

## Read page coverage

Covered means saved question keys were associated with that page. Unreadable means relevant content could not be read and needs a reason. No questions also needs a reason. A coverage entry is not a pixel-level proof of complete transcription.

For a question continued across two pages, check that both the stem and parts have appropriate sources. Review missing diagrams even if the printed text appears complete.

## Safe repeat processing

Back up before a broad rerun. Stable keys allow updates; omitted optional values keep older values, explicit empty values may replace them. Successfully committed corrections/results remain if later processing fails. Inspect the new task and compare the resulting answers, references, grades, and coverage rather than treating a later run as inherently better.

Implementation and reference: [LibraryGrading.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Storage/LibraryGrading.cs) · [MainWindow.Results.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.App/MainWindow.Results.cs) · [GradingPrompts.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Grading/GradingPrompts.cs)

---

[Previous chapter](https://github.com/TaiRuiQu/oh-my-study/wiki/Features-Workspace-Editing) · [Section contents](https://github.com/TaiRuiQu/oh-my-study/wiki/Feature-Guide) · [Next chapter](https://github.com/TaiRuiQu/oh-my-study/wiki/Features-Tasks)
